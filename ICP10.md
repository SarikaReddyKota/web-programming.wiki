# **WEB AND MOBILE PROGRAMMING:**

## **Introduction:**

This lesson helped in understanding some important aspects of android such as fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async Task Class and some Java elements along with usage of List View.

## **Software Required:**

Android studio

Github

## **Implementation:**

Earthquake Info App: Create a mobile application with the following requirements.

1.The main activity should be a list of earthquakes with information

2.On clicking any item Earthquake, the user mustbe directed to the webpage of USGS which contains further information about the earthquake in the web browser.

3.Follow all the three TODO instructions in the QueryUtils.javafile and two more TODO instructions in the EarthquakeActivity.javafile and AndroidManifest.xml to complete the functionality.

**API Used**: https://earthquake.usgs.gov/fdsnws/event/1/

### **QueryUtils.java**

1.Created the URL GET Request.

2.Open the connection and stored the data in stringBuilder later converted into string and stored in json Response.

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP10/Documentation/1.PNG)

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP10/Documentation/2.PNG)

3.Parsing the json string

Fetched the values of mag,time,place and url

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP10/Documentation/3.PNG)

**EarthquakeActivity.java**

API URL to fetch the request from USGS

Create a new intent to view the earthquake API using ActionView

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP10/Documentation/4.PNG)

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP10/Documentation/5.PNG)

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP10/Documentation/6.PNG)

**Earthquake_list_item.xml:**

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP10/Documentation/7.PNG)

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP10/Documentation/8.PNG)

### **Output:**

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP10/Documentation/Output1.1.PNG)

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP10/Documentation/Output1.PNG)

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP10/Documentation/Output2.PNG)


