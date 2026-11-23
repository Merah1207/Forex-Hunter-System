# Forex Hunter System — PWA v1.0

## Run locally
1. Extract the ZIP.
2. Open a terminal in this folder.
3. Run `python -m http.server 8000`
4. Visit `http://localhost:8000`

A service worker and PWA installation prompt require localhost or HTTPS. Opening `index.html` directly will show the app, but offline caching/install may not work.

## Included in v1
- English default plus seven UI language choices (English, Vietnamese, Simplified Chinese, Spanish, French, Japanese, Korean).
- Five starter lessons with explanations, examples, quizzes and source links.
- Mastery gate: 80% required to mark a lesson mastered and unlock the next lesson.
- Local progress persistence using browser localStorage.
- Daily review selected randomly from mastered lessons.
- Position-size calculator (educational estimate).
- Installable PWA manifest, icon and service worker.

## Important limitations
- This is a front-end prototype. Progress is stored only in the current browser/device; there is no account, cloud sync or multi-device backup.
- Some translations currently cover the app interface; lesson content is authored in English in this release.
- Daily review currently selects one random mastered lesson. A later version should add a spaced-repetition scheduler, question bank and review scheduling.
- Chart exercises, historical chart replay, user-created trading journal, backend authentication and production-grade accessibility/security testing are planned for later releases.
- This tool is educational, not investment advice or a trading signal service. FX and leveraged products carry substantial risk.

## Sources used in starter lessons
- BabyPips School of Pipsology: https://www.babypips.com/learn/forex
- CFTC Forex customer advisory: https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/CustomerAdvisory_MustKnowForex.html
- BIS 2025 FX turnover report: https://www.bis.org/statistics/rpfx25_fx.pdf
- CME Group FX education: https://www.cmegroup.com/education/courses/introduction-to-fx.html
- CME Group technical analysis: https://www.cmegroup.com/education/courses/technical-analysis.html
