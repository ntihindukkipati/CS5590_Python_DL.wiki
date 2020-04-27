
# PNEUMONIA DETECTION THROUGH X-RAY

# PYTHON PROJECT
 ## Increment 2

<b>
TEAM 6<br>
B2N<br>
MEMBERS:<br>
KOLLURI, NIKHITHA(12)<br> 
INAKOLLU, SRI NAGA BHUVANESHWARI(9)<br>
DUKKIPATI, SRI SAI NITHIN CHOWDARY(4)<br>
</b>



<b>INTRODUCTION</b><br>
It is very important for all the countries to perform some tests to know whether their people are suffering from any pandemics. Nowadays the pandemic crisis is progressing rapidly. Unfortunately, the capacity of the testing centers is very low in most of the countries. Usually, pneumonia is caused by viruses, bacteria, and sometimes by microorganisms. We can confirm the diagnosis by taking the chest x-ray or blood cells, so here we are using chest x-rays.  It is hard for every person to get the appointment of the doctor due to the evolution of the new virus Covid-19. Through this application, we want to give some mental peace for those who are suspecting whether they suffer from pneumonia or not, and through this, we can also have a chance to predict whether a person is affected by corona or not (as corona mainly affects respiratory system). All this provides us a motivation to choose this dataset and build an application that detects whether a person is suffering from pneumonia or not, as early diagnosis would be an important factor to be treated successfully. 
In this project, we will be predicting whether there exists pneumonia in the given image. We do this by taking the x-rays of some healthy persons and compare them with the x-rays of the people who are suffering from pneumonia. Then we train the model and will predict whether the person is suffering from pneumonia or not. In the present world, the doctors are very busy treating people with COVID-19, through this application we provide a computer-aided diagnosis system that would reduce the burden of clinicians. We can also have a chance to say whether a person is suffering from COVID or not because the COVID virus mainly affects the respiratory system. We have opted for CNN motivated deep learning algorithms, since they have been used as the standard and best choice to classify the medical images.<br>

<b>Objectives:</b><br>
•	To train a model in a way, such that it predicts whether the X-ray uploaded has Pneumonia or not.<br>
•	To build an angular website that takes in the image as input and communicates with the model which is already built and displays the prediction.<br>
•	To deploy the model on some cloud platform so that the website can call the model API.<br>

<b>Features:</b><br>
•	A model that is trained to predict the detection of Pneumonia from the given Chest X-ray.<br>
•	A website that takes X-rays and displays the predicted results.<br>

<b>GIT Links:</b><br>
•	<b>Model:</b> https://github.com/ntihindukkipati/CS5590_Python_DL.git<br>
•	<b>Angular Site:</b> https://github.com/Nikhitha8563/Python_Pro_UI<br>
•	<b>Heroku:</b> https://calm-peak-20297.herokuapp.com/handle_form<br>

<b>Technologies Used:</b><br>
•	Python<br>
•	Angular<br>
•	Node<br>
•	Express<br>

<b>Python Concepts Used:</b><br>
•	From Keras<br>
o	Convolutional Neural Networks<br>
o	Dense<br>
o	MaxPooling<br>
o	Early Stopping<br>
o	Image Generator<br>

•	Flask<br>
o	Requests<br>
o	RenderTemplates<br>
o	Request<br>

•	OpenCV2<br>
o	ImRead<br>
o	ImShow<br>
o	ImResize<br>

<b>Remaining parts of the projects:</b><br>
•	Establishing a connection between web application and API.<br>
•	Decreasing the slug size for deployment in Heroku.<br>

Here we are showing the previous version(Version 1), the mistakes we have done, and the present version(Version 2) where we have corrected the mistakes and compiled a new model.<br>
<h3>Version - 1</h3><br>
DATASET:  <br>
We have used Kaggle’s data set for Image classification using chest x-ray<br>

<b>STEP 1: (Reading the data set and pushing into List)</b><br>
We are building our model in google COLAB so for this we have uploaded the image data set in to google COLAB.<br>

1. we have used glob in-order to retrieve the image data from google drive. (in order to get all images of the same pattern)<br>
<b>TRAINING DATA</b><br>
  

 
<b>TEST DATA</b><br>

 

 
<b>NOTE</b><br>
We have used cv2.imread to read the image data and we have also converted into 1 channel in-order to reduce complexity. We have resized the image to 150,150,1 shape.<br>  












<b>STEP 2:</b><br>
Converted the list into NumPy to convert the matrix form of 1 image to 1 dimension array.<br>
 
<b>STEP 3:</b><br>
Scaled the training data and test data by dividing each pixel value by 255.0 in order to reduce the complexity and to get better accuracy.<br>

 






<b>STEP 5:</b><br>
Built the model<br>

 


 

<b>NOTE:</b><br>
We have got an accuracy of 94% and a validation of 69%.  The loss is too high on both ends.<br>

<b>STEP 6:</b><br>
We have saved the model using pickle library.<br>
 





<b>STEP 7:</b><br>
We have used flask framework in-order to create an API.<br>
  











In-order to predict we need to convert the image format to feed into our model. So, for that we have used the same pre-processing technique in-order to convert received image.  <br>

 
<b>STEP 8:</b><br>

We have deployed this into HEROKU CLOUD in-order to make it a rest service so that it can be useful for us to use in our angular application.<br>
<b>LINK:</b><br>
<b>GET REQUEST:</b><br>
https://calm-peak-20297.herokuapp.com/  <br>
<b>POST REQUEST:</b><br>
https://calm-peak-20297.herokuapp.com/handle_form<br>

 

<b>CHALLENGES FACED:</b><br>
1. While deploying into Heroku we have a slug size issue because of the TensorFlow library. We have only free space of 500MB and only TensorFlow was taking 540MB and my model size was around 90MB. In order to solve this, we have used .slugignore file which will ignore the unwanted libraries and stop installing them but in our case, it didn’t work because the TensorFlow Complier size was itself 540MB. Finally, we have tried with the TensorFlow version 1.13 version which has less compiler size and it did solve our problem.<br>

<b>MISTAKES THAT WE HAVE LEARNED:</b><br>
1. Shuffle the data before feeding into model. In the first version, we haven’t shuffle the data which has made our model biased.<br>
2. We were not fully aware of the convolutional neural network.<br>
<h3>VERSION 2:</h3>

<b>STEP 1:</b><br>
Importing the libraries and importing the images from the google drive<br>

 

READING THE TEST DATA TRAIN DATA INTO LIST<br>

 

 

<b>STEP 2:</b><br>
Shuffling the data in order to conflict bias in our model. And we have pushed the list data into nd.array to feed into our model<br>

 

 
We have reshaped the image size to 50,50,3. We reduced the size in order to avoid a crash while running epochs.
<br>
<b>STEP 3:</b><br>
Covert the labels to categorical values and scale the images by dividing each pixel by 255.<br>

 

<b>STEP 4:</b><br>
BUILD THE MODEL<br>


 



<b>STEP 5:</b><br>
Used the call back function to reduce overfitting in the model. Here we are observing the for 5 epochs whether my validation loss in decreasing (1e-1=0.001).<br>

 

<b>STEP 6:</b><br>
 We have got an accuracy of 74% and val_acc of 62% and loss is too high which is leading in the wrong prediction.<br>

 

We have saved our model using pickle library.<br>









<b>STEP 7:</b><br>
We have used flask frame in order to create web UI

 


For feeding received image we need to convert that image into feedable format.<br>

 
 


