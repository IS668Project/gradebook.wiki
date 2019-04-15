# Acronyms:
<ul>
<li>GH = GitHub</li>
<li>PA = PythonAnywhere</li>
</ul>
##Overview<br>
For this project we will be using Ghas our central repository system.<br><br>

Team members have been added as collaborators to the gradebook project. Team members will clone the gradebook repo to their personal GH accounts. Team members will make any changes locally and when ready will push the changes back to the repo. At present the project scope is anticipated to be low enough that additional branches beyond master are not anticipated. This wiki page will be updated if through experience the team determines that additional branches are needed.<br><br>

When code is ready to deploy on PA team members will log into the PA account and open bash console 12260313, which is already open in the target directory of /home/IS668ProjectGradeBook/mysite and is placed in the git master branch. <br><br>
![](https://github.com/IS668Project/gradebook/blob/master/documentationImages/PA_bash_console.png) 
<br>If the bash console no longer exists create a new bash console:<br>
![](https://github.com/IS668Project/gradebook/blob/master/documentationImages/PA_bash_console_new.png) 
<br><br>Then follow the these navigation steps:<br>
![](https://github.com/IS668Project/gradebook/blob/master/documentationImages/PA_bash_console_new_navigation.png) 

<br><br>To sync our GH code with the PA account enter the following command:<br>
`git pull origin master`<br><br>

It will look something like this:<br>
![](https://github.com/IS668Project/gradebook/blob/master/documentationImages/PA_git_pull_ex.png)

<br>The last step is to restart the webapp so that the code changes are applied within our Flask App.<br><br>
Navigate to the 'Web' section on PA, select the applicable web app if needed (IS668ProjectGradeBook). Click on the green reload button.<br><br>
![](https://github.com/IS668Project/gradebook/blob/master/documentationImages/PA_Restart_Flask_App.png)
<br><br>Open up our [home page](https://is668projectgradebook.pythonanywhere.com/) to see changes in the browser.<br>