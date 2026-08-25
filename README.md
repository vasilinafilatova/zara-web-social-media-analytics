# Zara Web & Social Media Analytics

Web analytics, NLP, sentiment analysis, and machine learning applied to Zara customer feedback and digital performance.

## Project Overview

This project evaluates Zara’s digital presence using a combination of web analytics and social media sentiment analysis.

The analysis focuses primarily on the Malaysian market and combines website performance metrics with customer-generated content from TikTok, Google Reviews, and Twitter/X.

The objective was to identify digital performance issues, understand customer sentiment, uncover recurring customer pain points, and translate analytical findings into actionable business recommendations.

## Business Problem

Fashion retailers operate across multiple digital touchpoints, including websites, social media platforms, and online reviews.

The key business questions addressed in this project were:

- How effectively does Zara’s website perform across desktop and mobile?
- What are the main patterns in customer sentiment?
- Which customer experience issues contribute most strongly to negative feedback?
- Can machine learning improve sentiment classification?
- How can these findings support better business and customer experience decisions?

## Dataset

The project combined Zara-related customer content from multiple sources:

- TikTok
- Google Maps / Reviews
- Twitter / X

### Data Processing Summary

- 3,305 raw entries collected across platforms
- 557 duplicate records removed
- 2 records with missing text removed
- 2,746 cleaned and unique entries retained for analysis

The consolidated dataset contains:

- `text` — customer-generated text
- `Source` — platform source

## Tools & Technologies

- Python
- Pandas
- NumPy
- NLTK
- VADER Sentiment Analysis
- TF-IDF Vectorization
- Scikit-learn
- Logistic Regression
- Naive Bayes
- Linear SVM
- Matplotlib
- Web Analytics
- Google PageSpeed Insights
- SimilarWeb

## Analysis Workflow

### 1. Web Performance Analysis

Zara Malaysia’s website was evaluated using web performance and engagement metrics.

Key areas included:

- Page load performance
- Largest Contentful Paint (LCP)
- Total Blocking Time (TBT)
- Cumulative Layout Shift (CLS)
- Bounce rate
- Session duration
- Pages per visit
- Traffic sources
- SEO visibility
- Mobile optimization

### Key Web Finding

Desktop performance was considerably stronger than mobile performance.

- Desktop Performance Score: **50 / 100**
- Mobile Performance Score: **33 / 100**
- Desktop LCP: **2.4 seconds**
- Mobile LCP: **11.4 seconds**

The results indicate that mobile loading performance represents an important customer experience risk, particularly for users arriving through search or social media.

## 2. Data Cleaning & Preprocessing

The raw social media data was processed through a structured NLP pipeline.

Key preprocessing steps included:

1. Dataset consolidation
2. Duplicate removal
3. Missing-value handling
4. Lowercasing
5. URL and user mention removal
6. Tokenization
7. Stopword removal
8. Lemmatization
9. TF-IDF vectorization

The preprocessing pipeline reduced noise and converted unstructured customer feedback into machine-readable features suitable for sentiment modelling.

## 3. Unsupervised Sentiment Analysis

VADER was used as the initial rule-based sentiment model.

The lexicon was adapted with domain-relevant vocabulary associated with:

- customer service
- refunds
- returns
- delivery
- pricing
- product satisfaction
- promotional content

### Sentiment Distribution

| Sentiment | Share |
|---|---:|
| Neutral | 54.7% |
| Positive | 34.4% |
| Negative | 10.9% |

Neutral sentiment represented the largest share of customer discussion, while negative sentiment revealed recurring customer service and post-purchase issues.

## 4. Supervised Sentiment Classification

Three machine learning algorithms were evaluated:

| Model | Accuracy |
|---|---:|
| Naive Bayes | 80.36% |
| Logistic Regression | 84.73% |
| **Linear SVM** | **87.09%** |

### Best Model

**Linear SVM achieved the strongest performance with 87.09% accuracy.**

The confusion matrix was also evaluated to verify that the model could identify negative customer feedback rather than simply defaulting to the majority neutral class.

## Key Customer Insights

The analysis identified several recurring themes.

### Positive sentiment was commonly associated with:

- helpful staff
- good service
- attractive products
- store experience
- product design
- shopping convenience

### Negative sentiment was commonly associated with:

- rude or unhelpful staff
- poor service
- returns
- refunds
- sizing issues
- pricing disputes
- transaction problems

Google Reviews contained a relatively higher proportion of negative sentiment compared with TikTok, suggesting that location-based reviews capture more post-purchase and service-related complaints.

## Business Recommendations

### 1. Social Listening Response Playbook

**Finding:** Negative reviews frequently referenced staff behaviour and slow service.

**Recommendation:** Establish a structured response process for negative Google Reviews.

**Suggested KPI:** Reduce unanswered negative reviews by **50%**.

---

### 2. Improve Digital Sizing Support

**Finding:** Sizing and returns were recurring negative themes.

**Recommendation:** Introduce improved digital sizing guidance, such as an AI-powered Fit Finder or customer-generated fit information.

**Suggested KPI:** Reduce sizing and return-related complaints by **10%**.

---

### 3. Improve In-Store Service Experience

**Finding:** A significant share of negative sentiment was associated with physical store service interactions.

**Recommendation:** Introduce targeted customer journey and service training for staff in high-traffic locations.

**Suggested KPI:** Increase positive sentiment in location-based reviews by **15% annually**.

## Business Value

This project demonstrates how unstructured customer feedback can be transformed into actionable business intelligence.

The analysis can help a retail business:

- monitor customer sentiment at scale
- detect recurring customer pain points
- prioritize service issues
- improve digital customer experience
- support customer experience strategy
- automate sentiment classification
- connect analytics results with measurable business KPIs

## Limitations

Several limitations should be considered:

- TikTok represents the largest share of the dataset, creating platform imbalance.
- Not all social media posts can be confidently attributed to Malaysia.
- VADER may struggle with sarcasm, irony, and context-dependent expressions.
- Supervised labels were generated using a hybrid rule-based approach rather than fully human-annotated labels.
- Website traffic metrics from third-party tools should be interpreted as estimates.

## Repository Structure

```text
zara-web-social-media-analytics/
│
├── README.md
│
├── notebooks/
│   └── zara_social_media_analysis.ipynb
│
├── data/
│   └── zara_consolidated_dataset.csv
│
├── report/
│   └── Zara_Web_Social_Media_Analytics_Report.pdf
│
└── images/
    ├── sentiment_distribution.png
    ├── sentiment_by_platform.png
    └── confusion_matrix.png
