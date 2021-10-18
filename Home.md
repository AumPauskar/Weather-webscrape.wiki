# Welcome to the Weather-webscrape wiki!
A small project that uses the beautiful soup module for webscraping weather.com module and emails the recipient about the weather of the desired location by using the smtp module.

## Modules used
1. BeautifulSoup4
> pip install beautifulsoup4
2. HTML5LIB
> pip install html5lib
3. smtplib
> pip install secure-smtplib
4. OS
preinstalled

## Basic things to do
* Installation guides
Be sure to have a version of Python 3 as this program was built in python version 3.9.x, then be sure to install the above modules.

* Enviorment variable settings
If you want to ensure the security of your data then you can load in all your credentials in the system's environment variables. To do this first open the system's environment variable settings then make a new key and name it 'tmail' and in value you can store your preffered mail; also make another key as 'tpwd' and add your email password inside this key.

* Script settings
In order to make the program work the user has to edit the script a little bit, don't worry its not scary :D. The first change the user has to do is to decide whether him/her would like the environment or use the json script to put in the email adress and password. The environment method is shown above.
To use the json method open config.json and change 'mail-tag' value from True -to-> False. Then open mail_list.json and put in the necessary credentials under the sender key.

## Taking in the weather data 
To get the weather data open weather.com and then under the 10 day forecast copy the URL and paste the following URL into config.json under the key name 'weather-tag', any other link may result in error in the code or give incorrect information.

## Recipient list
The code has the ability to send the information to n number of recipients. To send the report to the recipients opwn mail_list.json and then under the receiver tag put in the name and email address of the recipient. To do it for multiple recipients copy and paste the snippet as many times as you want, just be sure that adding more names will take the program longer to finish its job.

## Slow performance
The code is built with many dependencies so it may take some time if you are having a slow internet connection or added a ton of recipients in the mail_list file.

## Error and troubleshooting
The following piece of code relies upon many dependencies in the form of json files, so if the json syntax is a bit wrong then the code may raise some red flags. Another error may be due to the web scraping part; as this uses bs4 insted of an API, so if the server updates their webpage then the code might not be able to recognize the valid information.
If you notice any uncatered issues then feel free to raise it on my GitHub repository.