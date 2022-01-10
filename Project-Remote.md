# Creating The Project

Based on the requirements create a new application using Phoenix, this will give me a template to support the implementation of business logic via `contexts`, a management framework for `Postgres` and a web server for hosting the `API`.


Using `mix` and because we there is no web UI pass in the following flags `--no-live`, `--no-mailer`, `--no-gettext`, `--no-assets` and `--no-html`.

```
$ mix phx.new remote --no-live --no-mailer --no-gettext --no-assets --no-html
```

