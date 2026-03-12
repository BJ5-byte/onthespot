# Security Notes

## Pinned Git-based Dependency

This fork pins the `librespot` dependency to a specific commit in a fork controlled by the maintainer:

```text
librespot @ git+https://github.com/BJ5-byte/librespot-python.git@4e70bc40b7a64f522a90c9e9026326ffa9d1580c
```

### Why this was changed

The upstream project referenced a moving GitHub repository head instead of a fixed commit. That creates avoidable supply-chain risk because upstream changes could be pulled in silently during future installs.

### Benefits of pinning

- Reproducible installs
- No silent dependency drift
- Better auditability
- Maintainer control over dependency updates

### Update policy

If `librespot` needs to be updated:
1. Review the new upstream changes
2. Update the maintainer fork if appropriate
3. Audit the code changes
4. Pin to a new full commit hash explicitly

## Current audit note

A basic security review of the pinned `librespot-python` fork did **not** identify:
- obfuscated code
- hidden telemetry or exfiltration
- suspicious backdoors
- dangerous `eval()` usage in core library code
- hardcoded credentials intended for misuse

This note is about **software supply-chain hardening only** and is **not** a legal/compliance endorsement of the broader project behavior.
