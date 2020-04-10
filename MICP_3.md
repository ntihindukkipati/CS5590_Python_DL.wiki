<h1>MICP_3</h1><br>
<b>1. In the code provided, there are three mistakes that stop the code from running successfully. find those mistakes and explain why they need to be corrected to be able to get the code run.</b><br>
Errors that I have faced are<br>
1.Tensorflow version error<br>
2.Input_dimension in our case it is 2000<br>
3. Neuron in the last layer is 3 because we have 3 for prediction (pos, neg, unsup)<br>
4.activation function I have used softmax as it is giving better accuracy<br>
As far I have learned softmax gives good accuracy than other activation functions<br>
![Screenshot (546)](https://user-images.githubusercontent.com/54405951/79029246-2ddd3900-7b59-11ea-8cc0-d063981a5cc3.png)


 
<b>2. Add embedding layer to the model, did you experience any improvement?</b><br>
ANS:  <br>
The accuracy got decreased but in the previous model it got overfit but when I have added embedded layer the accuracy and validation accuracy are at the same point which means it got underfit.<br>
![Screenshot (547)](https://user-images.githubusercontent.com/54405951/79029247-2ddd3900-7b59-11ea-9718-0e2508b92628.png)
![Screenshot (548)](https://user-images.githubusercontent.com/54405951/79029236-2c137580-7b59-11ea-8fcf-0f5babc68cbd.png)


  








<b>3. Apply the code on 20_newsgroup data set we worked in the previous classes</b><br>
From sklearn. datasets import fetch_20newsgroups<br>
newsgroups_train =fetch_20newsgroups (subset='train', shuffle=True, categories = categories,)<br>
![Screenshot (549)](https://user-images.githubusercontent.com/54405951/79029238-2cac0c00-7b59-11ea-889e-6418d8a85611.png)
![Screenshot (550)](https://user-images.githubusercontent.com/54405951/79029239-2cac0c00-7b59-11ea-9929-837f1ee27b93.png)


  




<b>4.Plot the loss and accuracy using history object<b><br>
![Screenshot (551)](https://user-images.githubusercontent.com/54405951/79029240-2d44a280-7b59-11ea-904e-f3a0787dc88c.png)


 
<h2>*Bonus</h2><br>
 <b>Question</b><br>
<b>1. Predict over one sample of data and check what will be the prediction for that.</b><br>
 
![Screenshot (552)](https://user-images.githubusercontent.com/54405951/79029241-2d44a280-7b59-11ea-9819-e9a64dffb6ef.png)



<b>2.Plot loss and accuracy in Tensorboard.</b><br>
![Screenshot (552)](https://user-images.githubusercontent.com/54405951/79029241-2d44a280-7b59-11ea-9819-e9a64dffb6ef.png)
![Screenshot (544)](https://user-images.githubusercontent.com/54405951/79029243-2d44a280-7b59-11ea-8700-a7046898687f.png)
![Screenshot (545)](https://user-images.githubusercontent.com/54405951/79029244-2ddd3900-7b59-11ea-97ce-77ed3ac3da8c.png)

  
