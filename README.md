[Lhh Jobs Scraper](https://apify.com/piotrv1001/lhh-jobs-scraper?fpr=data)

## 🚀 LHH Jobs Scraper

Easily extract job listings from [LHH](https://www.lhh.com) (Lee Hecht Harrison). The **LHH Jobs Scraper** allows you to gather structured job data for career research, market analysis, and recruitment intelligence.

## ✨ Features

- 💼 **Comprehensive Job Data**: Retrieve job titles, locations, contract types, salary ranges, practice areas, descriptions, and posting dates.
- 🔍 **Search-Based Extraction**: Provide LHH search result URLs with filters like job title, location, or category.
- 📄 **Automatic Pagination**: Follows all result pages so you never miss a listing.
- ⚡ **Fast & Efficient**: Blocks unnecessary resources (images, trackers) for faster page loads and lower bandwidth usage.
- 🎯 **Flexible Limits**: Control output with global and per-URL item caps.

## 🛠️ How It Works

1. **Enter Search URLs** – Provide one or more LHH search page URLs (e.g. `https://www.lhh.com/en-us/search-jobs?jobTitle=engineer&jobLocation=new+york`).
2. **Set Limits (optional)** – Configure `maxItems` and `maxItemsPerUrl` to control how many listings are scraped.
3. **Run the Scraper** – Start the process and receive structured job data in the default dataset.

## 📊 Sample Output Data

The scraper provides structured JSON output with key job details. Example:

```
[
    {
        "title": "Senior Software Engineer",
        "location": "New York, NY",
        "contractType": "Full-Time",
        "practiceArea": "Technology",
        "salaryRange": "$120,000 - $150,000",
        "category": "Technology",
        "postedDate": "2 days ago",
        "jobUrl": "https://www.lhh.com/en-us/job/senior-software-engineer-12345",
        "description": "We are looking for a Senior Software Engineer to join our team...",
        "sourceUrl": "https://www.lhh.com/en-us/search-jobs?jobTitle=engineer",
        "scrapedAt": "2025-01-15T10:30:00.000Z"
    },
    {
        "title": "Marketing Manager",
        "location": "Chicago, IL",
        "contractType": "Contract",
        "practiceArea": "Marketing & Communications",
        "salaryRange": "$80,000 - $100,000",
        "category": "Marketing & Communications",
        "postedDate": "1 week ago",
        "jobUrl": "https://www.lhh.com/en-us/job/marketing-manager-67890",
        "description": "Seeking an experienced Marketing Manager to lead brand strategy...",
        "sourceUrl": "https://www.lhh.com/en-us/search-jobs?jobTitle=marketing",
        "scrapedAt": "2025-01-15T10:31:00.000Z"
    }
]
```

Supercharge your job market research with **LHH Jobs Scraper** today! 🚀