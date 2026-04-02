# Changelog

## v0.2.0 (2026-03-21)

### Added
- Skill Graph — skill dependency mapping and gap analysis
- Vector Search — semantic trajectory similarity search
- Training — continuous policy optimization
- Real-time event streams
- Billing integration
- Dashboard: Billing, Skill Graph, Training, Streams, Vector Search pages

### Changed
- Parallelized dashboard API calls
- Improved error messages
- CORS: explicit origins instead of wildcard

### Fixed
- Webhook signature bypass when secret is empty
- Overview page rendering improvements

## v0.1.0 (2024-12-01)

### Initial Release
- ZubblClient SDK with wrap(), ingest(), query(), feedback()
- Dual learning loop (trajectory + reflexion)
- Dashboard (overview, trajectories, APO, guardrails)
