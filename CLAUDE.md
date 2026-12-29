# CLAUDE.md

## Gotchas

- **PDF export is non-functional.** `/export?format=html2pdf` exists but fails because Chromium/ChromeDriver is intentionally not installed (image size). Do not suggest "fixing" the PDF endpoint without explicit approval.
- **Do not migrate the base image to Alpine.** tree-sitter fails to compile on Alpine arm64 — see `docs/alpine-not-supported.md` for the full reason before proposing any change here.
- **The runtime image is `ubi10/ubi-micro`**, without a package manager, uv or curl. System packages go into the `rootfs` stage (`dnf --installroot`), Python and the venv into the `python` stage. The service runs as uid 1000 and writes only below `/tmp`. Do not rely on `grep`, `sed`, `awk` or `which` at runtime. The healthcheck is the static binary of `intechcore/container-healthcheck`.
- **Keep `--compile-bytecode` on `uv python install` and `uv sync`.** The service user cannot cache bytecode, and every export starts a new `strictdoc` process: without it a small export takes about twice as long.
