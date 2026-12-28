# SmartCart Clustering System

## Project Overview

SmartCart Clustering System is an unsupervised machine learning project that groups retail customers into segments based on income, spending, purchase behaviour and household details. Customer segmentation helps a business understand different types of customers and plan offers and campaigns for each group instead of treating every customer the same.

The final model is a K-Means clustering pipeline (StandardScaler + PCA + K-Means) with 4 customer segments. A Streamlit app is included to assign a new customer to a segment.

## Objectives

- Clean and prepare customer data for clustering.
- Create useful features such as Age, Customer Tenure, Total Spending and Total Children.
- Reduce the feature space with PCA for visualisation and clustering.
- Select the number of clusters using the Elbow Method and Silhouette Score.
- Compare K-Means with Agglomerative Clustering.
- Profile each segment in simple business terms.
- Build a small Streamlit app that assigns a new customer to a segment.

## Dataset

- 2,240 customers and 22 columns, including income, education, marital status, children at home, recency of last purchase, spending on six product categories, purchase counts by channel, complaints and campaign response.
- Missing Income values were filled with the median income.
- After removing outliers (Age below 90 and Income below 600,000), 2,236 customers remained for modelling.

## Method

1. **Feature engineering:** Age (2026 - Year_Birth), Customer_Tenure_Days (from the latest joining date in the data, 29 June 2014), Total_Spending (sum of the six spending columns), Total_Children (Kidhome + Teenhome), Education grouped into Undergraduate / Graduate / Postgraduate, and Living_With grouped into Partner / Alone.
2. **Encoding and scaling:** Education and Living_With were one-hot encoded, giving 18 features, and all features were scaled with StandardScaler.
3. **PCA:** The 18 features were reduced to 3 principal components, retaining 44.95% of the total variance (23.16% + 11.39% + 10.41%).
4. **Choosing k:** The Elbow Method curve bends around k = 4. Silhouette scores were checked for k = 2 to 10; the score improves from k = 2 (0.3716) and k = 3 (0.3676) to k = 4 (0.3984). Larger k values give only a small further gain (up to 0.4085 at k = 9) with segments that are harder to explain, so k = 4 was selected.
5. **Final model:** K-Means with k = 4 (random_state = 42) was chosen over Agglomerative Clustering because K-Means can assign new customers to a segment, which the app needs. Agglomerative Clustering cannot predict for new customers.

## Results

| Method (k = 4) | Silhouette Score |
| --- | --- |
| K-Means (final model) | 0.3984 |
| Agglomerative Clustering (Ward) | 0.3793 |

### Customer Segments

| Segment | Name | Customers | Avg Income | Avg Total Spending | Avg Age | Avg Children | Campaign Response |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | Budget Partner Shoppers | 821 (36.7%) | 37,396 | 166 | 55.4 | 1.27 | 7% |
| 1 | Premium Partner Shoppers | 621 (27.8%) | 71,023 | 1,168 | 59.4 | 0.58 | 16% |
| 2 | Premium Solo Shoppers | 351 (15.7%) | 70,825 | 1,193 | 58.9 | 0.46 | 32% |
| 3 | Budget Solo Shoppers | 443 (19.8%) | 37,245 | 169 | 55.7 | 1.27 | 14% |

Key findings:

- Customers split mainly into premium segments (income around 71,000, spending around 1,170-1,190) and budget segments (income around 37,000, spending around 166-169).
- Premium Solo Shoppers respond to campaigns the most (32%), so they are the strongest group for targeted offers.
- Budget Partner Shoppers are the largest segment (821 customers) but respond the least (7%), so price-focused offers fit them better than premium campaigns.
- Premium segments have fewer children at home (0.46-0.58 on average) than budget segments (1.27).

## Technologies Used

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib
- Streamlit

## Project Structure

- `Data/` - Customer dataset (`smartcart_customers.csv`)
- `Images/` - Elbow plot, silhouette plot, cluster counts and income vs spending chart
- `Models/` - Saved pipeline (`smartcart_pipeline.pkl`) with scaler, PCA, K-Means, feature order and cluster profiles
- `Notebooks/` - End-to-end analysis and model building notebook
- `App.py` - Streamlit app to find a customer's segment
- `Requirements.txt` - Required Python libraries

## How to Run

Install the required libraries:

```bash
pip install -r Requirements.txt
```

Run the Streamlit app:

```bash
streamlit run App.py
```

Or open the notebook in `Notebooks/` and run all cells to reproduce the analysis, images and saved model.

## Limitations

- PCA with 3 components retains only 44.95% of the variance, so the clusters are based on a simplified view of the customers.
- The segments are exploratory groupings, not proven customer types; they should be validated with real campaign results before business use.
- The data is old (customer joining dates end in June 2014), and Age was calculated with 2026 as the reference year, so ages are approximate.
- Living pattern (Alone / Partner) strongly influences the segments, which may not be the most useful split for every marketing decision.
- Features such as campaign Response and Complain may not be known for a brand-new customer.

## Future Improvements

- Try clustering on the full scaled feature set without PCA and compare segment quality.
- Add more recent customer data and refresh the segments regularly.
- Test segment-based campaigns and measure actual response per segment.
- Deploy the Streamlit app publicly with a project-named address.

## Disclaimer

This project is developed for educational and portfolio purposes. The segments should not be used as the sole basis for real marketing decisions without further validation.
