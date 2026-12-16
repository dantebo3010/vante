# Secrets are refused in project and investigation configs

API keys and LLM credentials may only come from the global config, `VANTE_*` environment variables or the OS keychain. vante refuses to load secrets from a project's or investigation's `vante.toml`. Projects are meant to be zipped and handed over, so a key that ends up in the project directory is a leak waiting to happen.
