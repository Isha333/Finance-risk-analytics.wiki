Welcome to the Finance-risk-analytics wiki!

# Objective of analysis 
The aim here, is to create an Indian credit risk(default) model, based on probability of default using logistic regression framework.
We have an organization’s data with us, which is mainly categorized into 4 factors- Company's size, Profit, Leverage and Liquidity. 
We need to analyse our most significant features belong to these 4 factors, to find “Net-worth next year” - this represents the individual's company net worth for coming year. This is our dependent variable. 

According to Sick Industrial Company Act (SICA, 1985), if a company is registered for more than 5 years and have incurred cash loss for two consecutive years, showing a negative net-worth is considered as sick company. They likely default. 
Here our dependent variable “Net-worth Next Year” will be marked as 1 when its value is negative, means the company will default.
It will marked as 0 if the value remain positive, means the company will not default. 

# Features in our data set 

![011size](https://user-images.githubusercontent.com/44000865/90152990-0f58aa00-dda6-11ea-921d-80335431eb93.PNG) ![012 profit](https://user-images.githubusercontent.com/44000865/90153148-3c0cc180-dda6-11ea-88e3-7dfab7019dc9.PNG)

![liquid](https://user-images.githubusercontent.com/44000865/90153345-7aa27c00-dda6-11ea-882f-8690efecddca.PNG) ![mix](https://user-images.githubusercontent.com/44000865/90153370-842be400-dda6-11ea-9c8f-fa9c6e1a13ef.PNG)


The table above represents the features and its category, which information they describe. 

We have total 52 variables describing features of the company or the balance sheet of an organisation. Total assets, income, capital, sales, net worth is present year represents a business size. 
Cost of equity at time of issue, changing stock price with market conditions, shares with the shareholders or with the company, capital employed after deducting all current liabilities from current assets gives information about the financial figure of the company owned by customer. 
Income from all sources, all reserves and funds, net profit after paying all taxes – these information help evaluating the annual profits made by the company. Negative figures indicates company is in loss. 

Creditors turnovers, debtors turnovers, finished goods turnover, Raw material, WIP turnover informs the liquidity or cash available with the company in certain period of time. Cash from per day sales, cash with respect to current liabilities, shareholders funds gives a figure of cash availability at any point of time. Contingent liabilities gives figure of cash availability during uncertain events. 

Only feature PE on BSE represents the market sentiment. It describes current stock price divided by its earning per share. 
Each feature in leverage category describes the money that is borrowed through various ways. 
Networking capital and total expenses are very important features which helps to know the expenses done by customer and net capital he has with them with respect to size of business. 

### Missing value treatment    
Most of variables have missing values. As we have both positive and negative values in each variable so we are imputing the missing values with median. Except one variable, “Equity face value”. This variable has two value either 10 or 100 so to impute this I have used “MICE” technique.

### Outliers 

![1 out](https://user-images.githubusercontent.com/44000865/90174388-86e90200-ddc3-11ea-9249-c86a41206000.PNG)


We have raw data set containing all information. 
“Num” and “Deposits accepted by all banks” are removed as they are observed non significant to model.  
The above figure represents the outliers through multi variate analysis. Linear model of company data set where “net worth next year” is dependent variable and rest all are predictors. Cooks distance is used to find outliers and we have got only 8 outliers here.  8 out of 3541 observations, which very low than 3% of entire data set. So we are removing these outliers from data set.

### New Variable creation 

“Net worth next year” is converted to factor variable “Default...1”. 0 for positive net worth values and 1 for negative net worth values.  
4 new variables are created with respect to leverage, liquidity, size and profit. Debt to total assets ratio is ratio obtained by dividing total “borrowings” and “total assets”. Debt to liability ratio is obtained by dividing total “borrowings” by “total liabilities”. Net working capital to liability ratio is obtained by dividing “net working capital” to “current liabilities”. PAT to asset ratio is obtained by dividing “Profit after tax” to “total asset”. Few of these variables are used in “**altmaz Z score evaluation**” for India. 

![new varibles](https://user-images.githubusercontent.com/44000865/90174695-0545a400-ddc4-11ea-8bd4-98ee7c888b68.PNG)

### Model creation 

As we have many ratios and variables that are used to create those ratios in this data set, removing few of those primary variables to avoid multicollinearity issue. Below is the final set of variables used to create our linear regression model. Total 40 variables.

![final balanced data](https://user-images.githubusercontent.com/44000865/90175085-8ac95400-ddc4-11ea-8ca9-10f53e030a69.PNG)










