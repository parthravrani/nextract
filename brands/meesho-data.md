---
layout: "solution"
title: "Meesho Product & Price Data | Nextract"
description: "Meesho product prices, ratings, suppliers and category trends for value-focused brands and sellers in India. Custom data feeds."
h1: "Meesho data for value-focused categories"
short_name: "Meesho"
answer: "Set up scoped, compliant custom feeds of public Meesho listings, including price, rating, supplier and product options. They help brands understand low-price categories where many sellers offer nearly the same item."
fields_title: "What Meesho data can you get?"
uses_title: "How teams use Meesho data"
watch_title: "What to know about Meesho data"
boundary: "buyer or reseller details, order information and supplier contacts."
parent_url: "/e-commerce/"
parent_name: "E-commerce"
fields: [{"name": "Listing", "detail": "Product ID, title, category, images and options."}, {"name": "Price", "detail": "Listed price, discount and visible return choices."}, {"name": "Supplier", "detail": "Public shop name, rating and product count."}, {"name": "Ratings", "detail": "Score, rating count and review count."}, {"name": "Similar items", "detail": "Listings grouped by product features."}, {"name": "Category position", "detail": "Rank in category or search results."}]
uses: [{"name": "Price floor research", "detail": "Find the common low price for a product type."}, {"name": "Supplier comparison", "detail": "Compare similar products by rating and price."}, {"name": "Brand checks", "detail": "Find listings that use your brand name for manual review."}, {"name": "Assortment planning", "detail": "Study popular styles and price points in value fashion."}]
watch: [{"name": "Many near-identical listings", "detail": "Grouping by features gives a truer count of real products."}, {"name": "Unbranded items are hard to match", "detail": "Results carry a confidence level."}, {"name": "Lowest price can mislead", "detail": "Rating, returns and quality need to be considered too."}]
faqs: [{"q": "Can similar Meesho listings be grouped?", "a": "Yes. We group them using title, attributes and permitted image comparison, then mark confidence."}, {"q": "Can you find misuse of my brand name?", "a": "We can flag matching listings for your team or lawyer to review. We do not decide whether an item is counterfeit."}, {"q": "Can prices be tracked by category?", "a": "Yes. We can report the lowest, middle and highest prices for a defined category."}]
related: [{"name": "Flipkart", "url": "/flipkart/"}, {"name": "Fashion and beauty", "url": "/services/fashion-beauty-scraping/"}]
sample: "{\n  \"product_id\": \"M100001\",\n  \"title\": \"Rayon Printed Kurti\",\n  \"price\": 289,\n  \"currency\": \"INR\",\n  \"supplier\": \"Sample Textiles\",\n  \"supplier_rating\": 4.0,\n  \"rating\": 3.9,\n  \"rating_count\": 6400,\n  \"sizes\": [\n    \"M\",\n    \"L\",\n    \"XL\",\n    \"XXL\"\n  ]\n}"
---
