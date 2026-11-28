# \-plp-da-a4-student-eda-and-board-report

\# Student Performance EDA and Duka Electronics Board Report



\## Project Overview



This project analyses two datasets:



1\. \*\*Student Performance:\*\* Explores academic performance, attendance, study hours, school type, gender and county.

2\. \*\*Duka Electronics:\*\* Analyses sales revenue, branch performance, products, sales channels and quarterly trends.



\## Tools Used



\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Google Colab

\- Looker Studio



\## How to Run the Project



1\. Clone this repository.

2\. Install the required libraries:



&#x20;  ```bash

&#x20;  pip install -r requirements.txt

&#x20;  ```



3\. Run `generate\_data.py` to generate both datasets.

4\. Open `student\_eda.ipynb` to explore student performance.

5\. Open `board\_report.ipynb` to explore Duka Electronics sales and board visualisations.



\## Five Key Student EDA Insights



1\. \*\*Overall performance:\*\* 56.0% of students were in the Meeting band, 35.6% were Exceeding, and 8.25% were At Risk.

2\. \*\*School-type gap:\*\* Private schools recorded an average score of 76.01 compared with 70.46 for public schools, a difference of approximately 5.55 points.

3\. \*\*Study hours:\*\* Study hours had a positive correlation with average score (0.704).

4\. \*\*Attendance:\*\* Higher attendance bands were associated with higher average scores in both public and private schools.

5\. \*\*County differences:\*\* Kisumu had the highest average score (73.07), while Turkana had the lowest (70.97).



\## Duka Electronics Board Report



!\[Duka Electronics Board Report](reports/duka\_board\_report.png)



\## Board Summary



Duka Electronics generated KES 71.79 million in revenue from 1,000 orders during H1 2026. However, overall revenue declined slightly by 0.33% from Q1 to Q2, alongside a reduction in orders from 518 to 482.



Branch performance revealed significant differences. Eldoret recorded the strongest growth at 49.94%, followed by Kisumu at 16.98% and Nairobi at 9.10%. In contrast, Mombasa declined by 25.46% and Nakuru by 26.52%. These two branches require management attention.



Laptops generated the highest product revenue at KES 41.54 million, while tablets recorded the highest unit sales at 691. In-store sales remained the leading channel, contributing KES 40.97 million.



For H2, management should investigate the causes of declining performance in Mombasa and Nakuru, study successful practices in Eldoret, and strengthen product and channel strategies. These actions should support revenue recovery and sustainable growth.



\## Looker Studio Dashboard



\[Open the Duka Electronics Dashboard](https://datastudio.google.com/reporting/eca75418-ce7b-4d98-82e2-0c458560ec61)



\### Dashboard Screenshots



\*\*Dashboard overview\*\*



!\[Dashboard Overview](dashboard\_screenshots/dashboard\_overview.png)



\*\*Dashboard breakdowns\*\*



!\[Dashboard Breakdowns](dashboard\_screenshots/dashboard\_breakdowns.png)



\## Project Limitations



\- The datasets are generated for learning and analysis, not actual business or school records.

\- Correlation does not establish causation.

\- The study-hours trend line is a simple linear model and does not account for every factor affecting academic performance.

\- The Duka analysis covers only the first half of 2026.



\## Author



Caleb Leshao

