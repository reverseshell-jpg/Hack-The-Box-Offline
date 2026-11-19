# Hack-The-Box-Offline

**Difficulty:** Very Easy

**Exploit chain:** SSRF + HPP → str.format injection → get secret key → JWT forging → GET FLAG

## Source

- The `FLAG` is in the `secret` field of the `secrets` table.
- `app.py`:
  - `validate_url`: checks whether the URL's scheme is http/https.
  - `is_request_safe`: checks whether the URL resolves to a valid (non-internal) IP.
  - `logify`: returns the log.
  - `peek_website`: accesses the URL if `is_request_safe` returns True, returns the URL's content as a PDF file, and saves the URL into the `history` table.
  - `token_required`: uses the HS256 algorithm with the secret key from Flask's config to decode the JWT passed in via the `token` parameter; passes if the `is_admin` field is `true` and `username == bartender`.
  - `/bartender`: calls `token_required`; if it passes, returns the `name` and `secret` fields from the `secrets` table.
  - `/generate`: takes user input via the `name`, `url`, `secret` parameters, passes the `url` value to `validate_url` and then to `peek_website`, and finally adds the `name` and `secret` values to the `secrets` table.
  - `/logs`: calls `logify` to return the records in the `history` table.
- `bartender.php`:
  - Receives `url`, `secret`, `name`.
  - Checks whether the URL's scheme is http/https.
  - Checks whether the URL points to localhost.
  - Checks whether the URL is reachable (valid).
  - Sends a request to Flask's `/generate`.
  - Returns a download link for the resulting PDF file.
- `index.html`:
  - Contains a script that sends the user-supplied `url`, `secret`, `name` to `bartender.php`.
  - Displays a download button for the PDF file returned by `bartender.php`.

## Exploit

- In `bartender.php`, after passing all the filter layers, the entire QUERY STRING is forwarded to the Flask side. However, Flask gives priority to the **first** value when a parameter is duplicated, while PHP gives priority to the **last** value — this is exactly the nature of HTTP Parameter Pollution (you can read more about it [here](https://www.thehacker.recipes/web/inputs/http-parameter-pollution)).
  → HPP can be used to bypass the filtering steps in `bartender.php` while still being able to carry out the subsequent exploitation steps.
- In the `/logify` function, the `format` method is called with a user-controlled parameter. The `{}` syntax marks the spot to be substituted; when `.format()` is called, it parses the content inside `{}` and performs attribute access / index lookup. So if the user passes in a sensitive attribute like `__globals__.`, this can be abused to leak important information. Moreover, in Python every function object has a built-in `__globals__` attribute, and the code itself calls `.format()` on its own object: `.format(logify=logify)` → this allows building a payload like `{logify.__globals__[app].config}` to retrieve the **secret key** stored in `app.config`.
  → To sum up: send a request to `bartender.php` with 2 `url` params — both must be valid URLs (reachable / returning status code 200) — where the first `url` param must contain the string `{logify.__globals__[app].config}`, so that a later request to `/logs` can download a PDF file containing the secret key. Once you have the secret key, forge a JWT and once again use the HTTP Parameter Pollution technique to point to Flask's `/logs`, then download the PDF file containing the **Flag**.
