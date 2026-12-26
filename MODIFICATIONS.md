# Modifications to New API v1.0.0-rc.53

**Base upstream:** `QuantumNous/new-api` tag `v1.0.0-rc.53` (commit `0143253591179419b6a1a374ee8e350018dd6c66`)
**Branch:** `relay/v1.0.0-rc.53-branding`
**Modified:** 2026-12-26

This version is modified from the original New API project.
See https://github.com/QuantumNous/new-api for the unmodified upstream source.

## Changes

### web/index.html
- Changed `<html lang="en">` → `<html lang="zh-CN">` for CJK SEO
- Changed `<title>` and `<meta name="title">` from `New API` to `VelaAPI`
- Updated `<meta name="description">` to VelaAPI copy
- Added OpenGraph `og:title`, `og:description`, `og:type` meta tags
- Changed `<meta name="theme-color">` to match VelaAPI canvas `#f7f8fc`

### web/public/logo.svg (new file)
- Added VelaAPI sail logo SVG (gradient orange→pink→purple, 36×36 viewBox)

### web/src/lib/constants.ts
- Changed `DEFAULT_SYSTEM_NAME` from `'New API'` to `'VelaAPI'`
- Changed `DEFAULT_LOGO` from `'/logo.png'` to `'/logo.svg'`

### web/src/styles/theme-presets.css
- Added `[data-theme-preset='vela']` color preset block (light + dark)
  - Light: `#f7f8fc` canvas, orange `#ff7a45` as primary, `--radius: 0.75rem`
  - Dark: warm dark navy canvas, lifted orange primary

### web/src/lib/theme-customization.ts
- Added `vela` entry to `THEME_PRESETS` array (swatch: orange → pink)
- Changed `DEFAULT_THEME_CUSTOMIZATION.preset` from `'default'` to `'vela'`

### web/src/features/home/index.tsx
- In the `contentIsHtml` branch, added `<Footer />` after `<RichContent>`
  so AGPL `ProjectAttribution` remains visible when a custom HTML homepage is set

### web/src/components/layout/components/footer.tsx
- In `ProjectAttribution`, replaced the `i18n`-keyed suffix with the
  verbatim NOTICE §7(b) text: `"Frontend design and development by New API contributors."`
  to prevent translated variants from diverging from the AGPL-required exact string
