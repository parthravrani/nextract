---
layout: "solution"
title: "Tata 1mg Medicine & Lab Price Data | Nextract"
description: "Public Tata 1mg medicine prices, salt composition, pack sizes, stock and lab package details for healthcare market research."
h1: "Tata 1mg prices by composition and pack"
short_name: "Tata 1mg"
answer: "Track publicly visible Tata 1mg product listings by brand, composition, strength and pack. The data through custom feeds supports pricing and market research. It contains no patient, prescription or order information."
fields_title: "What Tata 1mg data can you get?"
uses_title: "How teams use Tata 1mg data"
watch_title: "What to know about Tata 1mg data"
boundary: "patient profiles, prescriptions, consultations, orders or test results."
parent_url: "/services/healthcare-scraping/"
parent_name: "Pharmacy and health"
fields: [{"name": "Medicine", "detail": "Brand, manufacturer, composition, strength and form."}, {"name": "Pack and price", "detail": "Pack size, MRP, selling price and unit price."}, {"name": "Availability", "detail": "Status by location when displayed."}, {"name": "Prescription label", "detail": "Whether the page says a prescription is needed."}, {"name": "Lab packages", "detail": "Tests included, price and preparation notes."}, {"name": "Wellness range", "detail": "Brand, size, price and rating."}]
uses: [{"name": "Generic price bands", "detail": "Compare brands that share composition and strength."}, {"name": "Stock monitoring", "detail": "Watch public availability for priority medicines."}, {"name": "Lab package comparison", "detail": "Compare actual tests instead of package names."}, {"name": "OTC pricing", "detail": "Follow vitamins, devices and personal care products."}]
watch: [{"name": "Release type matters", "detail": "Regular and sustained-release products must stay separate."}, {"name": "Pack sizes vary", "detail": "Price per tablet is needed for a fair comparison."}, {"name": "Not a substitution guide", "detail": "Matching supports market analysis and is not medical advice."}]
faqs: [{"q": "Does this include patient information?", "a": "No. Only public product, price and package details are collected."}, {"q": "Can medicines with the same composition be grouped?", "a": "Yes, by composition, strength, form and release type."}, {"q": "Can lab packages be compared?", "a": "Yes. We list the included tests so packages can be compared accurately."}]
related: [{"name": "PharmEasy", "url": "/brands/pharmeasy-data/"}, {"name": "Pharmacy and health", "url": "/services/healthcare-scraping/"}]
sample: "{\n  \"brand\": \"Samplemet 500\",\n  \"composition\": \"Metformin 500 mg\",\n  \"form\": \"Tablet\",\n  \"pack\": 15,\n  \"mrp\": 31.5,\n  \"price\": 26.8,\n  \"unit_price\": 1.79,\n  \"currency\": \"INR\",\n  \"prescription_label\": true,\n  \"in_stock\": true\n}"
---
