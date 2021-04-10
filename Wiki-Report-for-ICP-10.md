## Video Link : 
1. https://drive.google.com/file/d/1FtUSmBPqY_EdyywWMzpw-cyvwGeN3jcj/view?usp=sharing
2. https://drive.google.com/file/d/1WZwcW4mRB9_jv7Z6QBIteHGBxFtMD8Fw/view?usp=sharing

***
## Question 1 , Question 2 : 
In the code provided https://umkc.box.com/s/3so2s3dx7cjp4hwnurjx6t3it161ptey, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run2.Add embedding layer to the model, did you experience any improvement?
## Explanation : 
1. Imported the libraries
2. Imported the data
3. Mistake 1 : input_dim is not defined

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-10/Screenshots/DL%203%20Q1%20Mistake%201.PNG)

4. Mistake 2 : Generally, we use softmax activation instead of sigmoid with the cross-entropy loss because softmax activation distributes the probability throughout each output node. 

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-10/Screenshots/DL%203%20Q1%20Mistake%202.PNG)

5. Mistake 3 : As the main moto of predection is positive or negative we will remove 'unsup' value from label column and will pass number of classes as 2 instead of 3

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-10/Screenshots/DL%203%20Q1%20Mistake%203.PNG)

6. Accuracy and loss plots
![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-10/Screenshots/DL%203%20Q1%20Accuracyplot.PNG)
![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-10/Screenshots/DL%203%20Q1%20Loss%20plot.PNG)

## Embedding the layers:

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-10/Screenshots/DL%203%20Q2%20Embeddinglayers%20.PNG)

7. Accuracy and loss plots
![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-10/Screenshots/DL%203%20Q2%20Accuracyplot.PNG)
![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-10/Screenshots/DL%203%20Q2%20Loss%20plot.PNG)


***
## Question 3 : Apply the code on 20_newsgroup data set we worked in the previous classes
## Explanation 
1. Imported the libraries
2. Imported the data
3. Found Accuracy and loss of the model 

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-10/Screenshots/DL%203%20Q3%20Accuracy%20and%20Loss.PNG)

4. Accuracy and loss plots

![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-10/Screenshots/DL%203%20Q3%20Accuracyplot.PNG)
![](https://github.com/NagaSurendraBethapudi/Python-ICP/blob/main/ICP-10/Screenshots/DL%203%20Q3%20Loss%20plot.PNG)


***
### Learnings : 
I learned about word embedding, Frequency based encoding, prediction based encoding, different activation functions and embedding the layers.
### Difficulties:
Everything looks good