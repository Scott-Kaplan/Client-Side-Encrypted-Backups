# Contributing

Thank you for your interest in improving Client-Side-Encrypted-Backups.

## Project Scope

Contributions should support the project's purpose: client-side encrypted backups from Linux to an SFTP server, including reliable backup and restore behavior. Keep changes focused on the existing command-line tools and their documented workflows.

## Before Opening a Pull Request

Please open an issue before starting a change and discuss the proposed behavior or fix there. This helps confirm that the change fits the project's scope and avoids duplicated work.

After the approach has been discussed, open a pull request that links to the issue and clearly describes the change.

## Building and Testing

The project is written in C++ and built with `g++`. From the repository root, `sudo ./build.sh` builds the binaries and copies them into `/usr/local/bin`; review the script before running it if you do not want to install binaries on your system.

There is currently no automated test suite. For behavior changes, test the affected backup or restore workflow on Linux using disposable test files and a test SFTP destination when available. Do not test against files or backups that you cannot afford to lose. Documentation-only changes do not require a build, but please check Markdown for accuracy and readability.

## Code Style and Security

Follow the existing code style and keep changes focused. Update documentation when behavior or setup steps change.

Never include real backup data, encryption passwords, SFTP credentials, private keys, or other secrets in commits, issues, or pull requests. Redact sensitive paths and server details from logs before sharing them.

## Issues and Pull Requests

For bug reports, include the Linux distribution and version, the command or workflow involved, steps to reproduce, expected and actual behavior, and relevant terminal output after removing sensitive information.

Pull requests should describe the change, how it was tested, and any limitations or platform-specific behavior.

## License

By contributing to this project, you agree that your contributions will be licensed under the MIT License.
