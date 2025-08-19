# Technical Notes

> Ops-facing notes for the GitHub repo (safe to leave public—no secrets).

## Versions & Endpoints
- **Java Address:** `play.classicraft.org`
- **Map:** https://map.classicraft.org
- **Current MC Version:** 1.21.x

## Operational Principles
- Keep “Vanilla++” feel; plugins add QoL and systems, not hard gates.
- Regular audits: economy parity, TPS profiling, map rendering health.
- Minimize breaking changes; document migrations in [[Changelog Template]].

## Backups & Restores
- Nightly automated backups with periodic restore tests.
- Keep a separate off-site snapshot of worlds and configs.
