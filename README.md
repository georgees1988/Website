<div align="center">
  <img src="images/dart.svg" alt="Dart" width="56" />
  &nbsp;&nbsp;
  <img src="images/flutter.svg" alt="Flutter" width="56" />
  <h1>Dart Code Website</h1>
  <p><strong>Documentation, release notes, and static site source for the Dart &amp; Flutter extensions in Visual Studio Code.</strong></p>
</div>

---

## About This Repository

This repository contains the Jekyll-based website and documentation source for **Dart Code** (the [Dart](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) and [Flutter](https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter) extensions for Visual Studio Code), forked from upstream `Dart-Code/Website` (`dartcode.org`).

It includes:
- **Core Pages**: Home (`index.md`), Documentation index (`docs.md`), FAQ (`faq.md`), Changelog index (`releases.md`), Upstream Issues (`upstream-issues.md`), and Test Results (`test-results.md`).
- **Documentation (`_docs/`)**: 23 guides covering extension settings, commands, key bindings, refactorings & code fixes, SDK path configuration, debugging, and troubleshooting.
- **Release Notes (`_releases/`)**: 91 release-note entries covering Dart Code versions through `v3.62`.
- **Site Templates & Assets**: Jekyll layouts (`_layouts/`), partials (`_includes/`), SCSS styles (`css/`), client scripts (`js/`), and images/icons (`images/`).
- **Automation Tools (`tool/`)**: Dart scripts used to generate documentation and release notes from extension metadata.

---

## Repository Structure

```text
├── _config.yml                 # Jekyll configuration and collections (_docs, _releases)
├── _docs/                      # 23 markdown documentation pages
├── _releases/                  # 91 markdown release-note pages (up to v3.62)
├── _layouts/                   # Jekyll HTML layouts (doc, page, release, template, empty)
├── _includes/                  # Navigation and reusable markdown/HTML fragments
├── css/                        # SCSS stylesheets (main.scss, code.scss)
├── js/                         # Client-side scripts (main.js, test-results.js)
├── images/                     # Logos, platform icons, and release-note screenshots
├── tool/                       # Dart generator scripts:
│   ├── generate_code_action_list.dart
│   ├── generate_release_notes.dart
│   ├── generate_settings_config_getters.dart
│   ├── generate_settings_docs.dart
│   └── generate_telemetry_docs.dart
├── .devcontainer/              # GitHub Pages Jekyll devcontainer (port 8123)
├── .vscode/tasks.json          # VS Code build task: `jekyll serve --port 8123`
├── pubspec.yaml                # Dart dependencies (`http`, `path`) for `tool/` scripts
└── CNAME                       # Upstream custom domain (`dartcode.org`)
```

---

## Running Locally

### Option 1: Jekyll (Local or Dev Container)

1. Open the project in a Dev Container using `.devcontainer/devcontainer.json`, or install Ruby + Jekyll locally.
2. Serve the site on port `8123`:
   ```bash
   jekyll serve --port 8123
   ```
3. Open `http://localhost:8123` in your browser.

> **Note for GitHub Pages Forks:** `CNAME` is set to the upstream domain (`dartcode.org`). If you deploy this fork to GitHub Pages under your own username/domain, remove or update `CNAME` accordingly.

### Option 2: Running Dart Generator Scripts (`tool/`)

The `tool/` scripts require Dart SDK `>=2.14.0 <3.0.0` (as specified in `pubspec.yaml`):

```bash
dart pub get
dart run tool/<script_name>.dart
```
