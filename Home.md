# Evaluation  Survey  Delivery  and  Storage


## Screencast:
iOS Mobile App: [Link](https://github.com/pranaleejadhav/ProjectEvaluation/blob/master/iOSApp_Screencast.MP4?raw=true)

Android Mobile App: 

Web Application: 

## App Description:
The project can be used by Evaluators to evaluate the participating teams in events like poster presentation. The evaluation can be managed by Admin to perform functions like design survey questions, review final scores.

## Technologies used:
- Nodejs for Web Application and backend

- iOS Application: Swift v4.2

- Android

- MongoDB

- Amazon Web Services to deploy web api

## Important Links:
Web API code: [Link](https://github.com/pranaleejadhav/ProjectEvaluation/tree/master/WebAPI/API)

Web portal: [Link](http://ec2-18-216-57-132.us-east-2.compute.amazonaws.com:3000/admin)

iOS App: [Link](https://github.com/pranaleejadhav/ProjectEvaluation/tree/master/iOSApplication)

Android App: [Link](https://github.com/gauthambekal93/AMAD_PosterProjectEvaluationAppV2)

Postman Repo: [Link](https://github.com/pranaleejadhav/ProjectEvaluation/blob/master/Advanced%20MAD_FinalProject.postman_collection.json)

## App functionalities:
The evaluator will use the mobile app to login (using QR code), select a team (using QR code), submit evaluations, view score board, and view submitted evaluations. 
The Admin will use the web application to design the survey questions, manage evaluators and teams, and review the submitted evaluations.

## Features of the Mobile Application:
- Scan QR Code to sign in an Evaluator.
- After login, the evaluator will see a two list of teams: Evaluated and Non-Evaluated.
- To score a team, the evaluator has to select the corresponding team name from the list. He/ She can also select the team by scanning QR code of the team.
- To score a team, the evaluator has to answer all the questions. 
- The evaluator can also rescore a team. In this case, the latest evaluation will be considered.
- In the Score Board page, the evaluator can see list of teams sorted in descending order based on their average  score.
- To sign out from the app, the evaluator can simply click on logout button.

## Features of the Web Portal:

- Design the evaluation survey questions.
- Manage Evaluators
- Add Evaluators.
- See list of teams sorted in descending order based on their score.
- Review Submitted Evaluations.


## Features of the Web API:
- Login Api (/login): It is used to login the evaluator. It verifies the jwt token send in the authorization header of request. In response, it will send userid if verification is successful. 
- Teams Api (/teams): It is used to get complete list of teams. It also verifies the jwt token send in the authorization header of request. 
- Questions Api (/questions): It is used to get complete list of survey questions.
- Submit Score Api (/score): It is used to submit the evaluation score. It takes teamid, evaluatorid and scores as input parameters.
- All Scores Api (/allscores): It is used to get complete list of teams along with their scores. Teams are returned in descending order of their average scores.

## DB Schema:

## iOS Mobile App Screenshots:
[[images/1.PNG]]
[[images/2.PNG]]
[[images/3.PNG]]
[[images/4.PNG]]
[[images/5.PNG]]
[[images/6.PNG]]
[[images/Screenshot_20181212-012233.png]]

