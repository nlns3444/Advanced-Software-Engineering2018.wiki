Member 1 Name: nukala lakshmi naga sai sandeep Class id: 20

Member 2 Name: sireesha pandala Class id: 4

Wiki link: https://github.com/SireeshaPandala/ASE-Lab-Assignments/wiki

ICP team ID: 6-2

The Summary of the ICP 3 is:

1.Create your own necessary keys (Edamam and IBM Watson text to speech API’s) to complete assignment

2.Makean application using *url-1 to display following info:Calories and Total Weight

3.and also use Watson Text to speech api using url-2 to speak out the searched keyword

Edamam API:
The Edamam Recipe Search and Diet API lets you integrate recipes and the faceted recipe also count the calories search into your websites or mobile applications. They search algorithm returns the most relevant recipes from the most popular and best recipes along with the calorie count from sources on the web.


![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp3/doccumentation/edaman%20api.png)

keys that i had created for the Edaman API

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp3/doccumentation/edaman%20keys.png)


IBM Watson Speech API's:
The IBM® Text to Speech service provides an API that uses IBM's speech-synthesis capabilities to synthesize text into natural-sounding speech in a variety of languages, dialects, and voices. The service supports at least one male or female voice, sometimes both, for each language.


![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp3/doccumentation/watson%20api.png)

keys and username that I had created for Watson API


![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp3/doccumentation/watson%20creds.png)

this is the html code that i had used to develop the front end for the mashup application

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp3/doccumentation/html.png)


this is the css code that i had used for styling the mashup application


https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp3/doccumentation/css.png

We've implemented this assignment in Angular JS as the code.Using the Edamam's API , we retrieved the number of calories by entering the amount of quantity of food.We get the details in number of calories and weight.

We make a couple of API requests using our created username and password, One request is to obtain the calories and weight of the entered quantity of food.And the other using the Watson's platform to convert the obtained result to speech.

this is how typically application looks like when opened

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp3/doccumentation/input%20box.png)

the following images show how the screen looks like when data is passed it shows results of the both apis

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp3/doccumentation/output.png)

this is how a window pops up when we press the play button and reads the text thatwe had entered in the text feild

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp3/doccumentation/audio%20clip.png)




References: https://www.ibm.com/watson/developercloud/text-to-speech/api/v1/+&cd=2&hl=en&ct=clnk&gl=us 
https://market.mashape.com/edamam/recipe-search-and-diet 
https://en.wikipedia.org/wiki/AngularJS 