# Changelog

All notable changes to `sagittarius-admin-template` are documented here.
The project follows [Semantic Versioning](https://semver.org/).

## 0.2.4

- Sidebar (tablet / touch on desktop width): the collapsed sidebar now expands on every first tap and collapses again after tapping a link. Previously, after the first navigation, a tap no longer expanded the menu – a tap on a link navigated straight away and a tap elsewhere did nothing. The first tap on a collapsed sidebar only expands it and does not navigate. Mouse behavior is unchanged.

## 0.2.3

- Sidebar (tablet / touch on desktop width): the collapsed sidebar expanded by a tap now collapses again after tapping a link (partial fix, completed in 0.2.4).

## 0.2.1

- Drawer: closing a layer (back arrow, ×, browser Back, `DrawerRef.close()`) now plays a short exit animation instead of disappearing instantly; respects `prefers-reduced-motion`. Navigation via the menu still closes all layers immediately.
- `.sg-admin-theme-drawer` no longer has its own background (each layer has one), so the page content shows through while the last layer leaves.

## 0.2.0

First public release on npmjs.com.

- `<lib-sagittarius-admin>` layout: collapsible sidebar (hover overlay), mobile overlay sidebar, sticky header with user menu, footer.
- Content projection slots: header left / middle / actions, sidebar bottom, footer.
- `DrawerService` / `DrawerRef`: stacked drawer layers with browser back-button support and optional "open as full page" link (`fullPageUrl`).
- Design tokens (`--sg-*`) with light/dark theme via `light-dark()`, primary color taken from the Angular Material theme.
- Page utility classes: `sg-page`, `sg-card`, `sg-grid`, `sg-stat`, `sg-badge`, `sg-toolbar`, `sg-form-grid`, `sg-kv`, `sg-empty-state`, …
- Built-in texts (aria labels, tooltips) configurable via `provideSgAdminLabels()` / `SG_ADMIN_LABELS`; English by default, Slovak set `SG_ADMIN_LABELS_SK` included.
- Removed the generated placeholder component `SagittariusAdminTemplate` (`lib-sagittarius-admin-template`).
- Demo app translated to English.
