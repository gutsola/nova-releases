# Changelog

This file records notable changes to Nova. Its format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and version numbers follow [Semantic Versioning](https://semver.org/).

## [0.1.3] - 2026-12-15

### Added

- Show current context usage in the conversation composer.
- Support managed long-running command sessions and automatically continue after background tasks complete.

### Changed

- Refine agent prompts and tool descriptions, and improve concurrent execution of read-only tools.
- Improve command output and background task completion notifications.
- Start reply timing at the first meaningful model response and improve session loading and streaming interactions.
- Improve tool search, file operations, question cards, and visualization handling.

## [0.1.2] - 2026-12-15

### Added

- Download updates in the app and restart to apply them.

### Changed

- Improve multi-platform releases, application packaging, and Linux builds.

## [0.1.1] - 2026-12-15

### Added

- Discover and load Agent Skills from user and project directories on demand.
- Add support for OpenRouter models.

### Changed

- Improve model provider configuration and model selection.

## [0.1.0] - 2026-12-14

### Added

- Initial Nova release with project conversations, model and tool integration, plugins, office document processing, and automation tasks.
