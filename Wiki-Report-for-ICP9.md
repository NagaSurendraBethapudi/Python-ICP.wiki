## Video Link : https://drive.google.com/file/d/1IR8flVYrmYEH0ABegMIuMZgLIAppbw0K/view?usp=sharing

***
## Question 1:
Plot the loss and accuracy for both training data and validation data using the history object in the source code (https://umkc.box.com/s/10nrlk6216fncengv7qxbbw5o9vgc3hs)
## Answer : 
1. Imported the libraries.
2. Imported test and train data from MNIST.
3. Processed the data and built the model.

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/rawcode.PNG)

4. Evaluated result on test data.

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/Evaluation%20result%20on%20Test%20data.PNG)

5. Loss and Accuracy data plot 

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/Loss%20plot%20without%20scaling.PNG)
![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/Accuracy%20%20Plot.PNG)


***

## Question 2:
Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image
(https://umkc.box.com/s/10nrlk6216fncengv7qxbbw5o9vgc3hs
## Answer : 
1. Imported the libraries.
2. Imported test and train data from MNIST.
3. Processed the data and built the model.

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/rawcode.PNG)

4. Evaluated result on test data.

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/Evaluation%20result%20on%20Test%20data.PNG)

5. Predicted the unknown data 

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/Image%20Predection.PNG)


***
## Question 3 : 
We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens.
(https://umkc.box.com/s/10nrlk6216fncengv7qxbbw5o9vgc3hs)
## Answer : 
1. Imported the libraries.
2. Imported test and train data from MNIST.
3. Processed the data and built the model.
4. Modified the model.

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/Adding%20more%20hidden%20layers.PNG)

5. Evaluated result on test data

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/Evaluation%20result%20on%20Test%20data%20after%20adding%20hidden%20layers.PNG)

6. Loss and Accuracy data plot

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/Loss%20plot%20after%20adding%20hidden%20layers.PNG)
![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/Accuracy%20%20Plot%20after%20adding%20hidden%20layers.PNG)

7. Conclusion after adding more hidden layers:
* Loss was reduced to 10% from 12%
* Accuracy was same


***

## Question 4 :
Run the same code without scaling the images and check the performance
(https://umkc.box.com/s/10nrlk6216fncengv7qxbbw5o9vgc3hs
## Answer : 
1. Imported the libraries.
2. Imported test and train data from MNIST.
3. Processed the data and built the model.
4. Removed Scaling
5. Modified the model.

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/Adding%20more%20hidden%20layers.PNG)

6. Evaluated result on test data

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/Evaluation%20result%20on%20Test%20data%20without%20scaling.PNG)

7. Loss and Accuracy data plot

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/Loss%20plot%20without%20scaling.PNG)
![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-9/Screen%20Shots/Accuracy%20data%20without%20scaling.PNG)

7.Conclusions without doing scaling:
* Loss was increased from 10% to 12%
* Accuracy was reduced to 96% from 98%


***

## Challenges : 
Everything looks good.
