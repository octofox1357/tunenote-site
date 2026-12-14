# TuneNote website (GitHub Pages)

Static site for TuneNote, served by GitHub Pages from the `/docs` folder of `octofox1357/tunenote-site`. Plain HTML and one stylesheet; no JavaScript, no external CDNs.

## URLs

| Language | `lang` | Home (marketing URL) | Privacy Policy | Support | Terms of Use |
|---|---|---|---|---|---|
| English | `en` | https://octofox1357.github.io/tunenote-site/ | https://octofox1357.github.io/tunenote-site/privacy.html | https://octofox1357.github.io/tunenote-site/support.html | https://octofox1357.github.io/tunenote-site/terms.html |
| Korean (한국어) | `ko` | https://octofox1357.github.io/tunenote-site/ko/ | https://octofox1357.github.io/tunenote-site/ko/privacy.html | https://octofox1357.github.io/tunenote-site/ko/support.html | https://octofox1357.github.io/tunenote-site/ko/terms.html |
| Simplified Chinese (简体中文) | `zh-Hans` | https://octofox1357.github.io/tunenote-site/zh-Hans/ | https://octofox1357.github.io/tunenote-site/zh-Hans/privacy.html | https://octofox1357.github.io/tunenote-site/zh-Hans/support.html | https://octofox1357.github.io/tunenote-site/zh-Hans/terms.html |
| Japanese (日本語) | `ja` | https://octofox1357.github.io/tunenote-site/ja/ | https://octofox1357.github.io/tunenote-site/ja/privacy.html | https://octofox1357.github.io/tunenote-site/ja/support.html | https://octofox1357.github.io/tunenote-site/ja/terms.html |
| Spanish (Español) | `es` | https://octofox1357.github.io/tunenote-site/es/ | https://octofox1357.github.io/tunenote-site/es/privacy.html | https://octofox1357.github.io/tunenote-site/es/support.html | https://octofox1357.github.io/tunenote-site/es/terms.html |
| German (Deutsch) | `de` | https://octofox1357.github.io/tunenote-site/de/ | https://octofox1357.github.io/tunenote-site/de/privacy.html | https://octofox1357.github.io/tunenote-site/de/support.html | https://octofox1357.github.io/tunenote-site/de/terms.html |
| French (Français) | `fr` | https://octofox1357.github.io/tunenote-site/fr/ | https://octofox1357.github.io/tunenote-site/fr/privacy.html | https://octofox1357.github.io/tunenote-site/fr/support.html | https://octofox1357.github.io/tunenote-site/fr/terms.html |
| Portuguese, Brazil (Português (Brasil)) | `pt-BR` | https://octofox1357.github.io/tunenote-site/pt-BR/ | https://octofox1357.github.io/tunenote-site/pt-BR/privacy.html | https://octofox1357.github.io/tunenote-site/pt-BR/support.html | https://octofox1357.github.io/tunenote-site/pt-BR/terms.html |

English pages live at the root of `/docs`; every other language is a subfolder with the same four files (`index.html`, `privacy.html`, `support.html`, `terms.html`) that load `../style.css`. Every page has a language switcher linking to the same page in all eight languages, plus `<link rel="alternate" hreflang>` tags.

The App Store metadata in `../metadata/` points to these URLs. App Store locales map to folders as follows: en-US → root, ko → `ko/`, zh-Hans → `zh-Hans/`, ja → `ja/`, es-ES and es-MX → `es/`, de-DE → `de/`, fr-FR → `fr/`, pt-BR → `pt-BR/`.

To add a language, create a new folder with the four pages and add the language to the switcher (`nav.langs`) and the `hreflang` links on every page.

## Enabling GitHub Pages

1. Push this folder to the `main` branch of `octofox1357/tunenote-site`. The repository must be public, unless your GitHub plan allows Pages on private repositories.
2. On GitHub, open the repository's **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch **main** and folder **/docs**, then click **Save**.
5. Wait a minute or two, then open https://octofox1357.github.io/tunenote-site/ to check that it loads.

All links are relative, so the site works under the `/TuneNote/` path.

## Before release

- If the policy changes, update the effective date (currently 2026-12-06) on the privacy and terms pages in every language.


Support contact: GitHub Issues on this public repository (https://github.com/octofox1357/tunenote-site/issues). No email address is published.
