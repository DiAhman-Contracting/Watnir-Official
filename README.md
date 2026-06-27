# Watnir-Official

Public release mirror for [Watnir](https://watnir.com) — UPS monitoring &
power management software from [DiAhman Contracting, LLC](https://di-ahman.com).

This repository hosts compiled release artifacts and customer-facing release
notes. The Watnir source code is not in this repository.

## Downloads

Find the latest .deb packages on the [Releases page](https://github.com/DiAhman-Contracting/Watnir-Official/releases).

Each release includes:

- `watnir-server_<version>_amd64.deb` / `watnir-server_<version>_arm64.deb`
- `watnir-agent_<version>_amd64.deb` / `watnir-agent_<version>_arm64.deb`
- `checksums.txt` — SHA-256 digests
- `checksums.txt.sig` — Ed25519 signature over `checksums.txt`

## Verify a download

```
sha256sum -c checksums.txt
```

## License

Watnir is proprietary software © 2024–2026 DiAhman Contracting, LLC.
All rights reserved.

By installing or using Watnir, you agree to the End User License Agreement
distributed with each release.

## Links

- Product page: https://watnir.com
- Plextura Suite: https://plextura.com
- Issues / support: contact@di-ahman.com
