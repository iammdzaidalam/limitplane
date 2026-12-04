# Contributing

Issues and pull requests are welcome.

1. Open an issue first for anything bigger than a small fix, so we can agree on
   the approach.
2. Run `make test` and `make lint` before you push.
3. The gateway uses only the Go standard library. Please keep it that way;
   anything that needs a third-party package belongs in its own module, like
   `xdp/`.
