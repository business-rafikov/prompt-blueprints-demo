# CodeIgniter

The rules in `coding/php` apply too. **MUST:** follow the [user guide](https://codeigniter.com/user_guide/) of the installed version.

- Version 4 or later. Version 3 has another structure: do not mix examples of the two.
- Only the folder `public/` is reachable from outside.
- Models list the permitted fields in `$allowedFields`. Input passes the validation of the framework.
- Output with `esc()`. The CSRF filter is on for all forms.
