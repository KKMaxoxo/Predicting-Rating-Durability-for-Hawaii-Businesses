# Predicting Rating Durability for Hawaii Businesses

by Max

## Introduction

When you're deciding where to eat, shop or stay, a business's star rating on Google Maps is often the first thing you check, and the one you trust most. For a new business, that rating rests on only a handful of reviews. A place with a 4.8-star average after its first ten reviews looks like a sure thing, but early ratings can mislead: they may come from friends and family, opening-week excitement, or a quality level the business can't keep up.

This project asks one question:

> **If a business is highly rated in its first 10 reviews, can we predict whether that high rating will last?**

In this dataset, roughly **one in three** businesses that average 4.5 stars or higher in their first 10 reviews fall below 4.5 in their later reviews. Being able to spot these cases early matters to several groups. **Customers** could tell which high ratings to trust. **Review platforms** could flag ratings that may be inflated. **Business owners** could learn what separates lasting success from a strong start.

### The Data

To answer this question, I use Google Maps reviews of businesses in Hawaii, collected by researchers at UC San Diego ([Li et al., 2022](https://aclanthology.org/2022.acl-long.426.pdf); [Yan et al., 2022](https://arxiv.org/pdf/2207.00422)). The data comes in two tables:

- **Reviews** (`review-Hawaii_10.json.gz`): **1,504,347 rows**, one per review. This is the "10-core" version of the data: every user and business in it has at least 10 reviews.
- **Business metadata** (`meta-Hawaii.json.gz`): **21,507 rows**, one per business listing.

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
| `price` | Price level, from `$` to `$$$$`; often missing |
| `latitude`, `longitude` | Location of the business |
| `hours` | Weekly opening hours |

## Data Cleaning and Exploratory Data Analysis

*Coming soon.*

## Assessment of Missingness

*Coming soon.*

## Hypothesis Testing

*Coming soon.*

## Framing a Prediction Problem

*Coming soon.*

## Baseline Model

*Coming soon.*

## Final Model

*Coming soon.*

## Fairness Analysis

*Coming soon.*