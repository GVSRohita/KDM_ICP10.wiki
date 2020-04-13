# Knowledge Discovery and Management
## ICP 10
### Venkata Sri Rohita Goparaju - 7

### ICP Requirement:
**Perform the following:**
1. Use the source code and change the train/test ratio and compare your findings with original train/test split (80/20). Explain why you are observing these changes (if any).
2. Also change the validation reviews and run the model again. Report any changes you observe and explain your results. 

### Introduction:
In this ICP we have learned about Sentiment analysis. 
* What is Sentiment Analysis and where and how it is useful in experimenting with things. 
* We also learned about positive and negative sentiments. 
* Representation of positive and negative emotions easily with the help of quintuple.

### Solving the ICP:
In the ICP given, we have been asked to experiment with the given code.
In order to solve the first part: I have changed the threshold factor from 0.8 to 0.7, 0.6 and 0.9 
We have the accuracy changes as shown below:

First, the accuracy of the model is observed when the threshold_factor is 0.8:

![Screen Shot 2020-04-12 at 10 50 02 PM](https://user-images.githubusercontent.com/22124420/79092525-c8cf4200-7d16-11ea-9e75-21ddd23bfd07.png)
![Screen Shot 2020-04-12 at 10 50 10 PM](https://user-images.githubusercontent.com/22124420/79092527-c8cf4200-7d16-11ea-94aa-0628b2623d23.png)

Next, the change in the accuracy of the model is observed when the threshold_factor is decreased from 0.8 to 0.6 and 0.7
![Screen Shot 2020-04-12 at 10 45 58 PM](https://user-images.githubusercontent.com/22124420/79092518-c7057e80-7d16-11ea-8383-27ad721668c4.png)
![Screen Shot 2020-04-12 at 10 46 06 PM](https://user-images.githubusercontent.com/22124420/79092519-c79e1500-7d16-11ea-809d-3e3f7bf3b7bb.png)

![Screen Shot 2020-04-12 at 10 49 11 PM](https://user-images.githubusercontent.com/22124420/79092523-c836ab80-7d16-11ea-9586-d9583442bec6.png)
![Screen Shot 2020-04-12 at 10 49 18 PM](https://user-images.githubusercontent.com/22124420/79092524-c8cf4200-7d16-11ea-8b56-79c89a7f4814.png)

Finally, the change in the accuracy of the model is observed when the threshold_factor is increased from 0.8 to 0.9
![Screen Shot 2020-04-12 at 10 46 45 PM](https://user-images.githubusercontent.com/22124420/79092520-c79e1500-7d16-11ea-9e09-3dae98ac514d.png)
![Screen Shot 2020-04-12 at 10 46 57 PM](https://user-images.githubusercontent.com/22124420/79092521-c836ab80-7d16-11ea-8280-0d92e4985657.png)

![Screen Shot 2020-04-12 at 11 11 09 PM](https://user-images.githubusercontent.com/22124420/79092702-472be400-7d17-11ea-941f-51c61b9e9d4b.png)
![Screen Shot 2020-04-12 at 11 11 35 PM](https://user-images.githubusercontent.com/22124420/79092704-47c47a80-7d17-11ea-8816-2d9095676ea6.png)


To solve the second part: I have changed the validation reviews and also I ran the model. The changes in the accuracy are shown below:
