# Kubar

Your Kubernetes cluster in the macOS menu bar, and the `kubar` command line for Linux.

Downloads are on the [latest release](https://github.com/junkpiano/kubar-releases/releases/latest):

- **macOS**: `Kubar.dmg`. Open it and drag Kubar to Applications. Signed with a Developer ID and notarized by Apple.
- **Linux**: `kubar-linux-x86_64.tar.gz` or `kubar-linux-aarch64.tar.gz`, a static binary with no dependencies.
  It needs `kubectl` on PATH.

  ```sh
  curl -sSfL https://github.com/junkpiano/kubar-releases/releases/latest/download/kubar-linux-$(uname -m).tar.gz | tar -xz
  ./kubar --help
  ```

This repository only hosts the builds; the source is not public.
