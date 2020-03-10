






# CS5590 APS -Python Programming<br>
# LAB1<br>







<b>Dukkipati, Sri Sai Nithin Chowdary – 4</b> <br>
<b>Inakollu, Sri Naga Bhuvaneswari - 9</b> <br>
<b>Kolluri, Nikhitha – 12</b> <br>

## INTRODUCTION:<br>
In this lab we will go through some basics of python, use BeautifulSoup package for web scrapping, plotting patterns using some classification algorithms, applying tokenization, lemmatization and trigrams on some file, creating some multiple regression and evaluating the model using RMSE and R2 techniques. Cleaning all the dataset before its usage.
<br>
## OBJECTIVES:<br>
<b>Some objectives of this lab are:</b><br>
•	Basics of python such as performing some operations on subsets, concatenating two dictionaries and some operations on it.<br>
•	Airline Booking Reservation System which takes in the details of customer, his preferences and then display the available airlines from which the customer can select source, destination, the type of airlines he wish to fly in, the class (business or economy) and number of bags he wish to check-in . The system should display the fare for the ticket and prints the ticket. The system should display all the details of the employee that is booking the ticket.<br>
•	Use the BeautifulSoup package and from the school catalogue site get all the course names and their description.<br>
•	Take a dataset which will have both numeric and non-numeric data, perform data analysis on the chosen dataset and plot patterns. Before plotting patterns remove all the null values from the data set, remove all the features which are unrelated to the target class and all the categorical features should be encoded. Report the classification of the data set based on some classification algorithms such as Naïve Bayes, SVM and KNN.<br>
•	Choose any dataset you wish and them perform K-means on that and then visualize the data using matplotlib or seaborn. Select the best K by applying elbow method, evaluate the silhouette score. Before evaluating the score, clean the data set with EDA.<br>
•	Take an input file which has few sentences and apply tokenization, lemmatization, trigrams, most repeated trigrams, extract few sentences and concatenate them and print the result.
•	Choose a data set of your choice, create multiple regression. Use RMSE and R2 to evaluate the model, display the improved results after EDA. <br> 

## APPROACHES/METHODS:<br>
<b>1.	Return all possible subsets for a given collection of integers without including the null subset.</b><br>
&nbsp;a.	First we will be accepting the length of the integers from the user.<br>
&nbsp;b.	Then we will ask them to input the integers for the set using a for loop and append all these integers to a list.<br>
&nbsp;c.	Then using itertools.combinations we will get all the subsets.<br>
&nbsp;d.	If you apply set on this combinations we can eliminate the duplicates.<br>
&nbsp;e.	We use a loop to get all the subsets of a given set.<br>
![1](https://user-images.githubusercontent.com/54405951/76351628-c7f05e00-62db-11ea-9c5a-8b6dc453fd1b.png)

 
<b>2.	Concatenate two dictionaries and sort them based on the values.</b><br>
&nbsp;a.	First declare and define two dictionaries.<br>
&nbsp;b.	Merge the dictionaries using the update method.<br>
&nbsp;c.	Sorting the merged dictionary by using sorted method which takes lambda function and sorts based on the value field.<br>
&nbsp;d.	We use a for loop to print all the key value pairs in sorted order.<br>
 
![2](https://user-images.githubusercontent.com/54405951/76351627-c7f05e00-62db-11ea-906a-9c67c17a975c.png)

<b>3.	Airline Booking Reservation System</b><br>
&nbsp;a.	First we have taken a flight class which will take some inputs from user, like source, destination, airlines, class and will generate the flight number. It also has a method that displays the details.<br>
&nbsp;b.	Employee class will display all the details of the employee. It uses the concept of inheritance and overrides the printing method of the Flight class.<br>
&nbsp;c.	Passenger class will take all the details of the passenger.<br>
&nbsp;d.	Baggage class would take the number of check-in bags from the passenger and calculate the baggage fare.<br>
&nbsp;e.	TicketCost class takes the inputs from all the classes and would calculate the fare of the ticket. A method in TicketCost would display all the ticket details.<br>
 
![3](https://user-images.githubusercontent.com/54405951/76351626-c7f05e00-62db-11ea-97a1-b892ac6e0ed8.JPG)
![4](https://user-images.githubusercontent.com/54405951/76351623-c757c780-62db-11ea-919f-9690a067887d.JPG)
![5](https://user-images.githubusercontent.com/54405951/76351622-c757c780-62db-11ea-9969-56dd82bdcd97.JPG)
 ![6](https://user-images.githubusercontent.com/54405951/76351620-c757c780-62db-11ea-9a0f-1589af66b245.JPG)

 
 
<b>4.	WebScrapping using BeautifulSoup package</b><br>
&nbsp;a.	First we would get the html of the given URL using BS4 package<br>
&nbsp;b.	Then convert all the html into plain text.<br>
&nbsp;c.	We find all the div tags with class=’courseblock’.<br>
&nbsp;d.	We then run a loop to get all the course names and course descriptions.<br>
&nbsp;e.	We then get the text only without the tags using the text option.<br>
&nbsp;f.	Finally we display the result. <br>
![7](https://user-images.githubusercontent.com/54405951/76351632-c888f480-62db-11ea-94aa-56708c85e90a.png)

![8](https://user-images.githubusercontent.com/54405951/76351630-c888f480-62db-11ea-8112-257e57bb3cbc.JPG)
![9](https://user-images.githubusercontent.com/54405951/76351629-c888f480-62db-11ea-9787-efb8e2e9db63.JPG)
 
 
 

<b>5. SVM, KNN, Naïve Bayes classifier</b><br>
    <b>5a.</b><br>
     &nbsp;a. Took the data glass_type.cvs file which consists of both numeric and non-numberic data<br>
     &nbsp;b. Used label label encoder to change non numeric data to numeric one<br>
     &nbsp;c. Used fillna to d=fill all the null values with mean data(adding noise)<br>
     &nbsp;d. Used spilt function for splitting the data into test and training data<br>
      
 ![Screenshot (507)](https://user-images.githubusercontent.com/54405951/76352869-c2941300-62dd-11ea-9948-ac0b5dca762c.png)
![Screenshot (508)](https://user-images.githubusercontent.com/54405951/76352871-c32ca980-62dd-11ea-858b-44d2d2a999f3.png)


<b>5b.</b><br>
     &nbsp;e.  Called the class svm, gaussianNb, KNeihborsClassifier.<br> 
    &nbsp; f. Fitted the model with training data<br>
     &nbsp;g.  Predicted the accuracy with score function with test data
<br>
![Screenshot (509)](https://user-images.githubusercontent.com/54405951/76352873-c32ca980-62dd-11ea-8ea9-b9b5f818bf65.png)

<b>We got more accuracy with KNN where k=3</b>
 <br>

<b>6. K-means<br> 
6a.</b><br>
   &nbsp;a. Used cc.csv data set <br>
   &nbsp;b. Visualized data using bar graph with seaborn library<br>
   &nbsp;c. Extracted columns that are required<br>
   &nbsp;d. Cleaned the data, used fillna to fill all null values(fitting noise data)<br>
   &nbsp;e. Used StandardSCaler function for converting the data into numeric form<br>
   &nbsp;f.  Used  datafram method to convert the data again back to dataframe<br>
   &nbsp;g. Used KMeans clustering function to get best k value<br>
 
 
![Screenshot (510)](https://user-images.githubusercontent.com/54405951/76352874-c32ca980-62dd-11ea-96b3-f3dcfc642e27.png)
![Screenshot (511)](https://user-images.githubusercontent.com/54405951/76352875-c3c54000-62dd-11ea-9038-082b9cad2df6.png)
![Screenshot (512)](https://user-images.githubusercontent.com/54405951/76352877-c3c54000-62dd-11ea-9b6a-a6bb31101577.png)


 

 <b> 6b.</b><br>
   &nbsp;h. plotted an elbow graph for visualizing the elbow where k lies<br> 
   &nbsp;i. Fitted a Knn model with the best k value ( which is n=3) <br>
   &nbsp;j. finally calculated the silhouette score<br>
 


![Screenshot (513)](https://user-images.githubusercontent.com/54405951/76352878-c3c54000-62dd-11ea-9fbb-8e0814a31fd4.png)


<b>7Ans.<br>
 7a,b    </b><br>	
        &nbsp;a. Read the given file nlp_input.txt with encoding UTF-8<br>
	&nbsp;b. Used nltk library<br>
	&nbsp;c. Used word_tokenize function for tokenizing each word<br>
	&nbsp;d. Used lemmatize function to apply lemmatization on each word<br>
 
 ![Screenshot (514)](https://user-images.githubusercontent.com/54405951/76352880-c45dd680-62dd-11ea-840f-718ed69c14ec.png)
![Screenshot (515)](https://user-images.githubusercontent.com/54405951/76352881-c45dd680-62dd-11ea-81be-543d543480e4.png)



<b>7c.</b><br>
         &nbsp;e. Used ngram fuction for n=3 to get all trigrams<br>
	&nbsp;f. Used FreqDist() class to find the all trigrams frequency<br>
 ![Screenshot (516)](https://user-images.githubusercontent.com/54405951/76352882-c45dd680-62dd-11ea-9eda-67978bc05c0e.png)

<b>7d.</b><br>
        &nbsp;g. Used most_common(10) function for extracting the top 10 trigrams based on their   frequency 
 <br>
![Screenshot (517)](https://user-images.githubusercontent.com/54405951/76352884-c45dd680-62dd-11ea-8f9c-fafdecdce6bf.png)

<b>7e,f,g,h .</b><br>
	&nbsp;h. Used sent_tokenize to get each sentence<br>
	&nbsp;i. Iterated  sentence with trigrams  to get sentence with most trigrams with most frequency<br>

![Screenshot (518)](https://user-images.githubusercontent.com/54405951/76352864-c1fb7c80-62dd-11ea-845d-242f2472abd8.png)


 
 

<b>8. Multiple Regression (Calculating RMSE, and R2)</b><br>
 	&nbsp;a. Used winequality-red.csv file<br>
	&nbsp;b. Dropped predicting quality from training data<br>
	&nbsp;c. Used LinearRegression class to for fitting the model<br>
	&nbsp;d. Calculated the RMSE score and R^2 score (before cleaning the data)<br>
	&nbsp;e. Cleaned the data and filled all the null values with value<br>
	&nbsp;f. Used fillna to fill all null values with mean value(adding noise)<br>
	&nbsp;g. Fitted the model again with cleaned data<br>
	&nbsp;h. calculated the RMSE and R^2 score (After cleaning data)<br>
![Screenshot (519)](https://user-images.githubusercontent.com/54405951/76352865-c2941300-62dd-11ea-8e5d-f5a7a0f33e05.png)
![Screenshot (520)](https://user-images.githubusercontent.com/54405951/76352866-c2941300-62dd-11ea-8c8a-6c7aaadfaf50.png)
![Screenshot (521)](https://user-images.githubusercontent.com/54405951/76352868-c2941300-62dd-11ea-91e8-1193db0a9576.png)

<b>Note:<br>
Before cleaning the data</b><br> 
RMSE : 0.42<br>
 R^2 score: 0.35<br>
<b>After Cleaning the data</b><br>
RMSE : 0.42<br>
 R^2 score: 0.36<br>
 
 
 


## DATASETS USED:<br>
•	Glass_type.csv<br> 
•	Cc.csv<br>
•	Winequality-red.csv<br>
## EVALUATION & DISCUSSION:<br>
1.	A set of integers were taken and all the possible subsets without the empty set were printed.<br>
2.	Two dictionaries were taken and concatenation and sorting were applied to the merged dictionary.<br>
3.	Airline Booking Reservation System was build using the concepts of class, inheritance and method overriding.<br>
4.	By using the BeautifulSoup, webscrapping was performed, all the course names and their descriptions were displayed.<br>
5.	Take random data set, clean data, split the data, fit and evaluate the accuracy for each of three classifiers (KNN, Naive Bayes, SVM).<br>
6.	Take random data set, clean the data, use kmeans function for iterating through all values and get best k value, plot a graph to find elbow, fit model with best k value, and calculate the silhouette score<br>
7.	Take the given text file, use the in-build functions to tokenize the data, lemmatize, Find all trigrams using ngrams function where n=3,  freqDest() to get frequency, most_common(10) to get top ten trigrams and sentence tokenize to tokenize each sentence and get sentence with words with more frequency of trigrams.<br>
8.	Take the random dataset clean the data, remove predicting column from training data set, fit the model, calculate the RMSE, R^2 score, and find the score without cleaning the data.<br>
<b>CONCLUSION:</b><br>
	All the programs were successfully executed according to the objectives specified and have met the evaluation criteria.<br>
