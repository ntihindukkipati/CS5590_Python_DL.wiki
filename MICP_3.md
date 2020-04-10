<h1>MICP_3</h1><br>
<b>1. In the code provided, there are three mistakes that stops the code from running successfully. find those mistakes and explain why they need to be corrected to be able to get the code run.</b><br>
Errors that I have faced are<br>
1.Tensorflow version error<br>
2.Input_dimension in our case it is 2000<br>
3. Neuron in the last layer is 3 because we have 3 for prediction (pos, neg, unsup)<br>
4.activation function I have used softmax as it is giving better accuracy<br>
As far I have learned softmax gives good accuracy than other activation functions<br>
 
<b>2. Add embedding layer to the model, did you experience any improvement?</b><br>
ANS:  <br>
The accuracy got decreased but in the previous model it got overfit but when I have added embedded layer the accuracy and validation accuracy are at the same point which means it got underfit.<br>
  








<b>3. Apply the code on 20_newsgroup data set we worked in the previous classes</b><br>
From sklearn. datasets import fetch_20newsgroups<br>
newsgroups_train =fetch_20newsgroups (subset='train', shuffle=True, categories = categories,)<br>
  




<b>4.Plot the loss and accuracy using history object<b><br>
 
<h2>*Bonus</h2><br>
 <b>Question</b><br>
<b>1. Predict over one sample of data and check what will be the prediction for that.</b><br>
 



<b>2.Plot loss and accuracy in Tensorboard.</b><br>
 

  
