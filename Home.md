This wiki is for students that have not used Git or GitHub before.  This will be a very brief introduction as it is not a key part of your module.  If you have bother with or find it difficult to understand don’t worry or waste time on it as understanding the programming comes first. That said if you feel like you can get to grips with it please continue, understanding Git and version control will look great on a CV.  You will fist need to go to [GitHub](https://github.com/) and create an account, use your student email to access the free student development pack.

1. What is Git

Git is a version control system that allows you to maintain and control your project from anywhere on any machine. Your project or repository is kept on a central server.  A repository can be accessed either through SSH or HTTPS, these methods will pull down a clone (an exact replica) to your personal machine. Another method is to Fork the repository to your GitHub account.  The difference between these 2 methods is that with a clone you can do pull requests to get any updates that has been made to the code. With Forking you will have a copy of the repository as it was at that time but will not receive any further updates.  There is a number of commands associated with Git but to keep things simple we will just focus on the cloning the repository to a local machine.  What makes things easier is that Eclipse IDE has Git integration built-in. To first start working with Git you must install it on your machine, so rather me doing what has already done here is a link which will tell you how to install it on your type of machine. 

[https://www.atlassian.com/git/tutorials/install-git/](https://www.atlassian.com/git/tutorials/install-git/)

If you wish to read more and explore Git you can learn more here.

[https://git-scm.com/about](https://git-scm.com/about)

2. Using Git in Eclipse

Most modern IDE’s now come with Git integration and Eclipse is no different.  We will start by putting the Git quick commands in the menu-bar.

* Open Eclipse EE
* Go to Window -> Perspective -> Customize Perspective
* Select the ‘Action Set Availability’
* On the left hand side check the box with Git
* Next go to the ‘Menu Visibility’ tab
* Check the Git option
* Click the OK button in the bottom left of the window

The next step is to display the Git Repositories View
* Go to Window -> Show View -> Other
* Scroll to the git folder
* Select ‘Git Repositories’
* Click the OK button in the bottom left of the window

Your Java perspective should look like the following image don’t worry about placement of tabs.

![eclipse_perspective](http://dieseledup.town.ie/wp-content/uploads/2016/10/git_eclipse.png)

3. Cloning the Git Repository

First find my public repository in GitHub just do a search for ‘SoftwareImplementation’ in the the searchbar.  You may be presented with a couple chose the one with the user name ‘Dieseled-UP’.  Within the repository you will see a button that reads ‘Clone or download’, click this then select the button to copy the URL to your clipboard.

![GitHub Clone](http://dieseledup.town.ie/wp-content/uploads/2016/10/git_three.png)

![GitHub Clipboard](http://dieseledup.town.ie/wp-content/uploads/2016/10/git_four.png)

4. Adding the Repository to Eclipse

We will now pull down a clone of the SoftwareImplementation project on GitHub.  In your Git Repositories view select the ‘Clone a Git Repository and clone into this view’ this is shown in the image.

![Eclipse Clone](http://dieseledup.town.ie/wp-content/uploads/2016/10/git_one.png)

You will be presented with an option to ‘Clone URI’.  In the new pop-up enter the URI you copied from GitHub into the URI field all other details should automatically enter.  In the the Authentication section at the bottom enter your user-name and password for your GitHub account. Select the checkbox to store your GitHub details. It may ask you to create a Superuser password do so to continue. Once this is complete click next and on the next section just click next again.  On the next window You will be asked to store the repo to a directory, make sure to browse to your workspace folder.  Then at the bottom in the Projects section select the ‘Import all existing Eclipse projects after clone finishes’, and then click ‘Finish’.

![Eclipse Window One](http://dieseledup.town.ie/wp-content/uploads/2016/10/git_five.png)
![Eclipse Window Two](http://dieseledup.town.ie/wp-content/uploads/2016/10/git_six.png)
![Eclipse Window Three](http://dieseledup.town.ie/wp-content/uploads/2016/10/git_finish.png)

5. Updating the Project

Every time I add new examples to the code you will need to update your local repo this can be done quiet easily from Eclipse.
* First find the project in the Git Repositories tab.
* Right click on the project.
* In the pop-up menu select 'Pull'

![Eclipse Git Menu](http://dieseledup.town.ie/wp-content/uploads/2016/10/git_eight.png)
