---
layout: "solution"
title: "Best Buy Electronics Price & Stock Data | Nextract"
description: "Best Buy model numbers, prices, open-box offers, specifications and store pickup data for electronics pricing teams."
h1: "Best Buy prices matched by model number"
short_name: "Best Buy"
answer: "Track publicly visible Best Buy product data through custom feeds by SKU and model number. New and open-box offers are separated, which prevents a used-condition price from looking like a competitor's discount."
fields_title: "What Best Buy data can you get?"
uses_title: "How teams use Best Buy data"
watch_title: "What to know about Best Buy data"
boundary: "customer accounts, membership records or purchase histories."
parent_url: "/services/electronics-scraping/"
parent_name: "Electronics"
fields: [{"name": "Identity", "detail": "SKU, model number, brand, colour and category."}, {"name": "New price", "detail": "Current, regular and sale price."}, {"name": "Open box", "detail": "Condition grade and price when available."}, {"name": "Specifications", "detail": "Technical attributes in name and value pairs."}, {"name": "Fulfilment", "detail": "Shipping date and store pickup status."}, {"name": "Bundles", "detail": "Included items, gift offers and savings."}]
uses: [{"name": "Model matching", "detail": "Compare exact electronics models across US retailers."}, {"name": "Open-box research", "detail": "Study the discount for each condition grade."}, {"name": "Launch follow-up", "detail": "Record price and stock from pre-order onwards."}, {"name": "Specification comparison", "detail": "Build side-by-side category tables."}]
watch: [{"name": "Retailer-specific models", "detail": "Some model numbers are made for one retailer, which limits exact comparison."}, {"name": "Bundles hide item price", "detail": "Bundle value is stored apart from the product price."}, {"name": "Open-box stock is local", "detail": "It can vary by store and sell quickly."}]
faqs: [{"q": "Can open-box and new prices be separated?", "a": "Yes. Condition is a separate field, with its own price."}, {"q": "Can products be matched with Amazon or Walmart?", "a": "Yes, using model number and UPC when available, followed by specifications."}, {"q": "Can you track pre-orders?", "a": "Yes. We can record the pre-order date, price, release date and later stock changes."}]
related: [{"name": "Electronics", "url": "/services/electronics-scraping/"}, {"name": "Croma", "url": "/brands/croma-data/"}]
sample: "{\n  \"sku\": \"6000001\",\n  \"model\": \"SX-55Q8\",\n  \"title\": \"55-inch 4K TV\",\n  \"price\": 549.99,\n  \"regular_price\": 699.99,\n  \"open_box_price\": 467.99,\n  \"open_box_grade\": \"Excellent\",\n  \"currency\": \"USD\",\n  \"pickup\": true\n}"
---
