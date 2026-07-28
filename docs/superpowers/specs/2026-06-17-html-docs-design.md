# HTML Documentation — Design Spec
Date: 2026-06-17

## Goal
A single self-contained `docs/index.html` that documents the full APK install
method for HarmonyOS 5 head units (Deepal / Avatr / Aito), targeted at
workshop technicians.

## Output
- **File:** `docs/index.html`
- **Dependencies:** none — all CSS, JS, fonts inline
- **Works offline:** yes
- **Shareable:** yes (email, USB stick)

## Visual Theme
HarmonyOS 5-inspired dark UI:
- Background: `#0a0e1a` (deep navy)
- Surface cards: `#12192b`
- Accent: `#00b0d4` (Huawei cyan)
- Text: `#e8edf5`
- Font: Inter via inline `@font-face` fallback to system-ui
- Code blocks: dark, monospaced, copy-to-clipboard button

## Layout
- Fixed left sidebar (~240px), sticky, with collapsible section links
- Right scrollable content area
- Hamburger menu on narrow screens (< 768px)

## Sections
1. **Overview** — what this tool does, the two-block problem
2. **Prerequisites** — ADB must be enabled, tools needed (adb, Python)
3. **Quick Start (GUI)** — install and run ivi-installer desktop app
4. **Install Strategies** — PM-disable (primary) and HDB broker (fallback)
5. **Screen Fan-out** — per-display Android users, `pm install-existing`
6. **Runtime Permissions** — reflection helper, which perms, per-user
7. **Troubleshooting** — failure codes table, common errors, fixes
8. **Compatibility** — APK pre-flight checklist (minSdk, ABI, single APK)

## Interactive Features
- Copy-to-clipboard button on every `<code>` block (pure JS, no libs)
- Smooth scroll to section from sidebar links
- Active section highlight in sidebar as user scrolls
- Collapsible sidebar on mobile

## Content Source
Sourced from existing markdown docs:
- `docs/01-overview.md`
- `docs/02-hdb-broker.md`
- `docs/03-pm-disable.md`
- `docs/04-screens-and-users.md`
- `docs/05-runtime-permissions.md`
- `docs/06-compatibility.md`
- `ivi-installer/README.md`
