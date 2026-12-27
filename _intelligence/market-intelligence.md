---
layout: "solution"
title: "Market Intelligence from Public Web Data | Nextract"
description: "Measure category size on the shelf, price bands, new brands and range gaps using public product data collected in a consistent way."
h1: "Understand a market before you enter it"
short_name: "Market intelligence"
answer: "Market intelligence from web data shows which brands are present, what they sell, how they price and how shoppers rate them. It describes the visible market. It does not reveal private sales figures."
boundary: "confidential sales, private company data or information from someone else's account."
parent_url: "/intelligence/"
parent_name: "Commerce intelligence"
fields: [{"name": "Brand count", "detail": "Active brands and products in a category."}, {"name": "Price bands", "detail": "Products grouped into low, middle and premium ranges."}, {"name": "Range features", "detail": "Sizes, flavours, materials or specifications offered."}, {"name": "New entries", "detail": "Brands and products seen for the first time."}, {"name": "Ratings", "detail": "Score and rating growth by brand."}, {"name": "Visibility", "detail": "Share of category or search positions."}]
uses: [{"name": "New product planning", "detail": "Find features or price bands with little choice."}, {"name": "Market entry", "detail": "Compare competition across countries or channels."}, {"name": "Investor research", "detail": "Track brand growth signals over time."}, {"name": "Category reviews", "detail": "Bring consistent market evidence to retailer meetings."}]
watch: [{"name": "Products are not sales", "detail": "A brand with many listings may still sell very little."}, {"name": "Categories need clear rules", "detail": "Agree what counts before comparing totals."}, {"name": "One date is a snapshot", "detail": "Trends need repeated collection using the same method."}]
faqs: [{"q": "Can web data show market size?", "a": "It can show the number of products, brands, prices and ratings. Sales value needs an estimate or licensed data."}, {"q": "How long should a market be tracked?", "a": "One collection is enough for a snapshot. Use at least eight to twelve weeks to see changes."}, {"q": "Can several countries be compared?", "a": "Yes. We use common categories and units while keeping local currency."}]
related: [{"name": "Price intelligence", "url": "/intelligence/price-intelligence/"}, {"name": "Custom Solutions", "url": "/enterprise/"}]
sample: "{\n  \"category\": \"Protein bars\",\n  \"market\": \"India\",\n  \"active_brands\": 46,\n  \"active_products\": 380,\n  \"median_price_per_100g\": 145,\n  \"currency\": \"INR\",\n  \"new_products_30d\": 21,\n  \"top_gap\": \"High protein, under INR 60\"\n}"
---
