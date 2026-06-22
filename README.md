[Gartner Reviews Crawler](https://apify.com/actor_builder/gartner-reviews-crawler?fpr=data)

# Gartner Reviews Scraper (Python)

Powerful Apify actor for scraping product reviews from Gartner.com using Python, Scrapy, and browser impersonation.

## Features

- **Complete Data Extraction**: Extracts all 20 review fields including ratings, summaries, company info, and reviewer details
- **Browser Impersonation**: Uses scrapy-impersonate with Chrome 110 fingerprint to bypass bot detection
- **Automatic Pagination**: Efficiently handles pagination to scrape all available reviews
- **Configurable Limits**: Set maximum number of reviews to scrape
- **Residential Proxies**: Supports Apify residential proxies for reliable scraping

## Input Configuration

### URLs (required)

List of Gartner product review page URLs to scrape. Example:

```
https://www.gartner.com/reviews/market/workplace-social-software/vendor/adobe/product/adobe-acrobat/
```

### Item Limit

Maximum number of reviews to scrape. Set to 0 for unlimited (scrape all available reviews).

### Proxy Configuration

Configure proxy settings. Residential proxies are highly recommended for Gartner.com to avoid blocking.

## Output Format

Each review contains 20 fields:

```
{
  "reviewId": 5948002,
  "formattedReviewDate": "Jun 2, 2025",
  "reviewSourceCode": 3,
  "reviewIncentiveCode": 2,
  "productNames": "Adobe Acrobat",
  "reviewRating": 4,
  "industryCd": 268,
  "industryName": "Manufacturing",
  "companySizeCd": 9901,
  "companySize": "3B - 10B USD",
  "jobTitle": "AUTOMATION ENGINEER",
  "reviewSummary": "Review text...",
  "reviewHeadline": "Review title...",
  "upVotes": 0,
  "functionCd": 228,
  "function": "Engineering - Other",
  "partnerReview": false,
  "productSeoNames": ["adobe-acrobat"],
  "vendorSeoName": "adobe",
  "marketSeoName": "workplace-social-software"
}
```

## Technical Details

- **Spider Engine**: Scrapy with scrapy-impersonate
- **Browser Impersonation**: Chrome 110 TLS fingerprint
- **Concurrency**: Configurable concurrent requests
- **Retry Logic**: Automatic retries on failures with exponential backoff

## Use Cases

- Market research and competitive analysis
- Product review aggregation
- Sentiment analysis of enterprise software
- Lead generation from reviewer data
- Trend analysis across industries

## Notes

- Gartner.com has strong bot detection - residential proxies are highly recommended
- The scraper respects rate limits and includes delays between requests
- All data is extracted from Gartner's public API endpoints