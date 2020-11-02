### Welcome to the canadian_cities_nn wiki!

## Objective
The purpose of this project is to use time series data that describes the wind speeds in 158 Canadian cities. I retrieved the data from the Canadian Federal Government Open Data Portal, converted each file from text to .csv format, and cleaned each dataset with python's panda library (see the Code for the specific methods and approach used). The main objective of this project was to increase my understanding of popular predictive analytic models in the fields of Data Science and Machine Learning. With the help of Google's crash course on Machine Learning, I was able to build a Neural Network and a Linear Regression model to compare each model's mean squared error (MSE) and overall loss. 

## Direction
I decided to select the features that represented each season, rather than focussing on each month because I thought it would be interesting and more succinct to focus on investigating the impact of changing Canadian seasons on wind speeds in Canadian cities. I decided to do a feature cross between three seasons: Spring, Summer, and Autumn into a variable called Seasons. The reason for this was to increase the predictive ability of the Seasons feature, while using the Winter label and data as a hyperparameter. The choice to use Winter as a hyperparameter was arbitrary. 

## Results and Conclusion
I documented the same analytics for both the Linear Regression model and the Neural Network Model. The analytics I collected for both models were the overall loss and the mean squared error (MSE). For the Linear Regression model, the overall loss and MSE on the training set was 0.8245 and 0.8245, respectively. On the test, the overall loss and MSE were 0.8455 and 0.8455, respectively. As you can see, a higher loss and MSE on the test set may be an indication of the model overfitting to the data. I would have liked to see a lower loss and MSE for both metrics.

For the Neural Network I tried to control for overfitting by adding a Dropout Regularization layer between my first and second layers. The results I received on the training set were an overall loss of 0.8359 and an MSE of 0.8268. On the test set I received a loss of 0.8519 and an MSE if 0.844. I will interpret this as the model overfitting to the data, however, I am even more surprised that the analytics are higher than those of the Linear Regression Model. The potential reasons for these results could be the scope of the data I chose, there were only 9547 rows of data and I chose to use 4 columns, Summer, Spring, Winter, and Autumn. Adding more cities to the data may allow the models (especially the Neural Network) to make better predictions by decreasing the overall loss and MSE. These models are subject to change over time, as I continue to tweak hyperparemeters and add more data or labels. 

## Linear Regression Training set loss Visualization

![Linear Regression Training set loss Visualization](https://github.com/git-ekeh/canadian_cities_nn/blob/main/linear_regression.png)

## Neural Network Training set loss Visualization

![Neural Network Training set loss Visualization](https://github.com/git-ekeh/canadian_cities_nn/blob/main/neural_net_loss.png)

