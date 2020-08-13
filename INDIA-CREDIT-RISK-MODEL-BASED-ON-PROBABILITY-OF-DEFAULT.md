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
Below are the variables with no missing values after imputation. 







