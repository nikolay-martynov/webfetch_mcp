# Local Modifications

This is a personal fork of [webfetch_mcp](https://github.com/simonediroma/webfetch_mcp) with custom modifications.

See git history for details (`git diff upstream/main`).

## Changes

- Fix SSL context creation: use `ssl.create_default_context()` then `load_verify_locations()` instead of passing `cafile` directly, to avoid errors when no CA bundle is configured