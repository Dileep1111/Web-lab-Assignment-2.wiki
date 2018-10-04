#                      WEB-MOBILE-COMPUTING LAB ASSIGNMENT-2**




###                                                                        By,
### 								  Team ID – 8,
### 						     Dileep Kumar (cls Id- 8),
### 						        Herbert (cls Id - 31).



**GITHUB LINK:** “https://github.com/Dileep1111/Web-lab-Assignment-2/tree/master/Source”
**You Tube LINK:** i)tic-tac-toe:  https://youtu.be/4wrVFrcSO3U
		     ii) youtube Api:  https://youtu.be/jWAmCviL_Tw

**Overview:**
There are two use cases in this lab assignment.
1) Develop a Tic-Tac-Toe game with Angular JS.
2) Youtube search page which shows the related videos for the search keyword using the youtube API.

Part 1.
* Creating a tic-tac-toe game using Angular JS.
* The web page look like this below image.

![fig1](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/TIC-TAC-TOE/ScreenShots/tic1.png?raw=true)


![fig2](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/TIC-TAC-TOE/ScreenShots/tic2.png?raw=true)



* Webpage when any one player wins.

![fig3](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/TIC-TAC-TOE/ScreenShots/tic3.png?raw=true)


* Code:
* HTML code:
* Created a HTML page with title Tut.

![fig4](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/TIC-TAC-TOE/ScreenShots/ticCodeHtml.png?raw=true)


CSS Code:

![fig5](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/TIC-TAC-TOE/ScreenShots/ticCodeCss.png?raw=true)


* Angular Js code.
* Creating a tic-tac-toe board in this code snippet and also Creating a function to reset the board, which means making the board empty again after calling this function.

![fig6](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/TIC-TAC-TOE/ScreenShots/ticjs1.png?raw=true)



* In this code snippet, we created functions to check the symbols in the board match in each row, each column and also checks both the diagonals. 

![fig7](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/TIC-TAC-TOE/ScreenShots/ticjs2.png?raw=true)


![fig 8](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/TIC-TAC-TOE/ScreenShots/ticjs3.png?raw=true)


* Here, we created functions like “setWinner”, which sets the winner. The other functions we created here is the functions which marks the winning row.



![fig 9](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/TIC-TAC-TOE/ScreenShots/ticjs4.png?raw=true)

![fig 10](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/TIC-TAC-TOE/ScreenShots/ticjs5.png?raw=true)

![fig 11](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/TIC-TAC-TOE/ScreenShots/ticjs6.png?raw=true)


**Part 2:**
* In this use case we use the youtube API to get the search results of the text keyword searched in the search bar. 


* The Home page for our website is below.


![fig 12](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/Youtube-API/ScreenShots/youtube1.png?raw=true)

![fig 13](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/Youtube-API/ScreenShots/ytube2.png?raw=true)


The search results for the keyword “Hello” is below
![fig 14](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/Youtube-API/ScreenShots/ytube3.png?raw=true)


* The below screenshot shows the page is responsive to the window size. Below is the mobile window size.

![fig 15](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/Youtube-API/ScreenShots/ytube4.png?raw=true)


* Code for HTML is,

![fig 16](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/Youtube-API/ScreenShots/ytubeHtml.png?raw=true)



* In this code we are creating a div element for adjusting the video size in the page.

![fig 17](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/Youtube-API/ScreenShots/YtubeHTML2.png?raw=true)

* Code for CSS is,

![fig 18](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/Youtube-API/ScreenShots/ytubeCss.png?raw=true)


* Code for JavaScript is,

![fig 19](https://github.com/Dileep1111/Web-lab-Assignment-2/blob/master/Source/Youtube-API/ScreenShots/ytubeJS.png?raw=true)



* In this java script we first created a function’s like “tplawesome”, “resetVideoHeight”.
* In the function we initialize the variables like “maxResults” maximum number of videos which display in the page are “7”.
* The command “gapi.client.youtube.search.list” is to send or prepare the request.
* Command “req.execute(function(response))” executes the request .
* The title and video Id from the js file sent to the html file, there HTML uses our youtube API id.
* The function “resetVideoHeight” resets the video size in the web page when search results are displayed.
* In the function “initialize()” we are giving our youtube API key which loads the data from there.
