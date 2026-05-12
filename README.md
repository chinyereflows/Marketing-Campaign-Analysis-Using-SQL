# Marketing-Campaign-Analysis-Using-SQL
Analyzed marketing campaign performance using SQL to uncover insights on ROI, conversion rates, customer behavior, ad effectiveness, and revenue drivers. The project explores channel performance, funnel drop-offs, device optimization, and high-value customer segments to support data-driven marketing decisions.
## Project Overview
This project aimed to analyze the performance of marketing campaigns to evaluate profitability, conversion efficiency, customer behavior, and advertising effectiveness. The project focuses on understanding how different marketing channels, customer demographics, devices, and ad formats contribute to business growth and revenue generation.
The goal of the analysis is to help the business make more informed marketing decisions, optimize advertising spend, improve customer targeting, and maximize return on investment (ROI).
## Objectives
- Analyze marketing channel performance
- Determine campaign conversion efficiency
- Understand customer behavior and segmentation
- Evaluate ad effectiveness
- Determine how devices affect campaign performance
- Identify key revenue drivers
## Tools and Techniques Used
### Tools
- SQL
### SQL Techniques Used
- Joins
- DDL, DML, and DQL
- Aggregate functions
- Funnel analysis
- Customer segmentation
- CASE statements
- Common Table Expressions (CTEs)
- Subqueries
- KPI calculations
## Data Source
This project consists of data spread across 5 csv files.
- Customers: Customer demographics and sign-up data
- Orders: Actual conversions in the form of sales and revenue
- Sessions: Session-level data including pages visited and interaction records
- Ads: Ad details, ad type, and cost-per-click (CPC)
- Campaigns: Marketing campaign details, channel, budget, and dates
## Business Questions
1. Channel Performance
- Which campaigns have the highest spend relative to conversions?
- Which campaign generates the most revenue compared to spend?
- What is the ROI per campaign?
2. Conversion Funnel
- Which device has the highest conversion rate relative to orders placed?
- Which channel converts best?
- Where are users dropping off in the funnel?
3. Customer Behavior
- Which age group generates the most revenue?
- Do certain countries convert better than others?
- Are returning customers more valuable than new ones?
4. Ad Effectiveness
- Which ad type performs best?
- Does higher CPC produce better conversions?
5. Device Optimization
- Do mobile users convert at a lower rate than desktop users?
- Should the company invest in optimising the mobile experience?
6. Revenue Drivers
- Which product category drives the most revenue?
- Which channel brings in the highest-value customers?
## Insights
1. Channel Performance
<img width="1205" height="619" alt="camp perf 2" src="https://github.com/user-attachments/assets/ec04430e-1551-427c-9f56-b61a0f0b7804" />
<img width="1201" height="631" alt="camp perf 3" src="https://github.com/user-attachments/assets/7b7d9354-26c0-4acb-94a6-d6a9f2bf4ac7" />
<img width="1206" height="621" alt="camp perf" src="https://github.com/user-attachments/assets/c0089d17-51a5-48d2-a3cb-a98d98215558" />


**Email dominates spend and volume, but Google Ads is the most efficient channel.**
Email campaigns carry the highest budget at $1,782,410 and generate the most conversions (475 orders) and the most total revenue ($69,107). However, Google Ads with a significantly smaller budget of $118,477 generates $15,598 in revenue and holds the highest ROI at 13.17%, compared to Email's 3.87%.
This gap shows that while Email wins on scale, Google Ads wins on efficiency. The business is currently underinvesting in a capital-efficient channel.

2. Conversion Funnel
<img width="1205" height="624" alt="conv funnel" src="https://github.com/user-attachments/assets/951d254b-c671-4530-a901-1af5f1461eff" />
<img width="1202" height="628" alt="conv funnel 2" src="https://github.com/user-attachments/assets/1c6ba409-083e-4a8f-bdb0-b6800531d479" />
<img width="1204" height="620" alt="conv funnel 3" src="https://github.com/user-attachments/assets/8a2b9599-7e8f-4cb0-8c42-93873d08e620" />

**Desktop converts slightly better; mobile drives more traffic but leaks more value.**
Desktop users convert at 24.4% versus mobile's 23.8% a small but meaningful gap when applied across high session volumes. Mobile records the highest number of visits and orders, but the lower conversion rate suggests friction in the mobile purchase journey.
**Facebook converts fastest; Email brings the most traffic.**
Facebook ads have the highest conversion rate at 24.93%, followed by Email at 24.09%. Despite this, Email drives the most sessions (1,214 visits) and the most orders (475), making it the highest-volume channel even if not the most efficient converter.
**Google Ads has the highest drop-off rate at 77%.**
This is a significant funnel leak for a channel that has the highest ROI when it does convert. The high drop-off likely points to a landing page or targeting issue, customers are clicking through but not completing the journey. 

3. Customer Behavior
<img width="1205" height="618" alt="cus behav" src="https://github.com/user-attachments/assets/f3a7a767-2f4c-4b02-8a23-8778ce5f838b" />
<img width="1204" height="617" alt="cus behav 2" src="https://github.com/user-attachments/assets/dc52ec4c-1de5-4b62-9826-3b7ceecc9764" />
<img width="1202" height="617" alt="cus behav 3" src="https://github.com/user-attachments/assets/7d32d70a-e126-4463-9152-428571c42621" />

**The 25–34 age group is the most valuable customer segment.**
Customers in the 25–34 bracket generate the most revenue, indicating that campaigns designed for this demographic convert better and produce higher returns. This segment should be the primary audience for future campaign targeting.
**The UK converts at a higher rate, but the US generates more revenue.**
The UK holds a conversion rate of 1.03% versus the US at 1.02%. However, the US outperforms significantly on total revenue, suggesting that US customers have a higher average order value or represent a larger active customer base. Conversion rate alone is not a reliable proxy for market value.
**Returning customers contribute 69.8% more average revenue than new customers.**
This is one of the strongest findings in the dataset. It confirms that retention strategies are working and that the business's existing customer base is its most profitable asset. Continued investment in retention, such as loyalty programmes or personalised re-engagement campaigns, carries a measurable and demonstrable return.

4. Ad Effectiveness
<img width="1203" height="609" alt="image" src="https://github.com/user-attachments/assets/a2261c91-d3a3-4b8c-b132-c7335fe0f620" />
<img width="1201" height="626" alt="ad eff" src="https://github.com/user-attachments/assets/64d1327d-ba3e-40a8-aa66-dbc63efc7af1" />

**Carousel ads are the top-performing format.**
Carousels achieve a 1.15% conversion rate and generate $70,655 in revenue, the strongest performance of any ad type. This likely reflects the format's ability to walk customers through a product story progressively, lowering decision friction compared to static single-image ads.
**Higher CPC does not guarantee better conversions.**
The data shows no consistent correlation between cost-per-click and conversion rate. This is critical for budget decisions; the business should not assume that paying more per click will yield better results. Targeting quality and creative relevance matter more than bid amount.

5. Device Optimization
<img width="1205" height="620" alt="dev op" src="https://github.com/user-attachments/assets/e028bef6-fb09-424b-964c-553b37cb5005" />

**Mobile has a higher ROI but a lower conversion rate**
Mobile devices deliver an ROI of 1.109 versus desktops' 1.08, yet mobile converts at 23.8% compared to desktop's 24.4%. This suggests mobile generates relatively strong returns despite customers being less likely to complete a purchase on it. Improving the mobile conversion rate through UX improvements, faster load times, and a simplified checkout flow could make mobile the highest-performing surface across both ROI and conversion volume.

6. Revenue Drivers
<img width="1203" height="609" alt="rev drive 2" src="https://github.com/user-attachments/assets/f78f91d0-75ea-45ca-98b4-d8f6f6a3d98d" />
<img width="1202" height="624" alt="rev drive" src="https://github.com/user-attachments/assets/2cb111a8-e249-47d0-8a06-514c5c7a158e" />


**Haircare is the primary revenue driver.**
The haircare category generates $63,708 in revenue, the highest of any product category. This makes it the most logical target for increased marketing investment, dedicated campaign budgets, and promotional activity.
**Instagram brings in the highest-value customers despite lower overall revenue.**
Instagram customers have an average order value of $160.66, the highest across all channels, despite Email campaigns generating more total revenue. Instagram is not a volume channel but a high-value acquisition channel. Optimising Instagram ad creative and targeting to increase conversion rate could improve its revenue contribution.

## Recommendations
1. **Test a larger Google Ads budget.**
Google Ads has the highest ROI at 13.17% despite having the lowest spend allocation. This shows a budget optimisation opportunity. A controlled test increasing Google Ads spend by 20–30% would determine whether the efficiency holds at scale, and whether it can absorb more budget without diminishing returns.
2. **Investigate the Google Ads drop-off rate.**
A 77% drop-off rate on the channel with the highest ROI is a solvable problem. Probable causes include slow landing page load times, a mismatch between ad creative and landing page content, or poor mobile experience at the destination. Addressing this leak could increase Google Ads revenue without any additional spend.
3. **Prioritise the 25–34 demographic in campaign targeting.**
This age group generates the most revenue across the dataset. Future campaigns should be structured around this segment.
4. **Invest more in carousel ad formats.**
Carousels outperform other ad types on both conversion rate and revenue. The business should increase carousel usage across channels and test carousel-first creative strategies.
5.  **Fix the mobile conversion gap.**
Mobile drives the most traffic and holds the highest ROI, but converts at a lower rate than desktop. A UX audit of the mobile checkout flow requires immediate action, specifically identifying where in the session mobile users are exiting and simplifying the steps between landing and purchase completion.
6. **Protect and grow the returning customer base.**
At 69.8% higher average revenue than new customers, returning customers are the business's most valuable segment. Retention investment such as email re-engagement sequences, loyalty incentives, and personalised product recommendations should be treated as a revenue strategy, not just a customer service function.

## Conclusion
This analysis examined a multi-channel marketing funnel across five interconnected datasets, uncovering several findings that directly challenge conventional assumptions about spend and performance. The most capital-efficient channel (Google Ads) is the most underfunded. The highest-volume channel (Email) delivers the lowest ROI. The highest-value customers (Instagram) come from a channel not yet optimised for conversion. And the most valuable customers the business already has, returning buyers, generate 69.8% more revenue than new ones.
The clearest path to revenue growth is not acquiring more customers. It is fixing the funnel leaks on high-efficiency channels, shifting budget toward what demonstrably works, and deepening the relationship with the customers who are already buying.
