# **WEB AND MOBILE PROGRAMMING**

## **Introduction:**

We have discussed about MongoDB, Express.js, NodeJS, and MEAN stack.

## **Software Required:**

Visual code studio

Github

## **Implementation:**

* First install MongoDB on my local system  and then modified the source code to implement the update and delete functionality of the book from the MongoDB database.

* We used the following commands to bring up the application.

npm install

npm run start

### **Source code:**

Then connected to Local or Cloud Db using the string. I choosed Cloud db where I connected to Cluster 0 with Db name: Library which I given the Db string name and password in app.js.

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP7/Documentation/1.PNG)

getBookDetails() function will be called from book-details to getBook() in service which will be hit in the form of api to database.

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP7/Documentation/2.PNG)

deleteBook() function will be called from book-edit which will be hit service in the form of api to database.

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP7/Documentation/3.PNG)

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP7/Documentation/5.PNG)

### **OUTPUT:**

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP7/Documentation/Output.PNG)

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP7/Documentation/Output3.PNG)

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP7/Documentation/Output2.PNG)

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP7/Documentation/4.PNG)

If we remove or update any particular book in database it will reflect the same in frontend application.



