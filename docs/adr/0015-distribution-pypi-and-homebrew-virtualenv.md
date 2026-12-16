# Distribute via PyPI and a Homebrew virtualenv formula, not a frozen binary

vante is published to PyPI (`uv tool install vante`) and as a Homebrew formula with a bundled virtualenv. A frozen single binary (PyInstaller or Nuitka) was deferred: macOS signing and notarization, onefile start-up cost and dynamic-import breakage aren't worth it for v1. It stays possible because v1 loads no plugin code on the host side (see ADR-0002).
