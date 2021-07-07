[<i>You can find our related slide presentation here </i>](https://isgb.otago.ac.nz/info310/ducle591/TakuMahi/raw/master/Evidence%20Reviews/Evidence%20Review%20Two.pdf)

<h3>**Configuration Items we will track developing TakuMahi:** </h3>
**Configuration Items are components of our project. They can range anywhere from user feedback to code**
<ul>
<li>Source Code  - This is our main code, it is important to know the changes/versions of this
<li>Project Issues - So that we understand what has gone wrong. Allowing for future decision making 
<li>Stakeholder Feedback  -That allows us to build the project to their vision
<li>Functioning Builds / Milestones  - Past versions for backup and new branch versions
<li>External libraries used in the project - We know how to adapt new code to the existing library
</ul>
<br>
<h3>**Configuration Items we won't track:**</h3>
<ul>
<li>Compiled source files -  These are Bulky and only momentarily relevant.
<li>Temporary files / directories - These naturally disappear.
<li>Workspace configuration files - These are only useful to the individual rather the whole project.
<li>Evidence review files
</ul>
These artifacts are unimportant and / or detrimental to the codebase. They can weight down the repository and even cause issues across different work stations. So we will be omitting them from the tracking system.
<br>
<br>
<h3>**Why are we using GitBucket** </h3><br>
We will be primarily using Git and GitBucket to track changes in our project. Git itself can track changes to the course code builds. While the features that GitBucket offers can track issues, and with the wiki, track feedback and external accreditation.
We will be using Git to track changes to our project for multiple reasons.
Git scales very well to different team sizes. 
Git stores all versions of a project
Git allows developers to manage their own workspace and make incremental changes to their copy of the code. 
Git is also storage efficient. Since instead of keeping a copy of every file’s version, git keeps a record of the differences between them.

<br>
<br>
<h3>** What is Continuous Integration?**</h3>
<br>
Continuous Integration is a set of tools used to maintain code quality and analysis. The fundamental use of CI is to build the whole project from the source code, and then run the projects testing suite against it. Other services can also provide further insight into the codebase, including test coverage and formatting.
We have also added the build badge to the home page of the repository.
In our project we will be using:
<ul>
 <li>GitBucket CI
 <li>CodeCov - codecov.io
</ul>
[<i>You can find our testing/build status here</i>](https://isgb.otago.ac.nz/info310/ducle591/TakuMahi/build)
<br>
<br>
<h3>**Our Team Contribution Dynamics**</h3>
<ul>
<li>We will work on features from the product backlog, in either groups or individually.
<li>We will create a branch for each feature and work on them in parallel.
<li>If we run into problems we can raise the issue in our group chat, or potentially revert back to a past version of our branch.
<li>Whoever is scrum master at that time will be responsible for merging the feature branches into the master branch.
<li>We will create automated tests for features before/while we work on them.
<li>We will all agree run the build script and tests before pushing code to the branch.
</ul>

<h3>**What Resources We Will Be Using** </h3>
<ul>
<li>Jooby -Framework for Making a Web Server 
<li>Firebase -  Service for hosting the database
<li>FaceBook Messenger -Messaging Platform for communication between team members
<li>GitBucket  - Version Control and Continuous Integration
<li>Insomnia  - Testing HTTP Requests
<li>Workspace Integrated Development Environment (IDE) - For developing our code. We will use our personal preference of IDEs.
<li>Automated Test Suite such as JUnit -  For Testing Code
<li>Codecov - Measures the test coverage of our code
</ul>
