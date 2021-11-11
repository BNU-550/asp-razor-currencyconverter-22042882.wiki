# ASP.NET Web Applications
Logbook 1 (Unit 2)


## Task 1 (4 marks)

Create a simple Razor Pages script which lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough. 

Make sure that your form can only accept a valid email address, and displays a suitable error message if no name
is entered. 

https://github.com/BNU-550/asp-razor-currencyconverter-22042882/tree/master/name_input/Pages  

![Name and email entered in their appropriate boxes](https://github.com/BNU-550/asp-razor-currencyconverter-22042882/blob/master/name_input/Pages/name%20and%20email.png)

![The system accepting the name and registering it](https://github.com/BNU-550/asp-razor-currencyconverter-22042882/blob/master/name_input/Pages/name%20accept.png)

![The system failing because an invalid email was entered](https://github.com/BNU-550/asp-razor-currencyconverter-22042882/blob/master/name_input/Pages/email%20fail.png)

## Task 2 (4 marks)

Implement a simple currency convertor script using Razor Pages.  You may hard-code the exchange rate into the script. 

https://github.com/BNU-550/asp-razor-currencyconverter-22042882/tree/master/currency_converter

![The entire page](https://github.com/BNU-550/asp-razor-currencyconverter-22042882/blob/master/currency_converter/Pages/mainpage.png)

![The drop down menu working](https://github.com/BNU-550/asp-razor-currencyconverter-22042882/blob/master/currency_converter/Pages/dropdown.png)

![Pounds being converted to Euros](https://github.com/BNU-550/asp-razor-currencyconverter-22042882/blob/master/currency_converter/Pages/poundtoeuro.png)

![Euros being converted to Pounds](https://github.com/BNU-550/asp-razor-currencyconverter-22042882/blob/master/currency_converter/Pages/eurotopound.png)

## Question 3 (2 markS)

Explain the difference between client-side code and server-side code.

The server side code is where the source code and the data itself is stored.
Whereas, the client side code is that the clients and users can see on the actual web browser itself.

## Question 4 (2 marks)
What is the purpose of a database in a web application?

It is beneficial for a web application to have a database because it makes it a lot easier to search through all of the data that you have collected and easily filter it all down to easily find the information that you or the client wants.

## Question 5 (4 marks)
Discuss the differences and similarities between ASP.NET Web Forms and ASP.NET Core Razor pages and explain why Razor Pages is more appropriate for modern web application development compared to Web Forms (Include at least 2 references and write at least 200 words)

ASP.NET web forms and ASP.NET core razor pages are similar in the type of syntax that they use however they are still very different.(Watson,M,2017) For example, with ASP.NET web forms you have to show when you want to start writing the code for your server with ‘<%’ and when you’re done writing the code for your server you need to close it again with ‘%>’. However, compared to ASP.NET core razor pages that is a bit awkward. With core razor pages to start writing the code for your server you just have to use an @ symbol and then as soon as you’re done with the code for the server and start writing a server tag with the < symbol it automatically knows that you’re done and so you do not have to tell it.(Gu,S,2010) Another advantage for the core razor pages compared to the web forms is that the razor pages’ files are a lot more organised and not just all over the place which is a lot more helpful when all of your files on are on the side and being able to find the one that you need quickly so you can get on with the actual coding is a lot better.(Watson,M,2017)

References:

Stackify ASP.NET Razor Pages vs MVC: How Do Razor Pages Fit in Your Toolbox?

https://stackify.com/asp-net-razor-pages-vs-mvc/

Stack overflow Asp.Net Webforms Vs Asp.Net WebSite (Razor) Vs Asp.Net MVC

https://stackoverflow.com/questions/11380607/asp-net-webforms-vs-asp-net-websiterazor-vs-asp-net-mvc