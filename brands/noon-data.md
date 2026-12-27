---
layout: "solution"
title: "Noon Product, Price & Seller Data | Nextract"
description: "Noon product prices, sellers, offers and delivery data for brands selling in the UAE, Saudi Arabia and Egypt. English and Arabic fields."
h1: "Noon data for Gulf and Egypt sellers"
short_name: "Noon"
answer: "Set up scoped, compliant custom feeds of public Noon listings by country. Prices, sellers and product details can be delivered with English and Arabic text side by side, which helps brands check both versions of a listing."
fields_title: "What Noon data can you get?"
uses_title: "How teams use Noon data"
watch_title: "What to know about Noon data"
boundary: "shopper accounts, order data and seller portal information."
parent_url: "/e-commerce/"
parent_name: "E-commerce"
fields: [{"name": "Product", "detail": "SKU, brand, title, category and specifications."}, {"name": "Two languages", "detail": "English and Arabic title and description."}, {"name": "Price", "detail": "Current price, earlier price, coupon and local currency."}, {"name": "Seller", "detail": "Seller name, rating and fulfilment label."}, {"name": "Delivery", "detail": "Delivery date and express label by market."}, {"name": "Rank", "detail": "Search and category position."}]
uses: [{"name": "Market comparison", "detail": "Compare one SKU in AED, SAR and EGP."}, {"name": "Listing quality", "detail": "Find missing or mismatched Arabic content."}, {"name": "Seasonal events", "detail": "Track Ramadan and November sale prices."}, {"name": "Seller checks", "detail": "See which sellers offer your products in each country."}]
watch: [{"name": "Each country is its own market", "detail": "Price, seller and stock must not be combined."}, {"name": "Translations can differ", "detail": "We keep both languages for human review."}, {"name": "Tax treatment varies", "detail": "Compare displayed prices with local tax rules in mind."}]
faqs: [{"q": "Can you collect Arabic and English listings?", "a": "Yes. Both versions can be placed in the same record."}, {"q": "Which countries can be tracked?", "a": "Noon serves the UAE, Saudi Arabia and Egypt. We confirm fields and feasibility for each one."}, {"q": "Can currencies be converted?", "a": "Yes. We retain the local price and add a converted value with its exchange rate date."}]
related: [{"name": "Amazon", "url": "/amazon/"}, {"name": "E-commerce", "url": "/e-commerce/"}]
sample: "{\n  \"sku\": \"N10000001A\",\n  \"country\": \"AE\",\n  \"title_en\": \"Sample Perfume 100 ml\",\n  \"title_ar\": \"عطر تجريبي 100 مل\",\n  \"price\": 129.0,\n  \"was_price\": 189.0,\n  \"currency\": \"AED\",\n  \"seller\": \"Sample Trading\",\n  \"express\": true,\n  \"rating\": 4.4\n}"
---
