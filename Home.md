In the dataset, there are 2614 entries and 22 columns. This dataset is required to undergo certain pre-processing steps to get a qualified analysis report. In some column like, “company.sector”, the values are given with spaces at the front, for example, “ software”, instead of “Software”. We need to clean this data before providing solutions.

Dataset Pre-Processing

Step 1 – Imported the libraries like Pandas, matplotlib.pyplot, squarify, seaborn, Math, Numpy, warnings, matplotlib and country_converter for the further solution development.

![image](https://github.com/anjalisudhanengr/Billionaires-data-analysis-using-big-data-Python-/assets/173201280/fc91d868-d8a5-4cc4-a5ad-de5b3aa2e804)

Step 2 - Read the data from “billionaires.csv” dataset and start performing the pre-processing steps. This is the step where we analyse the data as a whole.

![image](https://github.com/anjalisudhanengr/Billionaires-data-analysis-using-big-data-Python-/assets/173201280/a7699c17-67ee-4687-a18f-7c342c9346bf)

Step 3 - We could find that in some values given in the dataset for the column “company.sector”, there were unwanted spaces.

![image](https://github.com/anjalisudhanengr/Billionaires-data-analysis-using-big-data-Python-/assets/173201280/3266efee-29e2-42a7-ac29-26ae5ef5634f)

Step 4 - After dropping the null values, we can check in the dataset for any duplicate values. Having duplicate values in the dataset can result in issues like over-representing, skewing statistical measures and reducing effectiveness.

![image](https://github.com/anjalisudhanengr/Billionaires-data-analysis-using-big-data-Python-/assets/173201280/f32911e3-4e4e-4445-8d41-ca8db5929fd3)

Step 5 – Check for the unique count values in the dataset. This can help us in understanding potential risk issues by giving us an idea on the structure and distribution of data.

![image](https://github.com/anjalisudhanengr/Billionaires-data-analysis-using-big-data-Python-/assets/173201280/2e398c67-db95-4586-8990-33fae8b6f093)

Step 6 – Understand about the datatypes of each column in the given dataset.

Step 7 – Finding the correlation of the given dataset.
In order to find the correlation of the data, we have created a box plot. For age, there are outliers formed below 29 counts. This is because; there are no values in the age field below 29.

![image](https://github.com/anjalisudhanengr/Billionaires-data-analysis-using-big-data-Python-/assets/173201280/22be7bf1-0b45-416b-82a5-714768314cc8)

Step 8 - For the purpose of analysis, below columns were dropped as not much information was provided about them to make a definitive and valid point about data,  
•	‘wealth.how.from emerging’
•	‘wealth.how.was founder’
•	‘wealth.how.was political’
•	‘location.gdp’
After the removal of unwanted columns, the dataset now has 18 columns.

Gender Disparity
There is a wide disparity of Gender in the billionaire’s data which can be seen as follows – 

![image](https://github.com/anjalisudhanengr/Billionaires-data-analysis-using-big-data-Python-/assets/173201280/0776d5ec-b568-47c4-8303-5ad378262f30)

From the graph above, we can clearly see the big disparity in the gender of male and female when it comes to billionaires and it is a very widely documented issue in business and finances. 

Billionaire industry and their wealth

From the given dataset, we have tried to analyse and visualize the net worth of the billionaires according to their flourished industries. The graph above shows that most of the billionaires have gained their wealth from the “Consumer” industry followed by “Technology-Computer” and “Media”, as below ,

![image](https://github.com/anjalisudhanengr/Billionaires-data-analysis-using-big-data-Python-/assets/173201280/f2226a15-f044-4622-b846-d08e939765d3)

![image](https://github.com/anjalisudhanengr/Billionaires-data-analysis-using-big-data-Python-/assets/173201280/8ee462a6-a7e6-4626-80ee-b04591db7a3d)

Company Relationship

As per the dataset, we have grouped and reframed the company relationship data in order to perform the analysis. Furthermore, the majority of the billionaires who have been at the top of the industry have the following relations with the company – 

![image](https://github.com/anjalisudhanengr/Billionaires-data-analysis-using-big-data-Python-/assets/173201280/a3bb12f3-7057-4b9b-a0f1-550196a7a8f8)

HYPOTHESIS TESTING

As per the dataset, we will be performing T-test null hypothesis for the below - 
Case 1: 
H0 – There is no significant difference in the mean net worth of self-made billionaires and those who inherited their wealth.

![image](https://github.com/anjalisudhanengr/Billionaires-data-analysis-using-big-data-Python-/assets/173201280/2563eebb-6d37-4100-a232-f76499930ebc)

Upon hypothesis testing, 
t-statistic: -0.2063084908410175
p-value: 0.8366216782830107
This p-value is higher than the selected threshold (0.05). From testing, we have found that a greater majority of the billionaire are self-made (more than 1000) and about 600 have inherited from their father. No existing billionaires have inherited wealth from their mother and more than 180 existing billionaires are generational. Thus, null hypothesis (H0) cannot be rejected. 

Case 2:
Ho – There is no difference in the mean age between males and females.

![image](https://github.com/anjalisudhanengr/Billionaires-data-analysis-using-big-data-Python-/assets/173201280/81c44731-473e-45de-b796-28f414ba19d6)

Upon hypothesis testing, 
t-statistic: 0.332720086814035
p-value: 0.7394576924492109
As the p-values is greater than the significance level (alpha = 0.05), the null hypothesis (H0) is accepted.

