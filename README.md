# Kirano

Kirano (kirano.shop) — local-first neighbourhood grocery / kirana operating system.

This repository is a **standalone Cargo workspace** for one product: the
desktop/Android app (`apps/kirano`), the product website
(`sites/kirano`), and the optional cloud API
(`services/kirano-cloud`).

Makepad 2 is vendored via `./scripts/setup-makepad.sh` (not committed).

## Quick start

```bash
./scripts/setup-makepad.sh
./kirano-dev
```

Website preview: `./sites/kirano/scripts/run-web.sh`

## Doctrine

One concrete product. No shared product crate with other Gotigin apps.
Copy-then-diverge if you need code from a sibling product.

App (desktop live-dev): `cargo kirano-dev`
