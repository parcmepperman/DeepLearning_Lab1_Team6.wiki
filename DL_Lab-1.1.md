## Retrieving the data and importing 
## Writing the model to train and test data
## Prediction based trial and error
I found some BitCoin value data from YAHOO!Finance to run my linear regression model with, I prefer using financial data rather than scientific data for these types of experiments because it is usually fairly linear and easier to predict when training a model. This site in particular lets you download a neat package as far back as you want for free, which meant I had a nice chunk of data to start the project with... 
Source: https://finance.yahoo.com/quote/BTC-USD/history?period1=1514786400&period2=1531458000&interval=1d&filter=history&frequency=1d

First step after looking over the fresh data and making heads or tails of it was to preform many operations trying to figure out the best test data and the parameters that allow the linear regression model to do its thing. This part of the process proved a little tricky but I was able to use a vector along side my row values which allowed data to be pulled without parsing the .xls file... Below you will see the first run of the data, although the learning rate was set fairly low (.0001%), the train model still had a hard time fitting a line to it. I believed this was because BitCoin has been slow to rise since the initial boom so I increased the sensitivity and mapped the results.


![](https://github.com/parcmepperman/DeepLearning_Lab1_Team6/blob/master/DL_Lab_1_Team6_Student24/images/epoch_10%5E-6.png)


** As I change the data and the learning_rate several dozen times and monitor the change, every calculation becomes a little closer to a model that I can use to plot the data.

![](https://github.com/parcmepperman/DeepLearning_Lab1_Team6/blob/master/DL_Lab_1_Team6_Student24/images/epoch_10%5E-10.png)
![](https://github.com/parcmepperman/DeepLearning_Lab1_Team6/blob/master/DL_Lab_1_Team6_Student24/images/epoch_10%5E-8.png)