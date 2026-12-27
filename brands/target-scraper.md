---
layout: "solution"
title: "Target Price, Promotion & Pickup Data | Nextract"
description: "Target product prices, sale labels, store pickup status and owned-brand data for US retail pricing and category teams."
h1: "Target data for US category teams"
short_name: "Target"
answer: "Set up scoped, compliant custom feeds of public Target listings, with price, promotion, rating and pickup availability. Owned brands can be tagged, so you can compare them with national brands in the same category."
fields_title: "What Target data can you get?"
uses_title: "How teams use Target data"
watch_title: "What to know about Target data"
boundary: "member accounts, personal offers or purchase data."
parent_url: "/e-commerce/"
parent_name: "E-commerce"
fields: [{"name": "Product", "detail": "TCIN, title, brand, UPC when shown, category and variants."}, {"name": "Price", "detail": "Regular, sale and clearance price."}, {"name": "Promotion", "detail": "Public offer text, dates and conditions."}, {"name": "Pickup", "detail": "Store pickup and delivery status by location."}, {"name": "Owned brands", "detail": "Target brands tagged from an agreed list."}, {"name": "Ratings", "detail": "Score, count and secondary ratings when displayed."}]
uses: [{"name": "Owned brand comparison", "detail": "Track the price gap between Target brands and yours."}, {"name": "Seasonal resets", "detail": "See new and clearance items around school and holiday seasons."}, {"name": "Promotion checks", "detail": "Confirm that agreed offers are visible."}, {"name": "Regional availability", "detail": "Compare pickup status across selected stores."}]
watch: [{"name": "Offers may need membership", "detail": "Public price and member offer are kept separate."}, {"name": "Price can depend on store", "detail": "We record the selected store with each check."}, {"name": "Colour variants differ", "detail": "Clearance may apply to one colour only."}]
faqs: [{"q": "Can Target prices be tracked by store?", "a": "Yes, where the site shows a price or pickup message for the selected store."}, {"q": "Can you identify Target owned brands?", "a": "Yes. They are tagged from a list agreed with your team."}, {"q": "Are member deals included?", "a": "Only when the terms are public. Personalised offers are not collected."}]
related: [{"name": "Walmart", "url": "/walmart/"}, {"name": "Home improvement", "url": "/services/home-improvement-scraping/"}]
sample: "{\n  \"tcin\": \"80000001\",\n  \"title\": \"Cotton Bath Towel\",\n  \"brand\": \"Sample Home\",\n  \"price\": 8.0,\n  \"regular_price\": 10.0,\n  \"currency\": \"USD\",\n  \"store\": \"Minneapolis North\",\n  \"pickup\": \"Ready today\",\n  \"rating\": 4.4\n}"
---
