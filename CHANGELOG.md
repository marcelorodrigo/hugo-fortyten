# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v4.0.0 - 2026-12-24

### What's Changed

* chore(deps-dev): Bump @tailwindcss/cli from 4.3.4 to 4.3.5 by @dependabot\[bot\] in https://github.com/marcelorodrigo/hugo-fortyten/pull/42
* chore(deps-dev): Bump tailwindcss from 4.3.4 to 4.3.5 by @dependabot\[bot\] in https://github.com/marcelorodrigo/hugo-fortyten/pull/43
* chore(deps): refresh package-lock.json by @marcelorodrigo in https://github.com/marcelorodrigo/hugo-fortyten/pull/44
* !feat(home): redesign homepage with editorial layout by @marcelorodrigo in https://github.com/marcelorodrigo/hugo-fortyten/pull/45

**Full Changelog**: https://github.com/marcelorodrigo/hugo-fortyten/compare/v3.1.1...v4.0.0

## Unreleased

### What's Changed

* feat(home): redesign homepage with editorial hero, gradient title, article list, topic sidebar, and menu-driven CTA
* feat(home): honour `site.Params.postsPerPage` (default 6) and list pages newest-first
* fix(home): add visible keyboard focus styling to article rows
* fix(home): improve light-mode contrast for CTA, accents, and tag hover states
* chore(assets): refresh README screenshots (`images/screenshot.jpg`, `images/tn.jpg`) for the new homepage

## v3.1.1 - 2026-11-08

### What's Changed

This release is about dependencies bump and security updates.

* chore(deps-dev): Bump tailwindcss from 4.3.3 to 4.3.4 by @dependabot\[bot\] in https://github.com/marcelorodrigo/hugo-fortyten/pull/40
* chore(deps-dev): Bump source-map-js from 1.2.1 to 1.2.2 by @dependabot\[bot\] in https://github.com/marcelorodrigo/hugo-fortyten/pull/39
* chore(deps-dev): Bump @tailwindcss/cli from 4.3.3 to 4.3.4 by @dependabot\[bot\] in https://github.com/marcelorodrigo/hugo-fortyten/pull/41

**Full Changelog**: https://github.com/marcelorodrigo/hugo-fortyten/compare/v3.1.0...v3.1.1

## v3.1.0 - 2026-09-13

### What's Changed

* feat(themes): replace dark mode palette from orange to sky by @marcelorodrigo in https://github.com/marcelorodrigo/hugo-fortyten/pull/38
* docs: add tailwindcss security policy to setup guide by @marcelorodrigo in https://github.com/marcelorodrigo/hugo-fortyten/pull/37
* chore(deps-dev): Bump @tailwindcss/cli from 4.3.0 to 4.3.1 by @dependabot\[bot\] in https://github.com/marcelorodrigo/hugo-fortyten/pull/32
* chore(deps-dev): Bump @tailwindcss/cli from 4.3.1 to 4.3.2 by @dependabot\[bot\] in https://github.com/marcelorodrigo/hugo-fortyten/pull/34
* chore(deps-dev): Bump @tailwindcss/cli from 4.3.2 to 4.3.3 by @dependabot\[bot\] in https://github.com/marcelorodrigo/hugo-fortyten/pull/36

**Full Changelog**: https://github.com/marcelorodrigo/hugo-fortyten/compare/v3.0.1...v3.1.0

## v3.0.1 - 2026-06-09

### What's Changed

* feat(theme): Add GitHub nav link and bump Hugo to v0.161.0 by @marcelorodrigo in https://github.com/marcelorodrigo/hugo-fortyten/pull/28
* fix: Replace deprecated Hugo v0.158.0 language properties by @marcelorodrigo in https://github.com/marcelorodrigo/hugo-fortyten/pull/30

**Full Changelog**: https://github.com/marcelorodrigo/hugo-fortyten/compare/v3.0.0...v3.0.1

## v3.0.0 - 2026-06-09

### What's Changed

* feat!: support Hugo v0.161.0+ Tailwind CSS npm requirement by @marcelorodrigo in https://github.com/marcelorodrigo/hugo-fortyten/pull/27

**Full Changelog**: https://github.com/marcelorodrigo/hugo-fortyten/compare/v2.0.1...v3.0.0

## v2.0.1 - 2026-06-09

### What's Changed

* fix(config): replace deprecated languageCode with locale by @marcelorodrigo in https://github.com/marcelorodrigo/hugo-fortyten/pull/23

### Chores

* chore(deps-dev): Bump picomatch from 4.0.3 to 4.0.4 by @dependabot\[bot\] in https://github.com/marcelorodrigo/hugo-fortyten/pull/19
  
* chore(ci): Add node_modules/.bin to PATH for Hugo TailwindCSS build by @marcelorodrigo in https://github.com/marcelorodrigo/hugo-fortyten/pull/22
  
* chore(deps): Create dependabot.yml by @marcelorodrigo in https://github.com/marcelorodrigo/hugo-fortyten/pull/20
  
* chore(deps): upgrade Node.js from 24 to 26 LTS by @marcelorodrigo in https://github.com/marcelorodrigo/hugo-fortyten/pull/21
  

**Full Changelog**: https://github.com/marcelorodrigo/hugo-fortyten/compare/v2.0.0...v2.0.1

## v2.0.0 - 2026-02-06

### What's Changed

* feat: Changelog added by @marcelorodrigo in https://github.com/marcelorodrigo/hugo-fortyten/pull/17
* feat!: switch to Hugo-native Tailwind v4 processing by @marcelorodrigo in https://github.com/marcelorodrigo/hugo-fortyten/pull/16

**Full Changelog**: https://github.com/marcelorodrigo/hugo-fortyten/compare/v1.0.0...v2.0.0

## \[1.0.0\] - 2026-01-01

### Added

- **Dark mode**: Automatic or manual theme switching with persistent user preference
- **Full-text search**: Client-side fuzzy search with keyboard navigation
- **Responsive design**: Mobile-first approach that works on all devices
- **Localization (l10n)**: Multi-language support ready
- **Shortcodes**: Custom components for icons, iframes, and Strava embeds
- **Related posts**: Intelligent post recommendations based on tags
- **Tag taxonomy**: Organize and filter content by tags
- **SEO optimized**: Meta tags, structured metadata, and sitemap support
- **Alpine.js integration**: Lightweight interactivity without heavy dependencies
- **Typography plugin**: Beautiful prose styling with Tailwind typography
- **GitHub Gist embedding**: Custom Gist shortcode for code snippets
- **Author configuration**: Enhanced author support with bio and social links
- **Example site**: Complete demo content with setup and configuration guides
- **CI/CD workflows**: GitHub Actions for compilation and deployment
- **GitHub Actions for releases**: Automatic CHANGELOG updates on release

### Changed

- **Tailwind CSS v4**: Migrated to Hugo-native Tailwind CSS v4 processing
- **Build pipeline**: Simplified asset compilation with Hugo's built-in CSS processing
- **hugo_stats.json**: Automatic class detection via Hugo build stats
- **Documentation**: Comprehensive setup, configuration, and development guides

### Fixed

- **FOUC prevention**: Inline theme detection script to prevent flash of unstyled content
- **Mobile menu**: Alpine.js-powered responsive navigation
- **Image optimization**: Dark mode aware image styling

### Technical

- Requires Hugo Extended v0.140.2+
- Requires Node.js with Tailwind CSS CLI (v4.x) for builds
- Uses `hugo_stats.json` for Tailwind class detection
- Git submodule support for theme installation
