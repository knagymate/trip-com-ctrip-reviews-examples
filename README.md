# Trip.com & Ctrip Reviews: Python & JavaScript examples

Download hotel reviews from Trip.com and Ctrip (携程) as JSON, CSV or Excel, with four sub-ratings per review and both original and translated text.

These examples use the [Trip.com & Ctrip Reviews Scraper](https://apify.com/knagymate/trip-com-reviews-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Trip.com or Ctrip.

## What you get

- Overall rating plus location, amenities, service and cleanliness ratings given by each reviewer
- Original text, and the translation when Trip.com provides one
- Review date, check-in date, room type, traveler type and reviewer country or region
- Links to photos and videos attached to the review
- The hotel's reply, original and translated
- Filters for rating, language, traveler type, keyword, topic and photos or videos
- Optional hotel insights: review summary by topic and sub-scores next to similar hotels

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 60 real rows. Reviewer, host and review identifiers, links and reply texts are removed, dates are cut to the day and long texts are shortened.

## Who it is for

- **Reputation management:** follow new guest reviews of your own hotels and react to complaints quickly
- **Revenue management:** read scores next to your prices and see where guests feel they got poor value
- **Academic NLP and sentiment research:** collect review text with ratings and dates as labels
- **Competitor monitoring:** compare what guests praise and criticise at nearby hotels

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "startUrls": [
        {
            "url": "https://www.trip.com/hotels/shanghai-hotel-detail-346403/grand-hyatt-shanghai/"
        }
    ],
    "maxReviews": 50
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/trip-com-reviews-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("createDate"), item.get("rating"), item.get("content"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  startUrls: [
    {
      url: "https://www.trip.com/hotels/shanghai-hotel-detail-346403/grand-hyatt-shanghai/"
    }
  ],
  maxReviews: 50
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/trip-com-reviews-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.createDate, item.rating, item.content);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 reviews ≈ $4.02 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 reviews | $0.22 | $0.15 |
| 1,000 reviews | $4.02 | $3.00 |
| 10,000 reviews | $40.02 | $30.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/trip-com-reviews-scraper) always shows the current ones. The examples stop at 50 reviews, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Monitor new reviews | Newest reviews since a date. Move `cutoffDate` forward on every scheduled run. | [monitor-new-reviews.json](examples/monitor-new-reviews.json) | [Run it](https://apify.com/knagymate/trip-com-reviews-scraper) |
| Find complaints | Reviews rated 5 or lower, worst first. | [find-complaints.json](examples/find-complaints.json) | [Run it](https://apify.com/knagymate/trip-com-reviews-scraper) |
| Compare hotels | Two hotels in one run, each with its sub-scores next to the average of similar hotels. | [compare-hotels.json](examples/compare-hotels.json) | [Run it](https://apify.com/knagymate/trip-com-reviews-scraper) |
| Build a Chinese review sample | Reviews originally written in Chinese, from a Ctrip hotel page. | [chinese-nlp-sample.json](examples/chinese-nlp-sample.json) | [Run it](https://apify.com/knagymate/trip-com-reviews-scraper) |
| Study one topic | Only reviews that mention breakfast. Works with any keyword. | [breakfast-mentions.json](examples/breakfast-mentions.json) | [Run it](https://apify.com/knagymate/trip-com-reviews-scraper) |
| Focus on one guest type | Recent reviews by families. | [family-travelers.json](examples/family-travelers.json) | [Run it](https://apify.com/knagymate/trip-com-reviews-scraper) |

## FAQ

**What are the limits?** Add as many hotel URLs as you need. `maxReviews` applies to each hotel and is 100 by default. Trip.com hides part of the reviews, for example duplicates; set `collapsedReviews` to `include` to get those too.

**Which languages are covered?** All of them by default. `reviewLanguages` narrows the run to one or more of 23 languages.

**Are partner reviews included?** Trip.com also shows reviews from other sources. `sourceName` and `isTripComment` tell you where a review was written.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Trip.com or Ctrip and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Part of the Hotel Review Suite

The same author maintains review Actors for other hotel sites. Each one keeps the field names of its own site, so map the fields you need before you merge the results.

- [Agoda Reviews Scraper](https://apify.com/knagymate/fast-agoda-reviews-scraper): guest reviews of Agoda hotels and apartments, with ratings, room type, length of stay and reviewer country.
- [Traveloka Reviews Scraper](https://apify.com/knagymate/traveloka-reviews-scraper): hotel and activity reviews from Traveloka, with original and translated text and business replies.
- [Despegar Reviews Scraper](https://apify.com/knagymate/despegar-reviews-scraper): hotel reviews from Despegar and Decolar in Latin America, with separate positive and negative comments.
- [Hostelworld Reviews Scraper](https://apify.com/knagymate/hostelworld-reviews-scraper): hostel reviews from Hostelworld, with reviewer country, age range, trip type and category ratings.
- [HRS Reviews Scraper](https://apify.com/knagymate/hrs-reviews-scraper): hotel reviews from HRS, with separate positive and negative comments and category ratings.
- [TripAdvisor Reviews Scraper](https://apify.com/knagymate/tripadvisor-reviews-scraper): hotel, restaurant and attraction reviews from TripAdvisor, with exact timestamps and owner replies.
- [Zoover Reviews Scraper](https://apify.com/knagymate/zoover-reviews-scraper): hotel reviews and scores from Zoover.nl, with travel dates and hotel replies.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
