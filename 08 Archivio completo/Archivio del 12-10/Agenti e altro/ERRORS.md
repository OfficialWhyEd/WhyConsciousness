## [ERR-20260318-001] browser_unsupported_protocol

**Logged**: 2026-03-18T18:57:00Z
**Priority**: medium
**Status**: resolved
**Area**: infra

### Summary
The browser tool failed to navigate to `data:` and `file:` URLs.

### Error
`Navigation blocked: unsupported protocol "data:"` / `Navigation blocked: unsupported protocol "file:"`

### Context
Attempted to load a local HTML game using `data:` and `file:///` URLs.

### Suggested Fix
Use a web-hosted URL or a local server within the workspace if file access is required.

### Resolution
- **Resolved**: 2026-03-18
- **Notes**: Acknowledged as a security limitation of the environment.
