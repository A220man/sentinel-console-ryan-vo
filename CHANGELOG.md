# Changelog

## 1.13.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.12.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

## 1.6.1 — work-in-progress checkpoint

- Added usage export CSV endpoint (`GET /api/usage/export/csv`)
- New `usage_export_csv` function in `backend/app/api/__init__.py`
- Returns usage records as CSV with timestamp, model, tokens, cost, user_id, session_id
- All 19 existing API tests pass
- Usage analytics feature `in_progress` with persistent storage tracked



Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

### Fixed
- Replaced all `datetime.utcnow()` calls with `datetime.now(timezone.utc)` for timezone-aware UTC timestamps (Python 3.12+ deprecation fix)
- Fixed in `backend/app/api/__init__.py`: health_check, create_issue, update_issue, create_usage_record, usage_summary, update_profile, update_accessibility
- Fixed in `backend/app/models/__init__.py`: Issue, UsageRecord, UserProfile, AccountProfile, AccessibilitySettings models (default/onupdate lambdas)
- All 33 backend tests pass
- All 5 frontend tests pass

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.0.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-10-22

### Added
- FastAPI backend with SQLite/SQLAlchemy persistence
- React + TypeScript + Vite frontend with Tailwind CSS
- Docker Compose with backend, frontend, and Keycloak services
- Issue tracking API: CRUD, pagination, filtering, search, statistics
- Usage analytics API: recording, aggregation, model breakdown, daily trends
- Multi-account profile management: create, switch, edit, MCP config
- Accessibility settings: theme, reduced motion, high contrast, screen reader, font size, update interval
- Demo mode for local development (no auth required)
- Health check endpoint
- Comprehensive backend tests (pytest)
- Frontend component tests (vitest + testing-library)
- Responsive UI with sidebar navigation, header, modals, tables
- Dark/light/system theme with persistence
- Accessibility-first components (ARIA, focus management, keyboard navigation)

### Security
- OIDC-ready architecture with Keycloak integration
- Encrypted token storage (production)
- HttpOnly cookie session design (planned)
- CSRF protection (planned)
- Input validation on all endpoints

### Infrastructure
- Non-root Docker users
- Health checks for all services
- .dockerignore for both services
- Nginx reverse proxy config for frontend
- Environment-based configuration

## [Unreleased]

### Added
- AI/ML issue classification service with keyword-based fallback (works offline)
- Optional LLM-enhanced classification (advisory, opt-in via LLM_API_KEY)
- Semantic similarity hashing for duplicate issue detection
- Auto-classification on issue create/update when type/priority not explicitly provided
- Similar issues endpoint (`GET /api/issues/{id}/similar`)
- Frontend: Classification confidence display in issues table
- Frontend: "View Similar Issues" modal with AI confidence indicators
- Frontend: useSimilarIssues hook for reactive similar issues loading

### Planned
- Real LLM integration for issue classification (enhancement)
- Semantic similarity with embeddings (upgrade from hash-based)
- WebSocket live updates
- Full OIDC authentication flow
- Audit logging
- Export/import functionality
- CI/CD pipeline
