# Contributing to PikoSystem projects

Thanks for helping. This guide applies to every repository in the PikoSystem organization unless a repository has its own.

## Reporting a bug

Open an issue with:

- what you ran (command and options),
- what you expected and what happened,
- your OS and version (for example `cat /etc/os-release`),
- the full error output, with IP addresses, hostnames and secrets removed.

## Suggesting a feature

Open an issue first and describe the problem you want to solve. Small, focused tools are easier to keep reliable, so we may suggest a different approach.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Keep each pull request to one change.
3. Go code must pass `gofmt`, `go vet` and the tests. Shell scripts must pass [ShellCheck](https://www.shellcheck.net/) with no warnings.
4. Test on at least one real Linux system and say which one in the pull request.
5. Update the README when you change behaviour or options.

## License

By contributing, you agree that your contribution is released under the license of the repository you contribute to.
