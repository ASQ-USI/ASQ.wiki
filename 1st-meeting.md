KickOff meeting for ASQ
=======================

Topics:
-------
-Development workflow

Git Commands:
-------------
- git checkout -b <branchname> // creates a new local branch and switces to it
- git push -u origin my_branch // push your branch to the remote server and tracks
- git commit -m "" // Meaningfull commit messages. Always on the present tense. First line up to 62 chars. Second line empty. The rest of the description third line and after.
git blame 

Git workflow:
-------------
1. Pull master
2. Create a branch from master with the name of the feature. For example feat-user-login
3. Commit your changes
4. Pull from origin your branch. (Resolve conflicts)
5. Pull updated master from origin
6. Merge to master
7. Push master to origin


-Features
---------
Basic Usage Scenario:

1. login for teacher
2. Upload functionality for teacher
3. Launch presentation
4. share presentation URL with students
5. students connect to the slideshow server using the URL
6. Presentation starts
7. Users can answer questions
8. Teacher can view and display on screen the results


Question features
-----------------
- Format for questions and a parser
- How do you integrate the correct answer with your app
- Stats:

    1. Visualizations
    2. total users
    3. users that answered a specific question
    4. answers

Teacher UI
----------
 - Proposals

For next time:
--------------
- Finalize Features/ Question features/ Teacher UI
- Everyone should know how impress.js works
- Vassilis has to sent git Tutorial to Max and Marga
