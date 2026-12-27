---
layout: "solution"
title: "Myntra Fashion Price & Size Data | Nextract"
description: "Myntra styles, prices, discounts, size availability and ratings for fashion brands, buyers and pricing teams in India."
h1: "Myntra styles, sizes and discounts"
short_name: "Myntra"
answer: "Set up scoped, compliant custom feeds of public Myntra listings with style, price, discount, size availability and rating. Buying teams use them to see which styles are discounted and which sizes run out first."
fields_title: "What Myntra data can you get?"
uses_title: "How teams use Myntra data"
watch_title: "What to know about Myntra data"
boundary: "shopper accounts, order or return history, or customer photos."
parent_url: "/services/fashion-beauty-scraping/"
parent_name: "Fashion and beauty"
fields: [{"name": "Style", "detail": "Style ID, brand, title, colour, fabric and fit."}, {"name": "Price", "detail": "MRP, selling price, discount and visible coupon."}, {"name": "Sizes", "detail": "Each size with its availability."}, {"name": "Ratings", "detail": "Average score and rating count."}, {"name": "Placement", "detail": "Position in category, brand and search pages."}, {"name": "New styles", "detail": "First seen date by brand and category."}]
uses: [{"name": "Sale analysis", "detail": "Compare discount depth across brands during sale events."}, {"name": "Size curves", "detail": "Learn which sizes sell out earliest in each category."}, {"name": "Brand benchmarking", "detail": "Compare style count, average price and rating."}, {"name": "Trend research", "detail": "Count new arrivals by colour, print and fabric."}]
watch: [{"name": "High MRPs exaggerate discounts", "detail": "Selling price over time is a better measure."}, {"name": "Colours may be separate styles", "detail": "Group them before counting a brand's range."}, {"name": "Coupons are not universal", "detail": "Only publicly visible offers are recorded."}]
faqs: [{"q": "Can Myntra sizes be tracked?", "a": "Yes. Every size can have its own availability value and history."}, {"q": "Can I compare my brand with competitors?", "a": "Yes. We can compare range size, price bands, discounts, ratings and new launches."}, {"q": "Can sale events be monitored more often?", "a": "Yes. Frequency can increase for the event and return to normal afterwards."}]
related: [{"name": "Nykaa", "url": "/brands/nykaa-data/"}, {"name": "Fashion and beauty", "url": "/services/fashion-beauty-scraping/"}]
sample: "{\n  \"style_id\": \"20000001\",\n  \"brand\": \"Sample Ethnic\",\n  \"title\": \"Printed Cotton Kurta\",\n  \"mrp\": 2199,\n  \"price\": 879,\n  \"discount_pct\": 60,\n  \"currency\": \"INR\",\n  \"sizes\": {\n    \"S\": true,\n    \"M\": true,\n    \"L\": false,\n    \"XL\": false\n  },\n  \"rating\": 4.2\n}"
---
