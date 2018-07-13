## Tensorboard and learning the benefits of patience...

Once I had my model down, I wrote the code to send the summarized data to the Tensorboard and created a visual representation of the flowchart, loss, and prediction data. Once the data was through running I noticed the model lacked the accuracy that I wanted. To remedy this I changed the epoch range form 80 to 300, and when I saw an increase in the model I saw a significant change in the accuracy... 

![](https://github.com/parcmepperman/DeepLearning_Lab1_Team6/blob/master/DL_Lab_1_Team6_Student24/images/prediction_300.png)

![](https://github.com/parcmepperman/DeepLearning_Lab1_Team6/blob/master/DL_Lab_1_Team6_Student24/images/loss_300.png)

This got me thinking, why not try 3000 and just see what happens. The loop took approximately 15 minutes and when it was done the change was surely worth the wait...

![](https://github.com/parcmepperman/DeepLearning_Lab1_Team6/blob/master/DL_Lab_1_Team6_Student24/images/prediction_3000.png)

![](https://github.com/parcmepperman/DeepLearning_Lab1_Team6/blob/master/DL_Lab_1_Team6_Student24/images/loss_3000.png)
