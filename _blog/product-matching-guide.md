---
layout: post
title: "Product Matching: How to Compare the Same Item Across Stores"
description: "How to match products across online stores using identifiers, attributes and confidence levels, with examples and a testing method."
category: "Price Intelligence"
date: 2026-12-24
author: "Nextract Team"
read_time: 6
permalink: /blog/product-matching-guide/
---

Price comparison only works when the products are truly the same. **Product matching** links your item to the same or a similar item in another store.

## Exact and similar matches are different

- **Exact match:** same brand, model, size and pack
- **Variant match:** same product in a different size or colour
- **Similar match:** another brand that serves the same need

Use exact matches for price checks. Use similar matches for range and market research.

## Match in this order

1. **Barcode or GTIN**, when it is available and reliable
2. **Brand and model number**
3. **Size, pack and colour**
4. **Title and description**
5. **Image**, as extra evidence where use is allowed

A similar title is not enough. "Phone 128 GB" and "Phone 256 GB" look alike in text but are different products.

## Handle packs before price

| Listing | Price | Quantity | Unit price |
|---|---|---|---|
| Coffee 100 g | ₹300 | 100 g | ₹3.00 per g |
| Coffee 2 × 100 g | ₹540 | 200 g | ₹2.70 per g |

The second pack costs more, but each gram is cheaper.

## Use confidence levels

Give every match a level such as high, medium or low. High-confidence matches can go into reports. Medium ones need a person to check them. Low ones should be left out of pricing decisions.

## Test the result

Take 200 random matches and have someone review them.

Precision % = correct matches ÷ matches reviewed × 100

If 190 are correct, precision is **95%**. Also check how many real matches were missed, because a cautious system can look accurate while covering very few products.

## When to recheck

Listings change. Recheck a match when its title, image, size or price changes sharply. A sudden 60% price drop is often a changed variant, not a sale.

For ready-made fields, see [Amazon](/amazon/), [Flipkart](/flipkart/) and [Croma](/brands/croma-data/).
