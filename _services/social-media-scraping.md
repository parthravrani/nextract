---
layout: "solution"
title: "Public Conversation & Brand Mention Data | Nextract"
description: "Brand and topic monitoring from news, forums, reviews, podcasts and official platform APIs. No logged-in scraping and no personal profiles."
h1: "Public conversation data, collected carefully"
short_name: "Public conversations"
answer: "Nextract helps brands follow public discussion through news, blogs, forums, review totals and official platform APIs. We do not scrape behind logins, use fake accounts or build profiles of individuals."
fields_title: "What can be included?"
watch_title: "How we keep this work responsible"
boundary: "private or logged-in content, personal profiles, follower lists, direct messages, contact details or data about children."
fields: [{"name": "Brand mentions", "detail": "Topic, source, date, link and a short excerpt where reuse is allowed."}, {"name": "Themes and sentiment", "detail": "Topics and sentiment summarised by brand, product and week."}, {"name": "Video and channel statistics", "detail": "Public counts from official APIs, within their terms."}, {"name": "Review trends", "detail": "Rating distribution and common themes at product level."}, {"name": "News coverage", "detail": "Headline, publisher, date, topic and link."}, {"name": "Your own accounts", "detail": "Performance data from channels you own and authorise."}]
uses: [{"name": "Launch tracking", "detail": "See what people praise or question after a product release."}, {"name": "Issue detection", "detail": "Notice a sudden rise in complaints about a feature or batch."}, {"name": "Share of voice", "detail": "Compare how often brands appear in a defined set of sources."}, {"name": "Content planning", "detail": "Find questions that customers ask repeatedly."}]
watch: [{"name": "Official access first", "detail": "If a platform offers an API or licence for the use, that is the route we recommend."}, {"name": "Totals over individuals", "detail": "Reports focus on themes and counts. Usernames are removed unless there is a clear lawful need."}, {"name": "Some requests are declined", "detail": "We turn down people search, contact harvesting, follower lists and private groups."}]
faqs: [{"q": "Do you scrape Instagram, Facebook or LinkedIn?", "a": "No. For those networks we work with official APIs, licensed providers or accounts you own and authorise."}, {"q": "Is scraping public social media legal?", "a": "It depends on the country, the platform, how the data is accessed and whether it is personal. Courts have reached different results, so we review each request and suggest legal advice for sensitive uses."}, {"q": "Can you measure brand sentiment without usernames?", "a": "Yes. Sentiment and themes can be reported in total, without identifying who wrote each post."}, {"q": "Can I connect my own social accounts?", "a": "Yes, through the platform's official authorisation process."}]
related: [{"name": "News and media", "url": "/services/news-media-scraping/"}, {"name": "Review intelligence", "url": "/review-intelligence/"}, {"name": "Data collection policy", "url": "/compliance/"}]
sources: ["News sites", "Blogs", "Public forums", "Podcast directories", "Official platform APIs"]
sample: "{\n  \"brand\": \"Sample Audio\",\n  \"topic\": \"Battery life\",\n  \"source_type\": \"forum\",\n  \"published\": \"2026-12-18\",\n  \"sentiment\": \"negative\",\n  \"mentions_this_week\": 42,\n  \"change_vs_last_week\": 0.31,\n  \"source_url\": \"https://example.com/thread/1204\"\n}"
---
