# Introduction:
* Created a Web application which gives hourly weather humidity, temperature, wind speed, pressure details of cites using there Zip Code/City id.

# Objective:
* Create a web application using HTML, CSS, Angular and Bootstrap.

# Features:
* User can search by zip code or city id.
* User can view the details like humidity, temperature, wind speed, pressure etc.
* Validation of the input fields.

# Implementation:
1. Created an angular project in WebStorm IDE. By default, “app” component will be created.

 ![](https://github.com/Sbhavyarao/ASE-Lab2/blob/master/Images/Appcomponent.PNG?raw=true)

2)	Created input tags and binded them using “ngmodel”.In order to bind we imported “formModule”  in app.module.ts file.

 ![](https://github.com/Sbhavyarao/ASE-Lab2/blob/master/Images/inputtags.PNG?raw=true)

3)	Featched the data from from the open API (https://openweathermap.org/api) using httpClient

 ![](https://github.com/Sbhavyarao/ASE-Lab2/blob/master/Images/API_code.PNG?raw=true)

4)	Binded the result to a bootstrap table and added the necessary validations.

# Design:
1)	A container with input tags was shown by default.

 ![](https://github.com/Sbhavyarao/ASE-Lab2/blob/master/Images/home.PNG?raw=true)

 Here user can enter either Zip code or city id.

2)	When user enters anything in the Zip code input the other field will be disabled and vice versa.
(since the API accepts any one of them not both).

![](https://github.com/Sbhavyarao/ASE-Lab2/blob/master/Images/zipcode_input.PNG?raw=true)
 
3)	Added toaster validation to display errors.

	If user did not enter any value.
 ![](https://github.com/Sbhavyarao/ASE-Lab2/blob/master/Images/empty_input_error.PNG?raw=true)

	If user enters less/more digits for city id.
![](https://github.com/Sbhavyarao/ASE-Lab2/blob/master/Images/cityid_error.PNG?raw=true)
 

	If user enters less/more digits for Zip Code.
 
![](https://github.com/Sbhavyarao/ASE-Lab2/blob/master/Images/error1_zipcode.PNG?raw=true)

4)	After entering the details, a table will be displayed. Showed hourly weather details for 5 hrs.

 ![](https://github.com/Sbhavyarao/ASE-Lab2/blob/master/Images/table.PNG?raw=true)

5)	For page responsiveness we used bootstrap.
![](https://github.com/Sbhavyarao/ASE-Lab2/blob/master/Images/responsiveness.PNG?raw=true)
 

# References:
* https://www.google.com/search?q=weather+related+background+images&client=ms-android-motorola&prmd=inv&source=lnms&tbm=isch&sa=X&ved=2ahUKEwiDjpT9s6jkAhUEQKwKHelXA8AQ_AUoAXoECBAQAQ&biw=360&bih=511#imgrc=to8ll4b8I083qM:
* https://www.w3schools.com/
* https://openweathermap.org/api/hourly-forecast
* https://www.youtube.com/watch?v=0eWrpsCLMJQ&list=PLC3y8-rFHvwhBRAgFinJR8KHIrCdTkZcZ


# Conclusion:
* Got an idea about Angular, Bootstrap, WebStorm, npm, typescript and Github and a basic web application using Angular, html, css,  bootstrap was created.

