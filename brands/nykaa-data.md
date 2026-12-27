---
layout: "solution"
title: "Nykaa Beauty Price & Shade Data | Nextract"
description: "Nykaa beauty prices, shades, sizes, offers, ingredients and ratings for cosmetics and personal care brands in India."
h1: "Nykaa beauty data by shade and size"
short_name: "Nykaa"
answer: "Set up scoped, compliant custom feeds of public Nykaa listings, covering shades, sizes, prices, offers, ingredients and ratings. Beauty brands use them to track range gaps and compare price per millilitre or gram."
fields_title: "What Nykaa data can you get?"
uses_title: "How teams use Nykaa data"
watch_title: "What to know about Nykaa data"
boundary: "shopper profiles, skin details, customer photos or purchase histories."
parent_url: "/services/fashion-beauty-scraping/"
parent_name: "Fashion and beauty"
fields: [{"name": "Product", "detail": "Brand, name, category, concern and formulation."}, {"name": "Shades and sizes", "detail": "Every option with its price and availability."}, {"name": "Unit price", "detail": "Price per ml or gram."}, {"name": "Ingredients", "detail": "Published ingredient list and claims."}, {"name": "Offers", "detail": "Gift with purchase, bundle and discount details."}, {"name": "Ratings", "detail": "Score, rating count and review count."}]
uses: [{"name": "Shade range checks", "detail": "Compare foundation and concealer coverage between brands."}, {"name": "Mini versus full size", "detail": "Track how unit price changes by size."}, {"name": "Ingredient trends", "detail": "Count launches containing niacinamide, retinol or ceramides."}, {"name": "Gift offers", "detail": "See when brands use gifts instead of direct discounts."}]
watch: [{"name": "Shade names are not standard", "detail": "Undertone and depth can be mapped after a sample review."}, {"name": "Gifts have value too", "detail": "A constant price may still hide a promotion."}, {"name": "Claims need care", "detail": "We record the brand's wording and do not verify product claims."}]
faqs: [{"q": "Can each shade be tracked separately?", "a": "Yes. Shade, size, price and stock are separate fields."}, {"q": "Can you collect ingredient lists?", "a": "Yes, when they are published. The original wording is retained for checking."}, {"q": "Can free gifts be recorded?", "a": "Yes. Gift and bundle conditions are stored apart from price discounts."}]
related: [{"name": "Myntra", "url": "/brands/myntra-data/"}, {"name": "Review intelligence", "url": "/review-intelligence/"}]
sample: "{\n  \"brand\": \"Sample Beauty\",\n  \"product\": \"Matte Foundation\",\n  \"shade\": \"Warm Beige 220\",\n  \"size_ml\": 30,\n  \"price\": 899,\n  \"unit_price\": 29.97,\n  \"currency\": \"INR\",\n  \"in_stock\": true,\n  \"offer\": \"Free mini primer\",\n  \"rating\": 4.3\n}"
---
