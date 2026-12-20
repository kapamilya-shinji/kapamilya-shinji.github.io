# Shinji Sakiyama Official Website — Agent Guide

This repository is the official website of Shinji Sakiyama (https://kapamilya-shinji.github.io/), published with GitHub Pages from `main`. The site is in five languages: Japanese (`ja`, default), English (`en`), Tagalog (`tl`), Cebuano (`ceb`) and Spanish (`es`). Every visible text and every screen reader label must exist in all five.

- `index.html`: home page (profile, music player, software, contact form). Texts live in the `translations` object; elements use `data-i18n`, `data-i18n-aria-label` and `data-i18n-placeholder`.
- `news/index.html`: **App news** (apps and software).
- `music-news/index.html`: **Music news** (songs and music).
- `llms.txt`, `sitemap.xml`, `robots.txt`: information for search engines and AI crawlers. Keep them in step with the pages.
- Accessibility target: WCAG 2.2 Level AAA in all three themes (7:1 contrast or more, 48 px targets, visible focus, language of parts marked with `lang`). WCAG 3.0 is still a W3C draft.

## 2. News Page Rule (お知らせページ更新の鉄則)
- **作業が終わったら、ポータルのお知らせページも更新すること。何をしたか、何が変わったかを、利用者にわかる言葉で 5 言語（`ja`, `en`, `tl`, `ceb`, `es`）で書く。**
- When a piece of work is finished and its build or deploy has been verified, also update the news page of the portal repository `kapamilya-shinji/kapamilya-shinji.github.io`.
- **Apps and software** (Kapamilya Serena, Mail, Phone, Recorder, Shield, Windows apps, Kapamilya Voice, Kiku): update ONLY the **App news page** `news/index.html` (https://kapamilya-shinji.github.io/news/).
- **Music** (new songs, releases, music videos): update ONLY the **Music news page** `music-news/index.html` (https://kapamilya-shinji.github.io/music-news/). Never mix app news and music news.
- Add one dated entry at the top of every language section. Say in plain words what was done, what changed for users, and whether users need to do anything (for example update or reinstall the app). No commit hashes, build numbers or developer jargon.
- Write only what actually shipped. If something is only in a test build, say so.
