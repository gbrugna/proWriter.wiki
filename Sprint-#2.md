# Team members #
* [Redi Vreto](https://github.com/EdmondDantes21) (mat 209068)
* [Saverio Morelli](https://github.com/Sav22999) (mat 201991)
* [Gabriele Brugnara](https://github.com/gbrugna) (mat 209252)

# Project idea #
The main objective is to create a web application that allows its users to practice their typing skills by writing down random bits of texts.

# Useful links #
* [Github repository](https://github.com/gbrugna/proWriter)
* [Heroku deployment](https://prowriteralpha.herokuapp.com/)
* [Apiary](https://prowriter.docs.apiary.io/)
* [OpenAPI generated documentation](https://prowriteralpha.herokuapp.com/api-docs)

# Goal #
The goal of the second sprint was to complete what was left behind for further sprints earlier on, namely to implement the social mechanisms, to actualize the login and signup, to realize the administrator's commands and UI and to thoroughly test the app.

# Sprint planning #
It was agreed by all the team members that that it was imperative to implement the login and signup mechanisms by the end of the sprint. Likewise priority was given to the adminstrator's commands, which allow the app to be usable in a real world scenario, seeing that it is the only figure which is allowed to add texts to the database. Once again a bit less concern was given to the social aspect which could alway be carried out later on. Last but not least, here's the link to our [sprint backlog](https://docs.google.com/spreadsheets/d/1CddF5SZSJtrc1MtB5AJpMzuPmfavttOnDiLQbLbHHo4/edit#gid=2146504362)

# Test cases #
Here's the link to our [testing table](https://docs.google.com/spreadsheets/d/1CddF5SZSJtrc1MtB5AJpMzuPmfavttOnDiLQbLbHHo4/edit?pli=1#gid=2146504362)

Alongside traditional testing, we adopted the human testing technique which actually ended up being our most useful bug finder method. Now, to mention everything that was found out thanks to it would be impossible becuase the list _is_ very long. Notwithstanding the extent of the list we would like to mention a most peculiar scenario: through extensive human testing of the writing side of the app some members noticed that the score, which the reader is reminded is a function of time and characters typed, felt oddly off. By checking the code we realized we had implemented the timer incorrectly, hence why it was yielding imprecise results. The thing to note here is that we would have never corrected this mistake via traditional testing, as the timer we would have used in the testing code would have been the same faulty one used in the app.

# Sprint review #
Since our skills as software developers and our knowledge of the used tools have greatly matured during the course of the developement of the web app, we managed to finish everything we had agreed on. Though some ideas were simplified a tiny bit as they were over ambitious given the time constraints, for instance, it was decided not to implement the jwt refresh mechanism for the time being.

The demo now feels responsive and it is very similar to what we had imagined it would look like at the beginning of the first sprint. 

# Product backlog refinement #
Some team members realized that the concept of _followers_ instead of _friends_ was better integrable with our idea, as a matter of fact users never interact with each other, they merely look at one another's stats which lead us to the conclusion that the only thing someone would want is to check and keep track of (via the following mechanism) some profiles. This made the web app easier to use, which is a non functional requirement of ours.

It was agreed to use cookies to deliver jwt tokens. The reason for this change is that we were not aware of the need of a mechanism to safely send tokens as we had not done the research at the start of the sprint.

# Sprint retrospective #
As previously mentioned, we managed to complete everything we had planned. Therefore the things that went well outweight the things that didn't. To mention a few, there was a solid distinction of labor and we were finding and correcting bugs quite often. We strenghtened our chemistry which allowed groups of us to work on the same task, we believe this is a good thing as it often lead up to the fusion of the good ideas of multiple people. Similarly to the first sprint however, the meetings were always longer than they were supposed to be. 

The agile methodology turned out to be more useful than ever in this second sprint. Since we had the core of the project already laid out, we could all work on little tasks comprehensively with less need for agreements with the other memebers.

For an hypothetical third sprint we would surely implement methods to allow admins to add other admins, to verify the email with a OTP, to refresh the jwt token, to reset the password in case it is forgotten, to invite friends via email and to create a tool that automatically generates texts by browsing random websites on the internet.

# Infrastructural diagram #
Here's the current structure of the project.
![Diagramma strutturale](https://user-images.githubusercontent.com/104623303/172340908-f660e685-d170-49f5-bf41-4c4be22900cc.png)

For the web service we used the express library of the Node.js environment.

To model the style of the user interface we used CSS.

To handle authorization we used the jwt library which in our project gets its token from the cookie that gest parsed using a cookie parser.

Bcrypt is used to hash and salt the passwords.

Last but not least Mongoose was adopted in order to be able to contact and make request to the MongoDB server.

# Conclusions #
To sum up, we are reasonably satisfied with the way our project turned out. Though as previously mentioned there are a great deal of useful things that could still be implemented.

We believe that our web app can and will be useful to those people who wish to better their typing skills and to keep track of their progress.
