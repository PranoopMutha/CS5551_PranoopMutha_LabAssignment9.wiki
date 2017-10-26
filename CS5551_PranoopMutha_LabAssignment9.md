
**Introduction:**

<p>The main functionality of this tutorial is to perform CRUD operation on Four square API by using the results of the output of FourSquare API to either update or delete. </p>

**MongoDB CRUD Operation**

<p>CRUD abbreviates as create, read, update, and delete.The core documentation of query and data manipulation.</p>

In this assignment, I have used the Four Square API. 

**Description:**

<p>This API has 2 search fields, one with the place and other with the type of food. So when the user tries to search the food type and location, it displays a top 5 picks for the combination. This data is populated into JSON data which will be passed to the MongoDB, which can be further used for CRUD operations. </p>

**Output Screenshots:**

<p>This is my home screen for web application HUNGRY SEARCH!! Here we can give the location and type of food which you are interested, then it will get a response which has the top 5 restaurants in that location. </p>
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment9/blob/master/Documentation/HomePage.PNG">

<p>Once the user enters the search query for his location and food item then the resulted restaurants near by will be fetched through a rest service call.Then the JSON object received as response will be saved as a collection in the mongo db to perform further operations .</p>
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment9/blob/master/Documentation/Foursquare%20API%20output.PNG">

<p>The out put populated for the search which is resulted from the rest service call of Four square API </p>
<img src="">

<p>User has an option to modify the response related restaurants names and can able to delete the restaurant from the DB. The web application allows to Update Venues and Delete Venues such that user can update a particular restaurant name and can also delete the particular data from the DB. After successfully updates and deletes an acknowledgment will be displayed on the screen</p>
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment9/blob/master/Documentation/show%20data.PNG">


<p>Below is the update operation on the particular given name for the restaurant /updation of the particular venue name in mongodb</p>
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment9/blob/master/Documentation/Update%20Venue.PNG">


Venue name updated in the Collection in Mongo db (Ronzio Happy Weekend Pizza from Ronzio Happy Pizza )
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment9/blob/master/Documentation/updated%20venue.png">

Below is the deleted operation,user can give the name to delete a particular venue from the Mongodb
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment9/blob/master/Documentation/dELETE%20VENUE.PNG">

Deletion of the particular venue from the collection- JSON object in the MongoDb
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment9/blob/master/Documentation/show%20data%202.PNG">


Click here for the Source Code Link: [Source Code](https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment9)

