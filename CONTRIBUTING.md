# Contributing to HL7 Viewer

Thanks for your interest in improving HL7 Viewer, a JetBrains IDE plugin for viewing HL7 v2 messages in a readable format.

> [!CAUTION]
> **Never share real patient data.** HL7 messages often contain identifiable patient information. Do not post real messages anywhere in this project, including issues, discussions, pull requests, commits, test fixtures, screenshots, attachments, and logs.
>
> Use synthetic or fully de-identified patient data only. This includes removing identifying information such as names, medical record numbers, dates of birth, addresses, phone numbers, visit numbers, and identifying free-text content.
> 
> Content containing apparent real patient data may be removed and handled in accordance with our [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

- **Report bugs, request features, or propose tasks:** Use the [issue templates](https://github.com/PaddyMelon/hl7-viewer/issues/new/choose).
- **Ask or answer questions:** Participate in [GitHub Discussions](https://github.com/PaddyMelon/hl7-viewer/discussions).
- **Security vulnerabilities:** Follow the [Security Policy](SECURITY.md) to report vulnerabilities privately.
- **Fix bugs or implement features:** Check for an existing issue first. For larger changes, open an issue to discuss your proposal before writing code.
- **Improve documentation:** Help keep documentation accurate, clear, and up to date.

## Development setup

### Prerequisites

- A JDK compatible with the project's configured IntelliJ Platform and Gradle versions (see [`build.gradle.kts`](build.gradle.kts) and [`gradle.properties`](gradle.properties)).
- IntelliJ IDEA with the [Plugin DevKit plugin](https://plugins.jetbrains.com/plugin/27377-devkit-runtime)

### Build and Run

```bash
git clone https://github.com/PaddyMelon/hl7-viewer.git
cd hl7-viewer

./gradlew build         # Build the project and run tests
./gradlew runIde        # Launch a sandbox IDE with the plugin installed
./gradlew test          # Run tests
./gradlew verifyPlugin  # Verify compatibility with configured IDE targets
```

Use the Gradle wrapper (`./gradlew`) rather than a locally installed Gradle.

## Making Changes

1. Fork the repository and create a branch from `main`, e.g. `fix/short-description`.
2. Keep each pull request focused on one logical change.
3. Follow the [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html) and run *Reformat Code* before committing.
4. Add or update tests where appropriate. Parser and rendering changes should include test cases using synthetic HL7 fixtures.
5. Update [`CHANGELOG.md`](CHANGELOG.md) under *Unreleased* for user-facing changes.
6. Ensure `./gradlew build` passes before submitting your pull request.

### Code Style

- Follow [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html).
- Use KDoc for classes and functions where documentation helps explain their purpose, behaviour, or usage.
- Start KDoc comments with a concise, one-line summary.

### Commit Messages

Use concise, imperative-mood commit messages. For example:

`Fix segment delimiter detection for CRLF messages`

### Pull Requests

- Complete the pull request template.
- Link related issues using `Closes #123` where applicable.
- Include before-and-after screenshots for UI changes using synthetic data only.
- Ensure relevant tests pass.
- A maintainer will review your pull request. Response times are best-effort.

### HL7-Specific Guidance

- Do not hardcode field or encoding delimiters. Read them from MSH-1 and MSH-2.
- Support the standard HL7 segment terminator (`\r`) and, where practical, tolerate `\n` and `\r\n` line endings.
- Handle HL7 escape sequences correctly, preserving the original message content.
- Ensure segment and field definitions are accurate for the HL7 versions they represent.
- Use synthetic HL7 messages for all tests and examples.

## Licensing

By submitting a contribution, you agree that it will be licensed under the project's [Apache License 2.0](LICENSE).

## Code of Conduct

This project follows our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold it.
