
# PNEUMONIA DETECTION THROUGH X-RAY

# PYTHON PROJECT
 ## FINAL REPORT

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
•	<b>Model_v3_final</b> : https://github.com/ntihindukkipati/CS5590_Python_DL.git<br>
•	<b>Heroku: final project</b> https://damp-inlet-85753.herokuapp.com/<br>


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
  
![1](https://user-images.githubusercontent.com/54405951/80324439-73a32e00-87f6-11ea-9878-c3b3163f1ebc.PNG)

 
<b>TEST DATA</b><br>
![2](https://user-images.githubusercontent.com/54405951/80324440-730a9780-87f6-11ea-98fc-510a5ec5005b.PNG)


 
<b>NOTE</b><br>
We have used cv2.imread to read the image data and we have also converted into 1 channel in-order to reduce complexity. We have resized the image to 150,150,1 shape.<br>  












<b>STEP 2:</b><br>
Converted the list into NumPy to convert the matrix form of 1 image to 1 dimension array.<br>
 ![3](https://user-images.githubusercontent.com/54405951/80324441-743bc480-87f6-11ea-9ff8-69445e5e1dc6.PNG)

<b>STEP 3:</b><br>
Scaled the training data and test data by dividing each pixel value by 255.0 in order to reduce the complexity and to get better accuracy.<br>

![4](https://user-images.githubusercontent.com/54405951/80324442-743bc480-87f6-11ea-9de8-83a95ad9ea9d.PNG)
 






<b>STEP 5:</b><br>
Built the model<br>
![5](https://user-images.githubusercontent.com/54405951/80324444-743bc480-87f6-11ea-89c6-3ea552de8626.PNG)

 


 

<b>NOTE:</b><br>
We have got an accuracy of 94% and a validation of 69%.  The loss is too high on both ends.<br>

<b>STEP 6:</b><br>
We have saved the model using pickle library.<br>
 

![6](https://user-images.githubusercontent.com/54405951/80324445-743bc480-87f6-11ea-815a-beffc22f893d.PNG)




<b>STEP 7:</b><br>
We have used flask framework in-order to create an API.<br>
  ![7](https://user-images.githubusercontent.com/54405951/80324446-743bc480-87f6-11ea-983d-feb455d93d33.PNG)












In-order to predict we need to convert the image format to feed into our model. So, for that, we have used the same pre-processing technique in-order to convert the received images.  <br>
![8](https://user-images.githubusercontent.com/54405951/80324447-74d45b00-87f6-11ea-877f-6e5b8c87dcf4.PNG)

 
<b>STEP 8:</b><br>

We have deployed this into HEROKU CLOUD in-order to make it a rest service so that it can be useful for us to use in our angular application.<br>
<b>LINK:</b><br>
<b>GET REQUEST:</b><br>
https://calm-peak-20297.herokuapp.com/  <br>
<b>POST REQUEST:</b><br>
https://calm-peak-20297.herokuapp.com/handle_form<br>
![9](https://user-images.githubusercontent.com/54405951/80324448-74d45b00-87f6-11ea-852e-607c5c0fa84a.PNG)

 

<b>CHALLENGES FACED:</b><br>
1. While deploying into Heroku we have a slug size issue because of the TensorFlow library. We have only free space of 500MB and only TensorFlow was taking 540MB and my model size was around 90MB. In order to solve this, we have used .slugignore file which will ignore the unwanted libraries and stop installing them but in our case, it didn’t work because the TensorFlow Complier size was itself 540MB. Finally, we have tried with the TensorFlow version 1.13 version which has less compiler size and it did solve our problem.<br>

<b>MISTAKES THAT WE HAVE LEARNED:</b><br>
1. Shuffle the data before feeding into the model. In the first version, we haven’t shuffle the data which has made our model biased.<br>
2. We were not fully aware of the convolutional neural network.<br>
<h3>VERSION 2:</h3>

<b>STEP 1:</b><br>
Importing the libraries and importing the images from the google drive<br>

![10](https://user-images.githubusercontent.com/54405951/80324449-74d45b00-87f6-11ea-969a-9d543e7cafe9.PNG)
![11](https://user-images.githubusercontent.com/54405951/80324450-74d45b00-87f6-11ea-9fa7-a7cb0ddbd99e.PNG)
 



 

 

<b>STEP 2:</b><br>
Shuffling the data in order to conflict bias in our model. And we have pushed the list data into nd.array to feed into our model<br>

 ![12](https://user-images.githubusercontent.com/54405951/80324451-756cf180-87f6-11ea-852d-912d47fc751a.PNG)


 
We have reshaped the image size to 50,50,3. We reduced the size in order to avoid a crash while running epochs.
<br>
<b>STEP 3:</b><br>
Covert the labels to categorical values and scale the images by dividing each pixel by 255.<br>
![13](https://user-images.githubusercontent.com/54405951/80324452-756cf180-87f6-11ea-92e6-bff4f419e6fb.PNG)

 

<b>STEP 4:</b><br>
BUILD THE MODEL<br>

![14](https://user-images.githubusercontent.com/54405951/80324453-756cf180-87f6-11ea-867a-786ea30aea2e.PNG)

 



<b>STEP 5:</b><br>
Used the call back function to reduce overfitting in the model. Here we are observing the for 5 epochs whether my validation loss in decreasing (1e-1=0.001).<br>

 ![15](https://user-images.githubusercontent.com/54405951/80324454-756cf180-87f6-11ea-95f7-1bbbcd86c85b.PNG)


<b>STEP 6:</b><br>
 We have got an accuracy of 74% and val_acc of 62% and loss is too high which is leading in the wrong prediction.<br>

 ![16](https://user-images.githubusercontent.com/54405951/80324455-756cf180-87f6-11ea-89c3-7a8434b3cc9a.PNG)


We have saved our model using pickle library.<br>









<b>STEP 7:</b><br>
We have used flask frame in order to create web UI

 ![17](https://user-images.githubusercontent.com/54405951/80324456-76058800-87f6-11ea-8350-8835f4643c35.PNG)



For feeding received image we need to convert that image into feedable format.<br>
![18](https://user-images.githubusercontent.com/54405951/80324457-76058800-87f6-11ea-926c-54c1576e4352.PNG)
![19](https://user-images.githubusercontent.com/54405951/80324458-76058800-87f6-11ea-860b-9451422a7cf1.PNG)
![20](https://user-images.githubusercontent.com/54405951/80324459-76058800-87f6-11ea-8252-ef116d6e21ca.PNG)
![21](https://user-images.githubusercontent.com/54405951/80324460-769e1e80-87f6-11ea-887d-83a66c4b11e2.PNG)
![22](https://user-images.githubusercontent.com/54405951/80324462-769e1e80-87f6-11ea-9f29-f7a0506dcfdb.PNG)
![23](https://user-images.githubusercontent.com/54405951/80324463-769e1e80-87f6-11ea-82e0-2a59512e1214.PNG)
![24](https://user-images.githubusercontent.com/54405951/80324464-769e1e80-87f6-11ea-9db8-fc413714b666.PNG)
![25](https://user-images.githubusercontent.com/54405951/80324465-769e1e80-87f6-11ea-84ea-90924e3aa97f.PNG)
![26](https://user-images.githubusercontent.com/54405951/80324467-7736b500-87f6-11ea-9358-a9dbb1fda93b.PNG)
![27](https://user-images.githubusercontent.com/54405951/81463865-874d7d80-9182-11ea-9ded-df73a6b8787e.PNG)
![28](https://user-images.githubusercontent.com/54405951/81463866-874d7d80-9182-11ea-9509-9c943ea5e847.PNG)
![29](https://user-images.githubusercontent.com/54405951/81463867-874d7d80-9182-11ea-9c28-91144cd8a670.PNG)
![30](https://user-images.githubusercontent.com/54405951/81463868-87e61400-9182-11ea-9ae4-46f0ecac1f02.PNG)
![31](https://user-images.githubusercontent.com/54405951/81463869-87e61400-9182-11ea-8964-44950b6c2c5e.PNG)
![32](https://user-images.githubusercontent.com/54405951/81463870-87e61400-9182-11ea-9273-d2ed495a80be.PNG)
![33](https://user-images.githubusercontent.com/54405951/81463871-87e61400-9182-11ea-87cb-f6fc78fa0f85.PNG)
![34](https://user-images.githubusercontent.com/54405951/81463872-887eaa80-9182-11ea-900a-d5aa77e5a9ff.PNG)
![35](https://user-images.githubusercontent.com/54405951/81463873-887eaa80-9182-11ea-910e-e068b10b867a.PNG)
![36](https://user-images.githubusercontent.com/54405951/81463874-887eaa80-9182-11ea-8836-6ecf0b6fb6ad.PNG)
![37](https://user-images.githubusercontent.com/54405951/81463875-887eaa80-9182-11ea-864c-09bb5196f204.PNG)
![38](https://user-images.githubusercontent.com/54405951/81463876-89174100-9182-11ea-8a93-db72259a5e3f.PNG)
![39](https://user-images.githubusercontent.com/54405951/81463877-89174100-9182-11ea-8176-d4485e89a234.PNG)
![40](https://user-images.githubusercontent.com/54405951/81463878-89174100-9182-11ea-8b2d-25940a66313e.PNG)
![41](https://user-images.githubusercontent.com/54405951/81463879-89174100-9182-11ea-8220-02b99d964c71.PNG)



 
 


