[Company Organization Scraper Apollo Linkedin](https://apify.com/peakydev/company-organization-scraper-apollo-linkedin?fpr=data)

# Organization Scraper

Extract up to 30K company leads per run similar to Apollo from over 100M verified companies updated daily.

## 📈 Performance

- Up to `30k` leads per run .
- Robust **Filters** to narrow your search
- 🔥 Actor tracks your progress across all runs and **starts from last scraped page**, skipping leads already fetched.

## 📌 Best Practices

- **Start with Fewer Filters**: Begin with 2–3 essential filters and add more gradually.
- **Broaden the Location:** Try searching by country instead of state if you’re not getting matches.
- **Check for Typos**: Ensure spelling is correct as small typos can yield zero results.
- If the scraper fails before scraping all leads, check the Logs for detailed report or open an issue.

---

## 👀 Progress Tracking

By default, the actor automatically keeps track of your progress **for each Filter you provide**. So, if you give it exact same Filter again or resurrect run, it **doesn’t start all over from first page**, instead, it picks up right where you left off and continues scraping from the last page it reached.

## Run Policy:

> - **Minimum Charge**: Each run requires a minimum of `100` leads. If fewer than 100 are found, you’ll still be charged for 100. To avoid this, make sure you use filters that are not too narrow.
> - **Paid Apify User**: As low as $1 for every 1k leads the Actor finds. Check Pricing to learn more.
> - **Free Apify User Limit**: Free users can extract only `100` leads. The rate is `$2/1k` leads. Upgrade to paid Apify plan to enjoy premium features.
> - **Timeout**: It takes less than `5` mins to pull 1k leads. Configure your run limit accordingly

### Sample Input

- These are sample input you can use

```
{
  "companyName": "Apify",
  "companyEmployeeSize": [
    "0 - 1",
    "2 - 10",
    "11 - 50",
    "5001 - 10000",
    "10000+"
  ],
  "companyCountry": [
    "United States"
  ],
  "companyState": [
    "California"
  ],
  "companyDomain": "apify.com",
  "industry": [
    "Public Safety",
    "Hospitality"
  ],
  "technology": [
    "Python",
    "AWS",
    "Salesforce"
  ],
  "industryKeywords": [
    "AI"
  ],
  "revenue": [
    "< 1M",
    "1M-10M",
    "11M-100M",
    "101M-500M",
    "501M-1B",
    "1B+"
  ],
  "businessModel": [
    "Product",
    "Services",
    "Solutions"
  ],
  "totalResults": 30000
}
```

## 📦 Sample Output

Each scraped lead is saved in a well structured format in the Apify dataset.

## ⚠️ Disclaimer

- Use responsibly and in compliance with all applicable laws, regulations, and governing policies. We assume no liability for misuse/abuse

## 🤝 Support

Need help? Contact us directly at [peakydev00@gmail.com](mailto:peakydev00@gmail.com) or open an issue on the "Issues" tab.

> We Available to create custom scrapers tailored to your needs. Contact us today

---

*Made with ❤️ by Peaky Dev (Anonymous minds in the shadows of code)*