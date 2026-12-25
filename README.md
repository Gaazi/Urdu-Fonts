# Urdu Fonts — CDN-Ready Nastaliq & Arabic Web Fonts Pack

![npm](https://img.shields.io/badge/npm-urdu--fonts-cb3837) ![Fonts](https://img.shields.io/badge/fonts-14%20families-10b981) ![Format](https://img.shields.io/badge/format-WOFF2-blue) ![RTL](https://img.shields.io/badge/script-Urdu%20%7C%20Arabic%20%7C%20Persian-10b981)

> **Live Interactive Preview:** Test all 14 Urdu, Arabic & Persian fonts live at **[https://gaazi.github.io/Urdu-Fonts/](https://gaazi.github.io/Urdu-Fonts/)**


A collection of **14 verified, CDN-ready Urdu Nastaliq & Arabic web font families** (`WOFF2` + `font-display: swap`) for websites, blogs, portals, and web apps. Every CDN URL in `urdu-fonts.css` has been tested for HTTP `200`.

## Quick Start (One Line — Recommended)

Add this stylesheet inside your HTML `<head>`:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/Gaazi/Urdu-Fonts@main/urdu-fonts.css">
```

Or import it inside your CSS file:

```css
@import url("https://cdn.jsdelivr.net/gh/Gaazi/Urdu-Fonts@main/urdu-fonts.css");
```

Or via npm (legacy package):

```bash
npm install urdu-fonts
```

> **Performance tip:** For fast mobile pages, choose lightweight fonts first (**`Mehr` 55 KB**, **`NooreHuda` 54 KB**, **`NooreHira` 72 KB**, **`Emad-Nastaliq` 83 KB**, **`Nafees` 144 KB**). Heavy classic desktop fonts like Jameel Noori (`9.4 MB`) are best loaded only when explicitly needed.

## HTML & CSS Example (RTL)

```html
<article class="urdu-text" lang="ur" dir="rtl">
  خوش آمدید! یہ اردو نستعلیق ویب فونٹس کا نمونہ ہے۔
</article>
```

```css
.urdu-text {
  font-family: "Mehr", "Emad-Nastaliq", "Nafees", "Noto Nastaliq Urdu", serif;
  direction: rtl;
  line-height: 2.25;
}
```

## All Included Fonts (14 Families)

| Font Name | CSS `font-family` | Approx. Size | Speed | Standalone Repo |
| :--- | :--- | :---: | :---: | :--- |
| **NooreHuda** | `"NooreHuda"` | `54 KB` | Fast | Included here |
| **Mehr Nastaliq Web** | `"Mehr"` | `55 KB` | Fast | Included here |
| **NooreHira** | `"NooreHira"` | `72 KB` | Fast | Included here |
| **Emad Nastaliq** | `"Emad-Nastaliq"` | `83 KB` | Fast | [Emad-Nastaliq](https://github.com/Gaazi/Emad-Nastaliq) |
| **Nafees Nastaliq v1.2** | `"Nafees"` | `144 KB` | Fast | [Nafees-Nastaliq](https://github.com/Gaazi/Nafees-Nastaliq) |
| **Photex Nice Nastaliq** | `"Photex-Nice-Nastaliq"` | `183 KB` | Fast | [photex-nice-nastaliq](https://github.com/Gaazi/photex-nice-nastaliq) |
| **Photex Decorative Nastaliq** | `"Photex-Decorative-Nastaliq"` | `212 KB` | Fast | [Photex-Decorative-Nastaliq](https://github.com/Gaazi/Photex-Decorative-Nastaliq) |
| **AlQalam Taj Nastaliq** | `"AlQalam-Taj-Nastaleeq"` | `3.6 MB` | Medium | [AlQalam-Taj-Nastaliq](https://github.com/Gaazi/AlQalam-Taj-Nastaliq) |
| **Faiz Lahori Nastaliq v2** | `"Faiz-Nastaliq"` | `4.4 MB` | Heavy | [Faiz-Nastaliq](https://github.com/Gaazi/Faiz-Nastaliq) |
| **Jameel Noori Kasheeda v3** | `"JameelNooriNastaliqKasheedah"` / `"J.N.N.Kashida"` | `5.9 MB` | Heavy | [Jameel-Noori-Nastaliq-Kaseeda](https://github.com/Gaazi/Jameel-Noori-Nastaliq-Kaseeda) |
| **Jameel Noori Nastaliq v4** | `"JameelNooriNastaliq"` / `"J.N.Nastaliq"` | `9.4 MB` | Heavy | [Jameel-Noori](https://github.com/Gaazi/Jameel-Noori) |
| **Noto Nastaliq Urdu** | `"Noto Nastaliq Urdu"` | Google CDN | Fast | Google Fonts |
| **Gulzar** | `"Gulzar"` | Google CDN | Fast | Google Fonts |
| **Amiri** | `"Amiri"` | Google CDN | Fast | Google Fonts |

## Key Fixes Applied (`2026-12-25`)

- Fixed `J.N.N.Kashida` typo (`Kasheed3.woff2` -> `JameelNooriNastaliqKasheeda3.woff2`).
- Fixed `JameelNooriNastaliqKasheedah` pointing to regular Jameel instead of Kasheeda.
- Added `NooreHira` & `NooreHuda` via verified GitHub jsDelivr CDN URLs (404 on npm tarball).
- Fixed case-sensitive fallback URL for `Photex-Decorative-Nastaliq.woff2`.
- Removed invalid `line-height` inside `@font-face` and added `font-display: swap` to every rule.
- Fixed wrong CSS font links in `Faiz-Nastaliq`, `Jameel-Noori`, `Jameel-Noori-Nastaliq-Kaseeda`, and `Emad-Nastaliq`.

---

## Need Custom Urdu / Arabic / Persian RTL Help?

Need help adding Nastaliq web fonts, fixing broken RTL layouts, or building a fast bilingual Urdu/Arabic/English website?

- **Fiverr:** [https://www.fiverr.com/gaazi_in](https://www.fiverr.com/gaazi_in) (`@gaazi_in`)
- **LinkedIn:** [Md Ubaidullah](https://www.linkedin.com/in/md-ubaidullah-689109458/)
- **More Urdu Fonts & Projects:** [https://github.com/Gaazi/Urdu-Fonts](https://github.com/Gaazi/Urdu-Fonts) · [@Gaazi](https://github.com/Gaazi)

## Font Credits & Licensing

Original font copyrights belong to their respective creators and foundries. This repository provides web-ready CSS stylesheets and packaging helpers for easier web typography setup. Please verify the original font's license for your intended commercial or redistribution use.
