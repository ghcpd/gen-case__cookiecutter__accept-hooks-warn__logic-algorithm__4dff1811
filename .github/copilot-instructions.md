# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/test_cli.py::test_cli_accept_hooks[--output-dir---accept-hooks=no-None-False] tests/test_cli.py::test_cli_accept_hooks[-o---accept-hooks=no-None-False] -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
