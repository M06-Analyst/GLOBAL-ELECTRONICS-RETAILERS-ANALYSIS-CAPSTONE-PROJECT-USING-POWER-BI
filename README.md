GLOBAL ELECTRONICS RETAILERS ORDERS AND SALSE ANALYSIS REPORT 
1.Project Overview
This project focuses on analyzing global electronics retail orders and salse using Excel and Power BI. The dataset contains information related to Customers, Orders, products, categories, stores,countries and continents  across global retailers.
2. Data Sources
	Dataset Source: Maven Data Portal
	Timeline: 2016 – 2021
	Data Size: 500+ rows and 25+ columns 
3. Objectives:
The key goals of this project are:

	Customers orders Trend Analysis
Analysis customers behaviours on orders overs years and identify the order trends and patterns over time .
	Profit margin percentage Share Analysis
Compare the contribution of HIGH margin ,MEDIUM margin and LOW margin percentage on revenue achieved .
	Gender and category wise orders and salse Comparison
Compare customers performance across Orders and identify top-performing categories based on products orders , profit and revenue achieved.
4. Tools & Technologies
Microsoft Excel
Used for:
	Data cleaning
	Missing value handling
	Data transformation 
	Initial preprocessing 
Power BI
Used for:
	Data modeling 
	DAX calculations 
	Dashboard development 
	KPI analysis 
	Interactive visualizations
5. Data Pre-Processing
Tasks Performed
	Data Import
•	Imported Excel/CSV Global electronics retailers datasets into Power BI 
•	Verified schema and column consistency 
	Data Cleaning
•	Handled missing values using Mean, Median, and Mode 
•	Removed duplicate records
•	Corrected inconsistent product ,category and sub category names 
•	Standardized column naming conventions 
	Data Type Conversion
•	Converted date fields into proper Date format
•	Converted unit cost and unit price  columns into currency data types
	Missing Value Handling
•	Identified null values 
•	Replaced missing categorical data where necessary 
•	Validated unit cost and price measures 
	Data Validation
•	Verified profit and cost values and volumes 
•	Ensured logical consistency across metrics
6. Data Modeling & DAX (Power BI)
	Data Modeling
Data modeling was implemented using a Star Schema Architecture to improve dashboard performance, simplify relationships, and enable efficient analytical reporting.
	The model consists of:
•	One central Fact Table
•	Multiple supporting Dimension Tables

	This structure helps perform:
•	Time-based analysis
•	Category wise comparison
•	Orders and salse trend analysis
•	KPI calculations 
•	Data Modeling Benefits
•	The star schema model provides:
•	Faster dashboard performance
•	Better filtering capabilities 
•	Simplified DAX calculations 
•	Improved scalability 
•	Efficient time intelligence anal



	Data Modeling Benefits
	The star schema model provides:
•	Faster dashboard performance
•	Better filtering capabilities 
•	Simplified DAX calculations 
•	Improved scalability 
•	Efficient time intelligence analysis
7. DAX Measures & Calculations
DAX measures were created to calculate KPIs, Orders trends, and products category performance metrics.
	KPIs Created
	The following KPI measures were developed:
•	Total Revenue achieved.
•	Total no of orders placed. 
•	Total Quantity of products.
•	Total profit achieved.
•	Top 10 products
<img width="1170" height="650" alt="image" src="https://github.com/user-attachments/assets/6f1457e2-a4c2-4fba-b6ff-d117999572d8" />
<img width="469" height="656" alt="image" src="https://github.com/user-attachments/assets/75e8da5d-d126-450e-b928-d879557c082b" />

 

8. Analysis and Visualizations (Power BI)
	Dashboard Design
An interactive Power BI dashboard was developed to analyze  Orders, Customers orders behavior, and products performance trends. The dashboard enables users to monitor KPIs, compare profit, and identify revenue growth patterns using dynamic visualizations and filters.
	The dashboard was designed using:
•	KPI Cards 
•	Line Charts 
•	Pie Charts 
•	Clustered Column Charts 
•	Matrix Tables 
•	Stacked Bar Charts 
•	Interactive Slicers 
The visuals provide both high-level summaries and detailed retailers performance insights.
	Dashboard Features:
•	Yearly Orders Trend Analysis (Line Chart)
Analysis year-wise trends on orders placed country wise.
•	Profit Margin Category Share Analysis (pie Chart)
Compare Revenue contribution between High, Medium Margin and Low Margins Products.
•	Age category wise orders Comparison (Bar Chart)
Compare Orders across customers age category.
•	Detailed orders and product Performance Report (Matrix Table)
Provide detailed year-wise product category orders performance.
	Screenshot of Dashboard 
 <img width="1234" height="838" alt="image" src="https://github.com/user-attachments/assets/f0a169e2-8805-4e93-8f84-19af5b7c0aef" />
9. Insights & Conclusions (SMART Analysis)

	Specific
•	The dashboard clearly tracks revenue ($23.71M) and profit ($526.49K) across categories, brands, continents, genders, and age groups.
•	It pinpoints margin categories (High, Medium, Low) and their contribution to revenue.
•	It highlights top products and stores driving performance, making the insights actionable for managers.

	Measurable

•	Revenue contribution by margin (High: 42.52%, Medium: 39.56%, Low: 17.91%).
•	Gender split in orders (Male: 13,365 vs Female: 12,970).
•	Age group orders (Elders: 4,747, Senior: 4,568, Adult: 4,554, Young: 1,197).
•	Trends are tracked over years (2016–2021), showing peaks and declines in order volumes.

	Achievable

•	Focus on high-performing stores to replicate success in weaker ones.
•	Increase sales in low-margin categories by targeted promotions.
•	Optimize product mix by analyzing brand-category performance (e.g., Computers and Home Appliances are strong contributors).

	Relevant
•	The metrics align with business objectives: profitability, customer segmentation, and regional performance.
•	Insights are relevant for retail strategy decisions such as pricing, marketing campaigns, and inventory planning.
•	For example, knowing that TV & Video dominates quantity sold helps prioritize supply chain and marketing efforts.

	Time-bound
•	The dashboard includes year filters (2016–2021), enabling time-based comparisons.
•	Managers can set quarterly or annual targets (e.g., increase medium-margin revenue share by 5% in 2027).
•	Trends over time (peak in 2019, decline by 2021) allow setting realistic recovery goals. 10. 
10. Final Conclusion
	Yearly Orders Trend Analysis (Line Chart)
 <img width="981" height="364" alt="image" src="https://github.com/user-attachments/assets/07aa233e-7984-4b4b-bea9-a0ac254a8cf6" />

	Descriptive Analysis (What happened?)
•	The United States consistently dominates order volumes, peaking around 2019 (~3,500 orders).
•	Other countries (UK, Germany, France, Italy, Canada, Australia, Netherlands) show modest growth until 2019, followed by declines.
•	Overall trend: global orders rose until 2019, then declined sharply by 2021.
	Diagnostic Analysis (Why did it happen?)
•	Peak in 2019 could be linked to strong product launches, favorable market conditions, or aggressive promotions.
•	Decline post-2019 may be due to:
o	Market saturation in the US.
o	Global economic slowdown or disruptions (e.g., supply chain, competition).
o	Shifts in consumer preferences (e.g., move to online-only platforms).
•	Smaller countries show limited growth, possibly due to lower market penetration or regional competition.
	Predictive Analysis (What is likely to happen?)
•	If the decline trend continues, order volumes may stabilize at lower levels unless corrective action is taken.
•	The US will likely remain the largest contributor, but growth will plateau.
•	Emerging markets (e.g., Europe, Australia) could show incremental growth if targeted strategies are applied.
•	Without intervention, global orders may not return to 2019 levels in the near term.
	Prescriptive Analysis (What should be done?)
•	Revive demand in the US: Introduce new product lines, loyalty programs, or bundled offers.
•	Expand in underperforming regions: Tailored marketing campaigns in Europe and Australia to capture untapped segments.
•	Diversify product strategy: Focus on categories with high margins (e.g., Computers, Home Appliances) to offset declining volumes.
•	Leverage customer demographics: Target elder and senior groups (who showed higher order counts in the dashboard) with specialized offers.
•	Monitor trends quarterly: Use predictive models to adjust inventory and marketing spend dynamically.
	Profit Margin Category Share Analysis (pie Chart)
 <img width="767" height="383" alt="image" src="https://github.com/user-attachments/assets/0925a509-ca14-4421-b139-f881b6ba265f" />

	Descriptive Analysis (What happened?)
•	Revenue is distributed across three margin categories:
o	High Margin: 42.94%
o	Medium Margin: 39.56%
o	Low Margin: 17.5%
•	High-margin products contribute the largest share, followed closely by medium-margin products.
•	Low-margin products form a smaller but still significant portion of revenue.

	Diagnostic Analysis (Why did it happen?)
•	High-margin dominance suggests strong pricing power or premium product positioning.
•	Medium margins remain competitive, likely due to balanced pricing strategies and steady demand.
•	Low margins may represent commodity products, discounts, or promotional sales that drive volume but not profitability.
•	The mix indicates a business strategy that balances profitability (high margin) with accessibility (medium and low margin).

	Predictive Analysis (What is likely to happen?)
•	If current trends continue:
o	High-margin share may grow further if premium products remain in demand.
o	Medium margins could stabilize, acting as the backbone of revenue.
o	Low margins may decline unless used strategically for customer acquisition.
•	External factors (competition, economic conditions, consumer preferences) could shift the balance, with medium margins most vulnerable to price wars.

	Prescriptive Analysis (What should be done?)
•	Strengthen high-margin products: Invest in marketing, innovation, and customer loyalty to sustain premium demand.
•	Optimize medium-margin offerings: Bundle products, upsell, or cross-sell to push customers toward higher-margin categories.
•	Reevaluate low-margin strategy: Use them as entry-level products or promotional tools, but limit over-reliance to avoid eroding profitability.
•	Set SMART goals: For example, aim to increase high-margin contribution from 42.94% to 47% within the next fiscal year by targeted campaigns.
•	Monitor quarterly shifts: Track margin contributions regularly to adjust pricing and product mix dynamically.
	Age category wise orders Comparison (Bar Chart)
<img width="740" height="324" alt="image" src="https://github.com/user-attachments/assets/cd55b183-f1da-4cca-a041-fa2fbc7cc275" />
 
	Descriptive Analysis (What happened?)
•	Elders placed the highest number of orders (4,947).
•	Seniors (4,568) and Adults (4,554) are nearly equal, showing balanced engagement.
•	Young customers placed the fewest orders (1,197).
•	Overall, older age groups dominate order activity compared to younger ones.

	Diagnostic Analysis (Why did it happen?)
•	Elders leading may reflect higher disposable income, established brand trust, or preference for durable electronics.
•	Seniors and Adults are strong contributors, likely balancing family needs and technology adoption.
•	Young customers lagging could be due to limited purchasing power, reliance on shared family purchases, or preference for cheaper alternatives not captured in this dataset.
•	Product mix (e.g., home appliances, computers) may appeal more to older demographics.

	Predictive Analysis (What is likely to happen?)
•	If trends continue, Elders and Seniors will remain dominant buyers, sustaining order volumes.
•	Adults may grow slightly, especially with lifestyle-driven purchases.
•	Young customers may increase orders gradually as income levels rise and tech adoption accelerates.
•	The overall order distribution will likely remain skewed toward older demographics unless product strategies shift.

	Prescriptive Analysis (What should be done?)
•	Target Elders and Seniors: Offer premium bundles, warranties, and loyalty programs to retain their strong engagement.
•	Engage Adults: Promote mid-range products and family-oriented deals to boost their contribution.
•	Activate Young customers: Introduce affordable entry-level products, student discounts, and gamified marketing campaigns.
•	Segmented campaigns: Tailor promotions by age group to maximize conversion (e.g., appliances for elders, gadgets for young).
•	SMART goal example: Increase young customer orders from 1,197 to 2,000 within the next year through targeted promotions and student offers.

	Detailed orders and product Performance Report (Matrix Table)
 <img width="891" height="457" alt="image" src="https://github.com/user-attachments/assets/4f7af4d1-6284-4fc0-8569-4fa1ef088529" />

	Descriptive Analysis (What happened?)
•	Top categories by quantity sold:
o	Computers (18,357) lead overall.
o	Cell Phones (13,044) and Music/Movies/Audio Books (12,208) follow.
o	Games & Toys (9,278) and Audio (9,828) contribute moderately.
•	Top brands by total sales:
o	Contoso (20,556) dominates across categories.
o	Wide World Importers (11,640) and Southridge Video (10,430) are strong performers.
o	Adventure Works (8,363) and Tailspin Toys (7,177) also contribute significantly.
•	Lowest contributors: Fabrikam (4,866) and Litware (2,323).

	Diagnostic Analysis (Why did it happen?)
•	Contoso’s dominance suggests strong product mix across multiple categories (notably Cell Phones and Computers).
•	Wide World Importers and Southridge Video thrive in specific niches (Computers, Audio, and entertainment).
•	Computers leading category reflects high demand for technology products globally.
•	Low performance in brands like Litware and Fabrikam may be due to limited product range, weaker distribution, or less competitive pricing.
•	Category imbalance: Some categories (e.g., Cell Phones, Computers) are heavily concentrated in a few brands, while others (Home Appliances, TV & Video) are more fragmented.

	Predictive Analysis (What is likely to happen?)
•	Computers and Cell Phones will likely remain dominant categories as technology adoption continues.
•	Entertainment categories (Music/Movies/Audio Books) may grow further with digital consumption trends.
•	Brands with diversified portfolios (Contoso, Wide World Importers) will sustain leadership.
•	Smaller brands may continue to lag unless they innovate or expand into high-demand categories.
•	Games & Toys could see seasonal spikes but remain secondary compared to tech-driven categories.

	Prescriptive Analysis (What should be done?)
•	Leverage Contoso’s strength: Expand its successful strategies (pricing, distribution, product innovation) to other categories.
•	Boost weaker brands: Fabrikam and Litware should focus on niche products or partnerships to increase visibility.
•	Category strategy:
o	Invest in Computers and Cell Phones for sustained growth.
o	Use Audio and Games/Toys as complementary categories to attract diverse demographics.
 
	12.Final Conclusion
The dashboard provides a comprehensive, multi-dimensional view of global electronics retail performance, integrating revenue, profit, customer demographics, product categories, and regional trends.
With $23.71M revenue and $526.49K profit, the business shows strong sales but relatively modest profitability, highlighting the need to optimize margins.
High-margin products contribute the largest share (42.5%), but medium margins (39.5%) remain critical for sustaining volume. Low margins (17.9%)
Orders are balanced between male and female customers, while elder and senior groups dominate purchases
The United States leads in order volume, peaking in 2019 before declining, while other countries show smaller but steady contributions.
Computers, Cell Phones, and Entertainment products drive the highest quantities sold, with Contoso, Wide World Importers, and Southridge Video emerging as leading brands.































