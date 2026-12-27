---
layout: "solution"
title: "CarDekho Data Collection & Monitoring | Nextract"
description: "Collect public CarDekho new car specs, ex-showroom/on-road prices and used car listings by city. Custom data feeds for auto and finance teams."
h1: "CarDekho vehicle specs, on-road prices and used car data"
short_name: "CarDekho"
parent_name: "Automotive"
parent_url: "/services/automotive-scraping/"
answer: "Track publicly visible CarDekho vehicle data through custom feeds by city, covering new-car variants, specifications, ex-showroom prices and used-car asking prices."
fields_title: "What CarDekho data can you get?"
uses_title: "How teams use CarDekho data"
watch_title: "What to know about CarDekho data"
boundary: "seller phone numbers, buyer leads, private dealer portals or personal contact data."
fields: [{"name": "Vehicle identity", "detail": "Make, model, variant, fuel type, transmission and model year."}, {"name": "New-car pricing", "detail": "Ex-showroom and publicly shown on-road price by city."}, {"name": "Used-car listings", "detail": "Asking price, odometer, ownership count and city."}, {"name": "Specifications", "detail": "Engine, mileage, dimensions and safety features."}, {"name": "Listing status", "detail": "Active, price-changed or removed over time."}, {"name": "City", "detail": "Location-specific pricing across Indian metros."}]
uses: [{"name": "Auto pricing intelligence", "detail": "Track used-car asking prices by make, model, year and city."}, {"name": "Variant spec databases", "detail": "Keep structured new-car specifications up to date."}, {"name": "Lending & insurance", "detail": "Benchmark vehicle values for underwriting and residual models."}, {"name": "Market supply", "detail": "Monitor inventory volume by fuel type and segment."}]
watch: [{"name": "No personal contacts", "detail": "We never collect seller phone numbers or personal details."}, {"name": "Variant accuracy", "detail": "Exact trim and transmission must match for fair price comparisons."}, {"name": "City-level taxes", "detail": "On-road prices vary by state and city."}]
faqs: [{"q": "Do you collect seller phone numbers?", "a": "No. We only collect public vehicle, specification and pricing fields."}, {"q": "Can you track used car prices by city?", "a": "Yes, structured by make, model, variant, year and city."}]
related: [{"name": "Cars24", "url": "/brands/cars24-data/"}, {"name": "Automotive", "url": "/services/automotive-scraping/"}]
sample: "{\n  \"platform\": \"cardekho\",\n  \"make\": \"Sample Motors\",\n  \"model\": \"Compact SUV\",\n  \"variant\": \"ZX AT\",\n  \"year\": 2023,\n  \"city\": \"Pune\",\n  \"asking_price\": 1125000,\n  \"currency\": \"INR\",\n  \"km\": 24000\n}"
---
