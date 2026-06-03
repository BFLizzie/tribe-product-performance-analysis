# Tribe Product Performance Analysis
## Description
This project analyses Tribe product data to understand pricing behaviour, discount patterns, and customer engagement across product categories. The analysis explores how product ratings, rating counts, discounts, and pricing strategies influence customer interaction and feedback through reviews and ratings.

## Objective
The objective of this analysis is to evaluate product performance based on customer ratings, engagement levels, and discount strategies to support pricing decisions and product management strategies.

## Business Questions
The analysis was guided by the following questions:
1. How do product ratings vary across categories and subcategories?
2. Which categories and subcategories receive the highest customer engagement based on rating count?
3. Which individual products receive the highest ratings and rating counts?
4. How are discounts distributed across categories, subcategories, and products?
5. Which products have the highest discounted prices?
6. How do discounted prices vary across categories and subcategories when filtered by actual price?
7. How do unknown or missing subcategories affect insight quality?

## Dataset Overview
**Total Rows:** 1,466  
**Total Columns:** 16

## Key Columns
Product ID, Product Name, Category, Discounted Price, Actual Price, Discount Percentage, Rating, Rating Count, About Product, User ID, Username, Review ID, Review Title, Review Content, Img Link, Product Link.  

## Tools Used
Microsoft Excel
- Excel Functions  
- Pivot Tables  
- Charts  
- Dashboard Design  

## Data Cleaning and Preparation
The dataset was cleaned to ensure consistency and reliability before analysis.
- Duplicate records were identified and removed
- The Category column was split into Category and Subcategory, and the names were standardised
- Numeric fields including Actual Price, Discounted Price, Rating, Rating Count, and Discount Percentage were validated
- Missing and unknown values were identified and handled appropriately
- Rating Count and pricing fields were verified for correct numeric formatting
- Long product names and usernames were shortened where necessary to improve readability and analysis
- Columns not required for the analysis including About Product, User ID, Review ID, Review Title, Review Content, Img Link, and Product Link were removed

## Dashboard
The Excel dashboard presents:
- Category level ratings and rating counts
- Subcategory performance by ratings and engagement
- Discount percentage distribution across categories
- Top products by discounted price
- Product level rating and rating count comparisons
<img width="1099" height="796" alt="image" src="https://github.com/user-attachments/assets/1486d7c5-f033-49eb-b2ff-ac2c5d5314ea" />

## Key Insights
- Electronics dominate both ratings **2,147** and rating counts **15778848**, indicating the highest level of customer engagement.
- Car and Motorbike products show higher average ratings but significantly lower engagement levels.
- The Unknown subcategory records a rating count of **18367879 **, indicating that a significant number of products are not properly classified, which limits deeper subcategory level analysis.
- Discount activity is heavily concentrated within the Electronics category **267.36**.
- Customer attention appears to focus on a relatively small number of products.

## Recommendation
- Improve product classification processes to reduce the number of records assigned to the Unknown subcategory. 
- Conduct deeper analysis of highly rated products to identify characteristics associated with stronger customer engagement. 
- Review discount distribution across categories to determine whether discount activity aligns with customer engagement levels. 
- Examine categories with lower rating counts to identify opportunities for increased customer interaction. 
- Monitor rating and review activity regularly to identify changes in customer sentiment. 

## Conclusion
Customer engagement and perceived product quality vary across product categories. Electronics dominate in both customer engagement and discount activity, while other categories attract lower levels of interaction. A significant number of products are also grouped under unknown subcategories, which limits deeper product level insights. Additionally, customer engagement appears to be concentrated on a relatively small number of products, suggesting uneven attention across the product catalogue. Improving product classification would support more detailed analysis and better product strategy decisions.

