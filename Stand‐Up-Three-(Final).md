## The Current Design (since Stand-Up Two)
A multi-user and location-specific experience for UQ students on campus to educate themselves on phishing. An application that gamifies and socializes phishing scams to raise awareness and educate students on phishing attempts so that they can individually and effectively identify phishing scams.

## Prototype 2 process

<img width="800" alt="image" src="https://github.com/UQdeco3500/GonePhishing/assets/88116501/1a7dbcb0-bcd4-4028-b77b-dc2d5b911bd2">

Link to figma prototype 2 [here](https://www.figma.com/file/zTNVmJkiFgMGuKVbmSluZn/How-to-Catch-a-Phish-(updated)?type=design&node-id=2-296&mode=design&t=PJxl5Lj2URZYrY93-0)

Following the feedback received from the user testing done for Stand-Up Two, it was clear that a lot of users struggled mainly with navigating the site with the hamburger menu design, as well as the 'Sending a Phish' function of the concept. As a result, for Stand-Up Three, a new and improved iteration to the prototype's design was developed that was adjusted based on these comments.

### What was changed?

Firstly, the hamburger menu design of the site was changed to a bottom icon navigation bar. This fixed bar clearly visualised all of the different pages of the site by default which allowed for convenient navigation to different sections of the site with one click of each icon rather than having to firstly open a hamburger menu drop-down to see what pages exist first. Secondly, the whole Social and Mobility of the site was enhanced. This was done by adding a location-specific function through implementing the 'Phishing Pond' feature to the concept. These virtual ponds accessible at various, physical locations on the UQ St. Lucia campus allowed for both social and mobility experiences as users would have to physically go to the pond locations on campus where they could 'Phish' other users' phishes that they had released in the specific pond, or 'Get Phished' by their phishes if failing to identify if the phish they have caught is real or fake.

Following these changes made to the final iteration of the prototype, in the next user test, these feature were preferred as well, and the overall usability of the system had improved.

## Usability Testing

Usability testing was conducted in order to evaluate the solution and explore the different possibilities within the problem area defined. The team conducted several Think-Aloud protocol and supplementary follow-up interviews to gain qualitative insights into the users experiences that could not be reached from the Think-Alouds alone. Additionally, usability tests were conducted using the System Usability Scale (SUS) to evaluate overall user experience in a quantitative manner. This usability test included 8 tasks that covered the core functionality of the interface for the participants to complete. 

<img width="800" alt="image" src="https://github.com/UQdeco3500/GonePhishing/assets/88116501/c010a2a5-5898-4621-97c9-48b05594da59">

Link to usability testing can be found [here](https://onedrive.live.com/edit.aspx?resid=730A01F5ABD01DA0!47087&cid=730a01f5abd01da0&authkey=!ACmB2pc7x4-lQZg&CT=1697589323867&OR=ItemsView). Note that this shows both Prototype 1 and Prototype 2 Usability Testing.

Reflecting on the usability testing for prototype 2, there was a clear improvement of overall SUS scores. The UI had an average score of 'good' and most tasks were completed by the users. The bottom navigation bar became a main factor for this improvement as it allowed for a greater visibility of system status. The 'pond' pages were clearer but users did tend to not completely understand the overall application in terms of the individual learning and the location-specific 'ponds'. This could have been due to the fact that the moderator did not explain the application first, however, there is more work to be done to clarify, condense and finalise the overall application. 

## Website Functionality and Testing

The login page has the logo for our app and is a basic login page where the user can put in their username and password. Currently, the only functionality from this page is to press the login button to then access the other pages in our application.
![image](https://github.com/UQdeco3500/GonePhishing/assets/141209207/8fa58514-909f-4335-826d-5994a31f55b4)

The home page is scrollable and shows a snapshot of recent users that have been phished, the current learning level the user is on and the top phisher from their connections. Each component has a button which links to other pages within the app. Within the app, there is also a bottom navigation bar to help users navigate through the app and a header to display which page they are currently on.

![image](https://github.com/UQdeco3500/GonePhishing/assets/141209207/63ee4b22-eb67-45bb-9def-a2d326a72ff3)

The 'phish' page is where users can go to 'ponds' at specific locations. The app will let users have access to specific ponds based on their current location, and they are also able to see which user is the 'Top Phisher' in their area.

![image](https://github.com/UQdeco3500/GonePhishing/assets/141209207/e6faa55f-2773-4b98-bdf3-89daac830315)

Once at the pond, they can either release a 'phish' based on their level, or try to catch out other user's phish. Users will gain points for how long their phish remains in the pond undetected, while they will also gain points for correctly guessing if what they caught was a phish or a real message. 

![image](https://github.com/UQdeco3500/GonePhishing/assets/141209207/42faca5c-6da4-4588-b1d8-2b612494e80e)
![image](https://github.com/UQdeco3500/GonePhishing/assets/141209207/e936a200-d908-40b8-91fd-fdb834a9d452)

There is also a simple leader board page which shows all the users in an area with the top scores. Currently, the leader board only displays scores, but it has potential to be used more dynamically in the app's future (such as options to have leader boards with teams and/or other measures which is not just overall score).

![image](https://github.com/UQdeco3500/GonePhishing/assets/141209207/2d475259-8235-4a5d-ae55-9a232beff225)

The learning page consists of an initial page to display all the levels and the individual lessons within each level. As can be seen below, level 2 is the correct level, with one being done, one in progress and one locked. Users must progress through each lessons and then each level to progress. 
For each lesson, the user can gain points by completing them and progress to future levels, these points will contribute to the users total score.

![image](https://github.com/UQdeco3500/GonePhishing/assets/88122541/bf5381e8-e37d-4e4f-9d62-3b3aabc4e271)

When selecting a level that is completed or locked, a message will display, prompting the user to complete the current lesson.

When selecting the current lesson, the user is taken to the quiz page. Here the user can complete a test to asses their knowledge. If the user selects the correct answer they get feedback congratulating them. If the user selects the incorrect answer they are shown the correct answer. From here the user progresses to the next question and the process is repeated until the lesson is complete.

![image](https://github.com/UQdeco3500/GonePhishing/assets/88122541/3e3c77f2-a3a8-4b24-8b23-fbf217c73935)

The send phish page consists of a page where users can select which type of phish they want to send via email (easy, medium or hard) and it gets sent to a specified address in the back end code. Users are also able to attach a phishing attempt to the email. It is worth noting that the sending email functionality only works on the live server http page (webhost) and does not work on the localhost/html version. This is because it uses POST html methods which need http access. 

![image](https://github.com/UQdeco3500/GonePhishing/assets/88018796/efed8528-6e66-4278-8798-3776302cade4)
![image](https://github.com/UQdeco3500/GonePhishing/assets/88018796/813dbf06-9bf0-40b6-a2df-3fd884655ae1)

Lastly, there is an example profile page for a user, which features a profile picture, a username and some basic statistics of their performance within the app. While it also has limited functionality, it would be a useful tool for future iterations to update and is an important aspect of our implementation.

![image](https://github.com/UQdeco3500/GonePhishing/assets/141209207/81e682da-4a51-4e76-9e08-153cef197173)

## Evaluation of Prototype
![image](https://github.com/UQdeco3500/GonePhishing/assets/88116501/7a1cfa69-a0b9-43e9-834e-b116038540cf)

You can find the final Evaluation Prototype Testing Session Plan [here](https://onedrive.live.com/edit.aspx?resid=730A01F5ABD01DA0!47089&cid=730a01f5abd01da0&authkey=!ACmB2pc7x4-lQZg&CT=1697596822529&OR=ItemsView)

In our final evaluation of prototype, we not only wanted investigate whether our product had functionality, but also what users percieved how social and mobile it is. We also wanted to investigate whether they thought the product would be successful in the education of UQ students on phishing. Although this evaluation and results were beneficial, the team understood that the overall problem and project is constantly evolving and therefore there is no 'real' end solution to the problem space. As a result, the teams aim was to create an application that had the ability to further research the problem domain. 

### Testing Results


## Future Directions
Although this iteration concludes the project, there is always still more research and iteration that could be done to provide a better application to further increase the awareness surrounding phishing attempts. 
* Research and develop a collaborating tool in the creation of phishing attempts
* Introduce other forms of phishing, like mobile, social apps, etc, rather than just emails.
* Evaluate the prototype through long-periods of time to gain a greater understanding of the applications success
* Introduce a greater connection to the 'learning' page and 'pond' page by incorporating personalised statistics for users so that they can improve on certain types of phishes (e.g. AUSPost, Linkt Tolls etc), and incorporate a revision or further learning expereince to increase their knowledge in this area.