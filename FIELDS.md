# Output fields of the Trip.com & Ctrip Reviews Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `id` | number | Review ID | **personal** |
| `hotelId` | number or string | Hotel ID | `687592` |
| `hotelUrl` | string | Hotel URL from the input that this record was scraped from | `https://hotels.ctrip.com/hotels/687592.html` |
| `usefulCount` | number | Useful Count | `0` |
| `language` | string | Language | `en` |
| `content` | string | Original Content | `Seamless check in and front desk staff is very friendly.…` |
| `translatedContent` | string | Translated Content |  |
| `translatedLanguage` | string | Language of the translated content |  |
| `translationSource` | string | Translation provider (e.g. Translation provided by Google) |  |
| `checkInDate` | string | Check-in Date | `2026-12-01 00:00:00` |
| `createDate` | string | Review Date | `2026-12-14 01:35:27` |
| `rating` | number | Rating | `10` |
| `ratingLocation` | number | Location rating given by the reviewer | `10` |
| `ratingAmenities` | number | Amenities rating given by the reviewer | `10` |
| `ratingService` | number | Service rating given by the reviewer | `10` |
| `ratingCleanliness` | number | Cleanliness rating given by the reviewer | `10` |
| `commentLevel` | string | Comment Level | `Outstanding` |
| `recommend` | boolean | Recommended | `true` |
| `travelType` | number | Travel Type (ID) | `60` |
| `travelTypeText` | string | Travel Type | `Booked for others` |
| `translateFromRealReview` | string | Translated From |  |
| `aggregateReviewScore` | number | Aggregate Review Score | `9.7` |
| `aggregateReviewDescription` | string | Aggregate Review Description | `Amazing` |
| `aggregateReviewCount` | number | Aggregate Review Count | `1648` |
| `aggregateReviewSubScore` | array | Aggregate Review Sub Scores | `{"name": "Cleanliness", "score": 9.8}` |
| `imageList` | array | Review Images | **personal** |
| `videoList` | array | Review Videos | **personal** |
| `feedbackContent` | string | Hotel Feedback | **personal** |
| `feedbackTranslateContent` | string | Translated Hotel Feedback | **personal** |
| `feedbackLanguage` | string | Feedback Language | `en` |
| `feedbackCreateDate` | string | Feedback Date | `2026-10-01 00:00:00` |
| `userNickName` | string | User Nickname | **personal** |
| `userCommentCount` | number | User Comment Count | `73` |
| `userRegionName` | string | Reviewer's country / region | `Singapore` |
| `userRegionCode` | string | Reviewer's country / region code | `SG` |
| `userLevel` | string | Reviewer's Trip.com membership level | `Diamond+` |
| `userTitle` | string | Reviewer's Trip.com review title, e.g. Review Expert | `Review Expert` |
| `userCitiesVisited` | integer | Number of cities the reviewer has stayed in, according to Trip.com | `25` |
| `userHotelsReviewed` | integer | Number of hotels the reviewer has reviewed | `34` |
| `userPhotoCount` | integer | Number of photos the reviewer has uploaded | `100` |
| `userHelpfulVotes` | integer | Number of helpful votes the reviewer's reviews received | `0` |
| `userIsAnonymous` | boolean | Whether the review was posted anonymously | `false` |
| `roomName` | string | Booked room type | `Sands Premier King` |
| `roomId` | number | Booked room type ID | `430942153` |
| `sourceName` | string | Review source (e.g. Trip.com site, ctrip, Expedia Group verified review) | `English` |
| `isTripComment` | boolean | Whether the review was written on Trip.com | `true` |
| `isCollapsed` | boolean | Whether Trip.com collapses this review by default (only returned with Collapsed reviews: Include or Only) | `false` |
| `hotelAiSummary` | array | Trip.com's AI review summary of the hotel by topic: topic, summary, isPositive, reviewCount (with Include hotel insights) |  |
| `hotelRatingBenchmark` | array | Hotel sub-scores compared with similar hotels: name, score, similarHotelsAverage (with Include hotel insights) |  |
| `hotelTopics` | array | Most mentioned review topics of the hotel: id, name, isPositive, reviewCount (with Include hotel insights) |  |
