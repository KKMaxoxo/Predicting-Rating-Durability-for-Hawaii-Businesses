by Max Zhang

## Introduction

When you're deciding where to eat, shop or stay, a business's star rating on Google Maps is often the first thing you check, and the one you trust most. For a new business, that rating rests on only a handful of reviews. A place with a 4.8-star average after its first ten reviews looks like a sure thing, but early ratings can mislead: they may come from friends and family, opening-week excitement, or a quality level the business can't keep up.

This project asks one question:

> **If a business is highly rated in its first 10 reviews, can we predict whether that high rating will last?**

In this dataset, about **40%** of businesses that average 4.5 stars or higher in their first 10 reviews fall below 4.5 in their later reviews. Being able to spot these cases early matters to several groups. **Customers** could tell which high ratings to trust. **Review platforms** could flag ratings that may be inflated. **Business owners** could learn what separates lasting success from a strong start.

### The Data

To answer this question, I use Google Maps reviews of businesses in Hawaii, collected by researchers at UC San Diego ([Li et al., 2022](https://aclanthology.org/2022.acl-long.426.pdf); [Yan et al., 2022](https://arxiv.org/pdf/2207.00422)). The data comes in two tables:

- **Reviews** (`review-Hawaii_10.json.gz`): **1,504,347 rows**, one per review. This is the "10-core" version of the data: every user and business in it has at least 10 reviews.
- **Business metadata** (`meta-Hawaii.json.gz`): **21,507 rows**, one per business listing.

After cleaning, my analysis uses **2,834 businesses**, one row each (see Data Cleaning below).

### Relevant Columns

**Reviews**

| Column | Description |
| --- | --- |
| `gmap_id` | Unique ID of the business being reviewed; links the two tables |
| `time` | When the review was posted (Unix time in milliseconds); used to put each business's reviews in order and separate the first 10 from later ones |
| `rating` | The reviewer's star rating, from 1 to 5 |
| `text` | The written review; missing when the reviewer left only a star rating |
| `pics` | Photos attached to the review, if any |
| `resp` | The business owner's reply to the review, including its time and text, if any |
| `user_id` | Unique ID of the reviewer; used to measure how experienced early reviewers are |

**Business metadata**

| Column | Description |
| --- | --- |
| `gmap_id` | Unique ID of the business |
| `name` | Name of the business |
| `category` | List of Google Maps categories for the business (e.g., `['Italian restaurant', 'Restaurant']`) |
| `latitude`, `longitude` | Location of the business |

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

I turned 1.5 million individual reviews into a table with one row per business, where each row summarizes the business's **first 10 reviews** and records what happened **afterward**.

1. **Read IDs as text.** Reviewer IDs are 21 digits long. Read as numbers, pandas rounds them and different reviewers get merged together, so I read `user_id` as a string.
2. **Converted timestamps.** `time` is stored as milliseconds since 1970; I converted it to dates so each business's reviews could be put in the order they were posted.
3. **Unpacked nested columns.** `pics` (a list of photos) became the number of photos, and `resp` (the owner's reply, or nothing) became a True/False flag for whether the owner responded.
4. **Kept missing review text as missing.** About 44% of reviews are star ratings with no text. I left these as `NaN` rather than filling them with empty strings, because whether someone writes a review is itself informative (see Assessment of Missingness), and added each review's text length in characters.
5. **Removed duplicate businesses.** The metadata file lists some businesses more than once; I kept one row per business and used the first of its Google categories as its main category.
6. **Split each business's reviews into early and later.** I sorted each business's reviews by time and kept businesses with at least 20 reviews, so each has its first 10 ("early") reviews plus at least 10 later ones to judge by.
7. **Measured reviewer experience without looking ahead.** For each review, I counted how many reviews that person had written *before* it, so no information from the future leaks in.
8. **Summarized each business into one row.** From the first 10 reviews: average rating, spread of ratings, share of 5-star reviews, share with text, average text length, share with photos, owner response rate, typical reviewer experience, days between the 1st and 10th review, and all early review text combined. From the later reviews: their average rating.
9. **Kept businesses with a strong start** (average ≥ 4.5 in the first 10 reviews) and defined the outcome `rating_fell`: whether the later average dropped below 4.5.
10. **Removed places that aren't businesses.** Parks, beaches, hiking trails, churches, landmarks and similar places can't "lose quality" the way a business can, so I removed them based on their category. These made up about 19% of the strong starters, and they almost never fell.

The result has **2,834 businesses**, of which **1,140 (40%)** fell below 4.5. The first rows of the cleaned table (selected columns):

| business_name                                   | primary_category            | island      |   early_mean |   early_std |   early_mean_len |   days_to_10 |   later_mean | rating_fell   |
|:------------------------------------------------|:----------------------------|:------------|-------------:|------------:|-----------------:|-------------:|-------------:|:--------------|
| Kahului Laundromat                              | Laundromat                  | Maui County |          4.5 |        1.27 |             99.3 |       402.1  |         4.61 | False         |
| Puamana Vacations Lahaina Maui Vacation Rentals | Vacation home rental agency | Maui County |          4.7 |        0.67 |             15.1 |       571.93 |         4.67 | False         |
| Orthopedic Associates of Hawaii                 | Medical clinic              | Oahu        |          4.7 |        0.95 |            125.1 |       348.29 |         4.88 | False         |
| NAALEHU ACE HARDWARE                            | Hardware store              | Big Island  |          4.5 |        0.71 |             65.5 |       269.95 |         4.52 | False         |
| Kaʻū Auto Repair                                | Auto repair shop            | Big Island  |          4.6 |        0.7  |             65.4 |       627.39 |         4.88 | False         |

### Univariate Analysis

<iframe
  src="assets/rating-distribution.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

59% of all reviews are 5 stars and only about 5% are 1 or 2 stars. Ratings are heavily skewed upward, so a 4.5 average isn't unusual, and small drops matter.

<iframe
  src="assets/later-rating-distribution.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

All 2,834 businesses averaged at least 4.5 stars in their first 10 reviews. Afterward, **1,140 (40%)** fell below 4.5, with later averages ranging from 3.0 to 5.0.

### Bivariate Analysis

<iframe
  src="assets/fall-rate-by-start.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The closer a business started to 4.5, the more likely it was to fall: businesses that started at exactly 4.5 fell **56%** of the time, compared with **12%** for those that started at a perfect 5.0.

<iframe
  src="assets/fall-rate-by-category.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

Among the 10 most common categories, bakeries held their ratings best (only **20%** fell), while restaurants, coffee shops and Japanese restaurants fell **44–50%** of the time, and grocery stores **65%**.

<iframe
  src="assets/early-spread-box.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

Even among businesses with the same high average, consistency matters. Businesses whose rating later fell had more mixed early ratings: the median spread (standard deviation) of their first 10 ratings was **0.67**, compared with **0.52** for businesses that held. A mix of 5s and 3s is a warning sign that a 4.6 average might not last.

<iframe
  src="assets/durability-map.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Every business in the analysis, colored by whether its early 4.5+ rating held (teal) or fell (coral). Hover over any point to see the business, its category and its early vs. later rating. Falls are especially common on Oahu, where 46% of businesses lost their 4.5+ rating compared with about 32% on the other islands (see the table below).

### Interesting Aggregates

| island      |   businesses |   avg_first_10 |   avg_after |   pct_fell |
|:------------|-------------:|---------------:|------------:|-----------:|
| Oahu        |         1568 |           4.67 |        4.5  |       46.4 |
| Big Island  |          526 |           4.7  |        4.56 |       33.8 |
| Maui County |          503 |           4.71 |        4.57 |       31.8 |
| Kauai       |          237 |           4.69 |        4.56 |       31.6 |

Oahu businesses start with about the same early ratings as businesses on other islands, but fall below 4.5 much more often (**46%** vs. 32–34%). Oahu has the most restaurants and urban businesses, the categories most likely to slip, so category may explain part of this gap.

## Assessment of Missingness

### NMAR Analysis

I believe the review `text` column is likely **NMAR**. On Google Maps, a reviewer can leave stars without writing anything, and whether they write may depend on what they would have said: someone with a specific story (a great dish, a rude server) is more likely to write it down, while someone with nothing notable to say just taps the stars. So whether text is missing depends on the unwritten text itself, which we can never observe.

To make this missingness explainable by observed data (MAR), I would want **how long the reviewer spent on the review screen** and **whether Google prompted them to leave a quick rating** (e.g., a notification after a visit). With those, star-only reviews could be explained by how the review was started rather than by its unwritten content.

### Missingness Dependency

I tested whether the missingness of `text` depends on other columns, using the first 10 reviews of each business in my data (28,340 reviews, **29%** without text). For each test, I shuffled the "text missing" labels 1,000 times and compared the observed difference in means to the shuffled ones, at α = 0.05.

| Test | Text present | Text missing | Observed difference | p-value | Conclusion |
|---|---|---|---|---|---|
| `rating` | 4.72 avg | 4.60 avg | 0.118 | < 0.001 | Depends |
| `reviewer_prior` (reviews the person wrote before) | 19.3 | 19.7 | 0.438 | 0.338 | Does not depend |

<iframe
  src="assets/missingness-text-by-rating.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The missingness of `text` **depends on** `rating`: none of the 1,000 shuffles produced a difference as large as the observed one. Star-only reviews are most common for middling ratings (42% of 3-star and 36% of 4-star reviews vs. 26% of 5-star and 18% of 1-star), which suggests people are more likely to write when they feel strongly about a business, whether positively or negatively.

The missingness of `text` **does not depend on** `reviewer_prior`: reviewers had written about 19 earlier reviews on average whether or not they left text, a difference that could easily arise by chance.

Because missing text is linked to lukewarm ratings, a business whose early reviews are often star-only may be showing an early warning sign. So I keep the share of early reviews with text as a model feature, and businesses with little early text stay in the data rather than being dropped.

## Hypothesis Testing

Do businesses whose high rating later fell have shorter early reviews? Detailed early reviews may reflect a genuinely memorable experience, while short ones ("Great!!") may reflect hype that doesn't last.

- **Null hypothesis:** Among businesses rated ≥ 4.5 in their first 10 reviews, the average early review length is the same for businesses whose rating later fell and businesses whose rating held. Any observed difference is due to random chance.
- **Alternative hypothesis:** Businesses whose rating later fell had **shorter** early reviews on average than businesses whose rating held.
- **Test statistic:** Mean early review length (characters) of businesses that fell **minus** that of businesses that held.
- **Significance level:** α = 0.05

| Group | Businesses | Mean early review length |
|---|---|---|
| Rating held (≥ 4.5) | 1,694 | 119.2 characters |
| Rating fell (< 4.5) | 1,140 | 105.8 characters |

<iframe
  src="assets/hypothesis-review-length.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The observed difference is **−13.35 characters**, with a **p-value below 0.01**. We **reject the null hypothesis**: the data are consistent with businesses whose rating later fell having shorter early reviews. Almost none of the 1,000 random shuffles produced a difference this large, so a gap this big is unlikely to be due to chance alone. This does not show that short reviews *cause* a rating to fall; it suggests that how much early reviewers write carries a signal about whether a rating will last.

I used a **permutation test** because I'm comparing a numeric feature between two groups of businesses, and it doesn't assume review lengths follow any particular distribution (they're right-skewed: most are short, a few are very long). The **difference in means** is easy to interpret, and I kept it **signed** because my alternative is one-directional.

## Framing a Prediction Problem

**Can we predict, from a business's first 10 Google reviews, whether its high rating will last?**

- **Type:** Binary classification
- **Response variable:** `rating_fell`: `True` if the average rating of all reviews *after* the first 10 is below 4.5, `False` otherwise. An early 4.5+ rating is what customers see when a business is new, and about 40% of these businesses fall below 4.5 later, so predicting which ones will fall tells customers which early ratings to trust.
- **Metric:** **F1-score**, with "rating fell" as the positive class. The classes are imbalanced (60% held, 40% fell), so a model that always predicts "held" would get 60% accuracy without learning anything. What matters is catching businesses whose rating will fall (recall) without wrongly flagging good ones (precision), and F1 balances the two.

**Information available at the time of prediction:** the prediction is made right after a business's 10th review. So every feature comes from those first 10 reviews (ratings, text, photos, owner responses, reviewer experience, timing) or from basic business information (category and island). Anything computed from later reviews is excluded, since it wouldn't be known yet and the outcome is built from it.

## Baseline Model

My baseline model is a **logistic regression** classifier, built in a single sklearn `Pipeline`, that uses two features:

| Feature | Type | Encoding |
|---|---|---|
| `early_mean`: average rating of the first 10 reviews | Quantitative | Used as-is |
| `primary_category`: the business's main Google Maps category | Nominal | One-hot encoded |

So the model has **1 quantitative**, **0 ordinal** and **1 nominal** feature. For the one-hot encoding, categories with fewer than 10 businesses in the training set are grouped into a single "infrequent" column so the model doesn't learn from tiny groups, and categories that appear only in the test set are ignored. I used balanced class weights so the model gives equal attention to businesses whose rating fell, which make up only 40% of the data.

I trained the model on 75% of the businesses and evaluated it on the remaining 25%, which it never saw during training.

| Model | Test F1 | Precision | Recall | Accuracy |
|---|---|---|---|---|
| Always predict "fell" | 0.573 | 0.402 | 1.000 | 0.402 |
| **Baseline model** | **0.605** | 0.529 | 0.705 | 0.629 |

**Is this model good?** Not yet. Its F1-score of 0.605 is only slightly better than the 0.573 a trivial model gets by predicting that *every* business will fall. It catches 70% of the businesses whose rating fell, but about half of its "will fall" predictions are wrong. Its training F1 (0.603) is nearly identical to its test F1, so it isn't overfitting; it just doesn't have enough information. A business's early average and category alone say little about whether its rating will last.

## Final Model

My final model is a **support vector classifier (SVC)** with an RBF kernel, built in a single sklearn `Pipeline`. Unlike logistic regression, it can learn curved decision boundaries, which lets it use nonlinear patterns in how ratings evolve.

**Features added and why.** On top of the baseline's starting rating and category, I added the other information available after a business's 10th review (spread of early ratings, share of 5-star reviews, share with text, average review length, share with photos, owner response rate, reviewer experience, how fast the first 10 reviews arrived, and island) and transformed several based on what they mean:

- **Squared starting rating and rating spread (x²).** A business starting at 4.5 fell 56% of the time, but one starting at 5.0 fell only 12%, and the drop gets steeper near the top. Squaring lets the model capture that a near-perfect start is disproportionately safer, and that very mixed early ratings are disproportionately risky.
- **Inverse of days to 10 reviews (1/x).** This turns elapsed time into review *speed*. Ten reviews arriving in a few days often means a launch push or friends and family, which may not reflect what ordinary customers later experience.
- **Log of review length and reviewer experience.** Both are heavily right-skewed. My hypothesis test showed that businesses whose rating fell had shorter early reviews, and the log lets the model compare short vs. moderate reviews instead of being dominated by a few very long ones.
- **Standardization of all numeric features.** SVC compares businesses by distance, so without scaling, a feature measured in days would overwhelm one measured as a proportion.
- **One-hot encoding of island**, alongside the category encoding from the baseline.

**Model selection.** I used `GridSearchCV` with 5-fold cross-validation on the training set, scoring by F1, to tune `C` (0.1, 0.3, 1, 3), which controls how tightly the model fits the training data, and `gamma` ('scale', 0.01), which controls how smooth the decision boundary is. The best combination was **C = 0.1** and **gamma = 0.01**, the smoothest, most regularized options, which suggests the signal in early reviews is broad rather than tied to fine details of individual businesses. The final model was then trained on the full training set and evaluated on the same test set as the baseline.

| Model | Cross-validated F1 | Test F1 | Precision | Recall | Accuracy |
|---|---|---|---|---|---|
| Baseline | 0.591 | 0.605 | 0.529 | 0.705 | 0.629 |
| **Final (SVC)** | **0.604** | **0.608** | 0.519 | 0.733 | 0.619 |

<iframe
  src="assets/final-confusion-matrix.html"
  width="600"
  height="500"
  frameborder="0"
></iframe>

**Improvement over the baseline.** The final model improves F1 in cross-validation (0.604 vs. 0.591) and on the held-out test set (0.608 vs. 0.605). It catches more of the businesses whose rating fell (recall 0.73 vs. 0.71), at the cost of slightly more false alarms, which lowers precision and accuracy a little. That is the trade-off F1 is designed to balance, and for this question catching a rating that won't last is the main goal. The gains are modest: a business's early reviews carry a real but limited signal, because whether its rating lasts also depends on what happens after those first 10 reviews (staff turnover, growing crowds, new competition) that no early data can capture. The training F1 (0.604) matches the test F1, so the model is not overfitting.

## Fairness Analysis

I asked whether my final model performs worse for businesses **outside Oahu** than for businesses **on Oahu**. Oahu is the most urban and tourist-heavy island and makes up about 55% of the data, so a model trained mostly on Oahu businesses might not generalize as well to the rest of the state.

- **Group X:** businesses on the other islands (Maui County, Big Island, Kauai)
- **Group Y:** businesses on Oahu
- **Evaluation metric:** F1-score, the same metric used to build the model
- **Null hypothesis:** The model is fair. Its F1-score for Oahu and other-island businesses is roughly the same, and any difference is due to random chance.
- **Alternative hypothesis:** The model is unfair. Its F1-score is lower for businesses on the other islands than for businesses on Oahu.
- **Test statistic:** F1 (Oahu) − F1 (other islands)
- **Significance level:** α = 0.05

| Group | Test businesses | F1 | Share that fell |
|---|---|---|---|
| Oahu | 394 | 0.633 | 46% |
| Other islands | 315 | 0.565 | 33% |

<iframe
  src="assets/fairness-island.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

I shuffled the island labels 1,000 times, keeping the model's predictions and the true outcomes fixed, and recomputed the F1 gap each time. The observed gap of 0.068 was matched or exceeded in 7.3% of shuffles, giving a **p-value of 0.073**.

**Conclusion:** Since 0.073 is above α = 0.05, we **fail to reject the null hypothesis**. There is not enough evidence to conclude that the model performs worse for businesses outside Oahu; a gap this size could plausibly arise by chance. The result is close to the threshold, though, and part of the gap likely comes from the groups themselves: ratings fell more often on Oahu (46% vs. 33%), and F1 tends to be higher when the outcome being predicted is more common. A larger test set would help tell whether the model is genuinely less useful outside Oahu.
