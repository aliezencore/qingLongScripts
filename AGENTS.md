# Repository Guidelines

## Project Structure & Module Organization

This repository groups independent Python scripts for QingLong:

- `ct-jindou-sign/`: Telecom task runner, device authorization helper, cryptographic fallback, and `tests/`.
- `china-unicom/`: Unicom task runner and its dependency and configuration examples.
- Root `README.md`: project index and deployment paths. Each project maintains its own README and requirements.

Keep Telecom's three Python modules together. Unicom currently uses one script with configuration in `globalConfig`. There is no shared application package or asset build pipeline. Follow the additional Telecom contributor guide when editing that directory.

## Build, Test, and Development Commands

No build step is required. From the repository root, install the relevant dependencies with `python -m pip install -r ct-jindou-sign/requirements.txt` or `python -m pip install -r china-unicom/requirements.txt`.

For Telecom validation, enter `ct-jindou-sign/` and run:

```sh
python -m unittest discover -s tests -v
python -m py_compile main.py get_deviceid.py purecrypto.py
python purecrypto.py
```

For Unicom, run `python -m py_compile china-unicom/chinaUnicom.py` from the root. Actual runner commands contact live services; Unicom's `UNICOM_TEST_MODE=query` still logs in and may send notifications.

## Coding Style & Naming Conventions

Use four-space indentation, `snake_case` functions, `PascalCase` classes, and uppercase constants. Preserve external API field names and existing Chinese messages. Follow neighboring code and avoid unrelated formatting. No formatter or linter is configured. Update the relevant README and `.env.example` whenever configuration changes.

## Testing Guidelines

Telecom uses standard-library `unittest`; name tests `test_<behavior>.py` and mock network responses. Unicom has no automated regression suite yet. No coverage threshold is configured. Use offline checks for routine changes and obtain explicit authorization before live account operations.

## Commit & Pull Request Guidelines

Use concise imperative commit subjects, such as `Fix Telecom token refresh`. Keep changes focused on one project. PRs should include the behavior change, affected configuration, linked issues where relevant, and validation results. Include screenshots for authorization-page changes.

## Configuration Hygiene

Keep credentials in environment variables. Never commit real `.env` files, login caches, notification credentials, or account logs. Review staged files before publishing. Both scripts require single-instance execution to avoid concurrent account and cache operations.
