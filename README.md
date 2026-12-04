# Vero Seoul — Partner Preview 1.0

Bilingual Italian gourmet concept for Seoul. Illustrative catalogue only: no real orders, payments, subscriptions or shipments.

- [Korean preview](https://lored22.github.io/Lorenzo-Doro/?lang=ko)
- [English preview](https://lored22.github.io/Lorenzo-Doro/?lang=en)

Three gift-box concepts and seven pantry products, with sample KRW prices, responsive WebP imagery, system fonts and a guided demo checkout. Suppliers, packaging, ingredients, allergens, prices, import compliance and fulfilment remain subject to validation.

## Run locally

```sh
python3 -m http.server 8080
```

Open http://localhost:8080. No runtime package dependencies.

## Checks

Node 20+ (CI uses 22).

```sh
node --check app.js
node --test tests/app.test.cjs
npm install --no-save --package-lock=false playwright@1.56.1
npx playwright install --with-deps chromium
node tests/browser.cjs
```

The browser suite uses port 4173 and tests EN/KO at 360, 768 and 1440px, responsive image selection, catalogue, checkout, language switching and history. CI runs Node and Chromium checks; Pages publishes runtime files only after its checks succeed. Consult Actions for evidence on the exact commit; this README does not certify a passing run.

## Privacy and limitations

Only language and demo cart are stored locally. Delivery fields remain transient; use fictional sample data. No payment or submission service is implemented. No external font requests. English static catalogue remains readable without JavaScript. Language query links select the UI language; social crawlers may still display English metadata.

## Remaining manual acceptance

Verify hosted Pages, iOS Safari and Android Chrome on physical devices, high-DPR images, Korean copy with a native reviewer, visual layout, keyboard and screen-reader accessibility, blocked storage and actual network traffic. Automated Chromium is not proof of these checks.

## Deployment

GitHub Pages uses GitHub Actions. Pushes to main trigger publication; pull requests do not publish. Runtime: index.html, styles.css, app.js and assets/. Before commercial launch validate suppliers, Korean import and labelling requirements, taxes, delivery, payments and privacy terms.
