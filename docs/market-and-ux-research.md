# Vero Seoul — Market and UX evidence, 2026-12-05

## Evidence
- US ITA, 2026-06-29: Korean e-commerce approximately USD 200bn in 2025. https://www.trade.gov/country-commercial-guides/south-korea-ecommerce
- USDA Exporter Guide 2025: USD 20.6bn consumer-oriented agricultural imports in 2024. https://apps.fas.usda.gov/newgainapi/api/Report/DownloadReportByFileName?fileName=Exporter+Guide+Annual_Seoul+ATO_Korea+-+Republic+of_KS2025-0023
- Agriculture and Agri-Food Canada: packaged food retail USD 30bn in 2024, forecast 3.8% CAGR through 2029. https://agriculture.canada.ca/en/international-trade/market-intelligence/reports-and-guides/market-overview-south-korea
- USDA food e-commerce report: 51% of surveyed consumers often buy processed foods online (2024, multiple responses). https://apps.fas.usda.gov/newgainapi/api/Report/DownloadReportByFileName?fileName=South+Korea+Food+Ecommerce+Market_Seoul+ATO_Korea+-+Republic+of_KS2024-0033.pdf
- Seoul district consumption dataset: income column removed May 2026 due to stale underlying data. Do not rank districts by that column. https://data.seoul.go.kr/bsp/wgs/dataView/data300View/5969.do
- Seoul commercial analytics: quarterly sales, population, store counts and consumption indicators. https://golmok.seoul.go.kr/introduce.do
- Baymard checkout research: guest checkout, clear field requirements, fewer unnecessary inputs and address lookup. https://baymard.com/research/checkout-usability ; https://baymard.com/research-articles/zip-code-auto-detection

## Product decisions
Position as curated Italian pantry experiences for gifting and convenient meals, not a commodity supermarket. Keep sample pricing explicit; national figures do not establish demand for Vero Seoul. No district ranking in checkout: all 25 districts in locale-appropriate alphabetical order. No claims of actual coverage. Keep fictional sample checkout, no accounts or payment. Future address lookup requires provider and privacy review.

## District research protocol (not yet scored)
Collect comparable latest-quarter food/retail spending per resident (30%), target customer density (25%), premium retail proxies (20%), delivery cost/service feasibility (15%), potential partner density (10%). Normalize across 25 districts, disclose missing values and sensitivity to weights. Weights are proposed, not empirically calibrated. Use current tax or pension data for income if needed. No ranking until data is collected.

## Competitor and pricing protocol
Sample Kurly, Coupang, Naver Shopping and Kakao Gift; record URL, date, product origin, grams, KRW, delivery, packaging and promotions. Compare KRW/100g and like-for-like gift sets. Validate landed costs, tax, importer margin and fulfilment before setting commercial prices. No competitor price observations collected yet.

## Concierge
Start with deterministic recommendations constrained by actual catalog and budget, transparent explanation and no unsupported allergen claims. No model/API or personal data required. Label as guided recommendations, not AI. Test budget boundaries, bilingual parity and empty results. AI later only if measurable value.

## Acceptance
Test mobile and desktop, both languages, district selection and persistence, guest checkout, keyboard, screen reader, physical Safari/Android, performance and deployment. Targets are not measured results. Native Korean review and local user interviews remain outstanding.
