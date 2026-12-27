---
layout: "solution"
title: "JioMart Grocery Price & Stock Data | Nextract"
description: "JioMart grocery prices, pack sizes, offers and pincode availability for FMCG brands comparing metros and smaller cities in India."
h1: "JioMart prices in metros and smaller cities"
short_name: "JioMart"
answer: "Set up scoped, compliant custom feeds of public JioMart listings by pincode, covering price, pack size, offer and availability. They are useful for brands that want to see online grocery coverage beyond the largest cities."
fields_title: "What JioMart data can you get?"
uses_title: "How teams use JioMart data"
watch_title: "What to know about JioMart data"
boundary: "customer accounts, order histories and store partner data."
parent_url: "/services/grocery-scraping/"
parent_name: "Grocery and FMCG"
fields: [{"name": "Product", "detail": "Brand, name, pack size, category and variant."}, {"name": "Price", "detail": "MRP, selling price, discount and unit price."}, {"name": "Pincode", "detail": "Availability and delivery message."}, {"name": "Seller", "detail": "Seller name when displayed."}, {"name": "Offers", "detail": "Bundle and quantity discounts."}, {"name": "Own brands", "detail": "Retailer brands tagged from an agreed list."}]
uses: [{"name": "Smaller city coverage", "detail": "Check whether products reach tier 2 and tier 3 pincodes."}, {"name": "Bulk pack pricing", "detail": "Compare large household packs by unit price."}, {"name": "Own brand comparison", "detail": "Track retailer brands against national products."}, {"name": "General merchandise", "detail": "Follow home, kitchen and personal care ranges."}]
watch: [{"name": "Grocery and marketplace items mix", "detail": "Seller and category help tell them apart."}, {"name": "Coverage varies by pincode", "detail": "A national result cannot represent smaller cities."}, {"name": "Quantity offers change unit price", "detail": "Both single and multi-buy prices are stored."}]
faqs: [{"q": "Can you check smaller cities?", "a": "Yes. Provide the pincodes and we will confirm which ones return public availability."}, {"q": "Can JioMart be compared with BigBasket?", "a": "Yes. Matching products are compared by unit price, offer and city."}, {"q": "Are quantity offers captured?", "a": "Yes. The number of units and total offer price are stored as separate fields."}]
related: [{"name": "BigBasket", "url": "/bigbasket/"}, {"name": "Grocery and FMCG", "url": "/services/grocery-scraping/"}]
sample: "{\n  \"product\": \"Sample Tea 500 g\",\n  \"mrp\": 290,\n  \"price\": 238,\n  \"unit_price\": 476,\n  \"unit\": \"INR/kg\",\n  \"currency\": \"INR\",\n  \"pincode\": \"360001\",\n  \"in_stock\": true,\n  \"offer\": \"Buy 2 for 460\"\n}"
---
