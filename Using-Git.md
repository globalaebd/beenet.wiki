Learn how to contribute to the BEENet project with Git.

***
### Sections
[Developer Introduction](#developer-introduction)<br>
[How to Start Developing](#how-to-start-developing)<br>
-[1. Install Git and gitflow](#1-install-git-and-gitflow)<br>
-[2. Generate a .pub file](#2-generate-a-pub-file)<br>
-[3. Initialize the Project Files](#3-initialize-the-project-files)<br>
[Git Basics](#git-basics)<br>
[Gitflow Basics](#gitflow-basics)<br>

***
## Developer Introduction

This is an introduction to using Git and gitflow with the BEENet Platform being built by Global AEBD. You may also hear that we are in the BEE DLT development phase (BEE= Boosting Entrepreneurial Empowerment; DLT = Distance Learning and Training).

Please send any questions or comments to:
Matthew Zamora  - mzamora@globalaebd.org

We are a development team that crosses the geography, timezones, and cultures of the world. Amazing! I look forward to being enriched by everybody's backgrounds and experiences. However we face a number of specific challenges in accommodating this type of development team. Specifically communication, motivation, and coordination. Please appreciate that this is a learning process for us, and we will be trying a number of approaches until we find one that works well for us.

This document answers how do we coordinate source code. Another document will focus on communication and coordination techniques using Trello and e-mail.

Git is a distributed revision control and source code management system. Git allows for complete copies of the source code to reside on each of our development computers, as well as the development server. 

You need to learn Git and gitflow on your own. The rest of the document is a supplemental review.
Be aware that git has a high learning curve. Don't get frustrated, but start looking for non-technical information first.

Official git homepage - [http://git-scm.com/](http://git-scm.com/)<br>
The Git Reference - [http://git-scm.com/docs/](http://git-scm.com/docs/)<br>
Learn about types of git workflows - [https://www.atlassian.com/git/workflows](https://www.atlassian.com/git/workflows)<br>
Try out git - [https://try.github.io/levels/1/challenges/1](https://try.github.io/levels/1/challenges/1) [Note this does not use gitflow]<br>
A great plain-English description of git (video) - [Jessica Kerr "Git Happens"](http://www.youtube.com/watch?v=Dv8I_kfrFWw)<br>
Git for Humans, difficult to hear, but it seems like a good video -[http://www.youtube.com/watch?v=gp6v7AXQQTY](http://www.youtube.com/watch?v=gp6v7AXQQTY)<br>

The original gitflow article - [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/) <br>
Official gitflow documentation - [https://github.com/nvie/gitflow](https://github.com/nvie/gitflow)<br>
A video on gitflow - [http://vimeo.com/16018419](http://vimeo.com/16018419)<br>
Gitflow cheatsheet - [http://danielkummer.github.io/git-flow-cheatsheet/](http://danielkummer.github.io/git-flow-cheatsheet/)

## How to Start Developing
Initialize your development environment. I am using Windows and these instructions are for Windows. Please see the git or gitflow documentation for instructions on installing to other operating systems.

### 1. Install Git and gitflow
Get 'Git for Windows', aka msysgit. Click the big download button. <br>
[http://msysgit.github.io/](http://msysgit.github.io/)<br>
Git for Windows bundles both git, and the gitflow extension together. Furthermore some basic linux command line tools are bundled. Learn about: [[Git Bash commands]]

Install details: [http://uncod.in/blog/installing-msysgit-on-windows7/](http://uncod.in/blog/installing-msysgit-on-windows7/)<br>
I have not yet found a need to use git from the Windows command line. Rather, Git Bash is all one needs. You may use windows command line as an alternative.

Do a onetime git configuration for your machine:<br>
git config --global user.name "Your Name"<br>
git config --global user.email "your_email@email.com"<br>

<br>
### How to install gitflow
Follow the directions at: <br>
[https://github.com/nvie/gitflow/wiki/Windows](https://github.com/nvie/gitflow/wiki/Windows) – for MSysGit

To summarize this page: 

Copy getopt.exe from util-linux-ng-2.14.1-bin\bin\getopt.exe (The Binaries package you can [download](http://gnuwin32.sourceforge.net/packages/util-linux-ng.htm))

As well as libiconv2.dll and libintl3.dll from util-linux-ng-2.14.1-dep\bin\ (The Dependencies package you can [download](http://gnuwin32.sourceforge.net/packages/util-linux-ng.htm)).

For your convenience these files are also found here:<br>
https://drive.google.com/file/d/0B7Rm11WHiDzQWTUtVFg1VjkwSkE/edit?usp=sharing


Copy these files into C:\Program Files\Git\bin

In Git Bash type:<br>
cd \C\InstallPATH\   where InstallPATH is a folder to download temporary files

type:<br>
git clone –recursive git://github.com/nvie/gitflow.git<br>
cd gitflow<br>

Open a Windows command line (Start button → All Programs → Accessories → Command Prompt)
- In Windows Vista and higher, right click the Command Prompt and run as Administrator.

In the windows command line type:<br>
C:\InstallPATH\contrib\msysgit-install.cmd “C:\Program Files\Git”<br>

In git bash, make a permenant link to the git-flow keyword by typing<br>
ln -s /C/gitflow/git-flow git-flow<br>

You should now be able to use<br>
`git flow`<br>
and<br>
`git flow version`<br>

### 2. Generate a .pub file
Please see the page - [[Creating a .pub file]]<br>
Send the .pub file to Matthew Zamora at: mzamora@globalaebd.org
He will notify you when you have read and write access to the repositories. You may then continue with the following:

### 3. Initialize the Project Files
From Git Bash:<br>
`$cd C:\path\for\project\folder`<br>
`$mkdir .\MyProject`<br>
`$cd .\Myproject` <br>

Once inside MyProject you should clone the Git repository:<br>
`$git clone git@beenet.mooo.com:beenet`   [This assumes the .pub file has been sent to Matthew, and he has enabled your encrypted access]<br>
If you are working on Moodle the repository is `git@beenet.mooo.com:moodle`, but by default you are not working on this.<br>

The first part of git clone is a _git init_. This adds the .git folder to your current directory. Git then does a number of _git pull_ statements to download the copies of various branches. Also, _git clone_ defines the url used,  `git@beenet.mooo.com:beenet` ,as the _origin_, a convenient name for the remote server. 

You then want to run _git flow init_ using all the defaults to setup the gitflow.

After the _git clone_ and _git flow init_ you can:<br>
`$git flow start feature YourBranch`<br>
*make changes in the working directory, eg. C:\Stuff\MyProject*<br>
`$git status`<br>
`$git add .`<br>
`$git status`<br>
`$git push origin feature/YourBranch` ← a push to _origin_ works because clone defined the _origin_ automatically, you can change this origin, or add your own name and url<br>
`$git flow stop feature YourBranch`<br>


## Git Basics
Git allows for parallel lines of development by working with branches, which are instances of the source code. Each branch may represent the code in alternate state, in a past versions (each branch stores it's own past versions from past commits), or divergent versions of the code in the source files.<br>

For example you may be on the master branch and the text in README.txt is:<br>
“This is Master branch text”

A developer could switch branches by typing:<br>
`git checkout feature/AnotherBranch`<br>

Then, if they looked inside README.txt they would see the text:<br>
“This is the NEWER branch text”<br>

It is important to know that git stores a full copy of all the contents from a branch on your local machine when you use a git pull command. This copy came from the remote development server. By default the remote server you work with is called _origin_. 

When you want to work on a feature you would pull the latest version of that branch from the server, if it exists, like so:<br>
`git pull [Branch name, eg. feature/AnotherBranch, master, or develop]`

git pull is a downloading process that loads the latest version of that branch onto your local machine (it will be encoded inside a hidden (on Windows) .git folder).

You would then switch into that branch by using:<br>
`git checkout [Branch name]`

When you switch into a branch, you will see the files in your folder changed to match how they look in the version from that branch. The folder that has these files is called your Working Directory. Like any folder, the working directory lets you manually edit any file you want. 

So you are editing some files, doing some coding, adding some graphics, etc. and you reach a good saving point, or sharing point. Now is a time to take a snapshot of your Working Directory and add it to the `HEAD`, that is the latest version of the given branch you are on. You thus would _commit_ your changes to that branch.<br>
You type:<br>
`git commit -m “A message about what you did goes here”`<br>

This saves a version of what you did to the head of the branch you are currently in. <br>
Type _git status_ to find out if you need to add or remove files that your current branch thinks are relevant from your working directory.<br>
For example, if you created a new file, README_AGAIN.txt in a text editor and saved it in your working directory, you would have to type:<br>
`git add README_AGAIN.txt`<br>
or `git add .`             (to add all new files at once)<br>
or you may need to `git rm [Filename]` to remove a file if a file has been deleted from the _origin_ version of the branch you pulled. <br>
You do the _git add ___ or _git rm ___ before the _git commit_, and git will complain if there are any problems. <br>
Again, it never hurts to run _git status_.<br>

After a _git commit_, you have saved your version of the source code to the branch on your local computer. But it is neither backed up on the server, nor shared with others yet.

To share a branch with the remote server, typically named _origin_, you must type.<br>
`git push origin [Branch name eg. feature/NewestBranch]`

Now some other developer can run: `git pull feature/NewestBranch`<br>
to download, then `git checkout feature/NewestBranch` to populate their working directory with the files the original developer had.<br>

Now two developers may have full copies of feature/NewestBranch in their working directories. But if they both start making changes, this will lead to conflicts when pushing to the origin. <br>
The first person to push will be able to push successfully, but then the second person to try and push will be behind. The branch will have diverged, and must be merged.<br>
If you try to push now, you will get an error saying your version of the branch has diverged from the origin. Then you must type either:<br>
`git merge [Branch Name]`<br>
or<br>
`git mergetool [BranchName]` – for the graphical version<br>

git merge will add a conflict that makes you pick which version you want, or rewrite both completely. In the text of the file the conflict looks like this:<br>

`<<<<<<< HEAD`<br>
`My old text here on line 3`<br>
`=======`<br>
`My NEWWWWW text here on line 3`<br>
`>>>>>>> BranchName`<br>

You must resolve all these conflicts then do a <br>
`git commit -m “Message here about merging”`<br>
followed by a <br>
`git push origin [BranchName]`<br>

## Gitflow Basics
We are leveraging a git extension called gitflow. All gitflow does is call standard git commands in highly common sequences. Make sure you understand the workflow of gitflow: [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/)

We have two git version control repositories. One called beenet which is Flask, Python, API, UI, and static webpage elements. The other is moodle and is just for Moodle, and moodle plugins (PHP). <br>
The addresses for these are:<br>

`git@beenet.mooo.com:beenet`<br>
`git@beenet.mooo.com:moodle`<br>

In gitflow, the basic premise is that you develop features inside feature branches. These feature branches get merged into develop. You may make changes directly on the develop branch, but be careful. Develop is the branch that every other branch starts from, and if you make a change that corrupts develop, you need to revert it or fix the change before someone else pulls from it. You may not make changes to the master branch, this is done by lead developers after we have reached a few development milestones.

You start by working on your own feature, that will eventually be merged into the develop branch. Start with this command:<br>
`git flow feature start BranchName` → This creates a branch called _feature/BranchName_

Starting the feature automatically creates a new branch from develop, does a branch _checkout_ (loads the files for this version to your working directory), and switches you to that branch.

You can then work on your feature. To save the state of your working directory along the way you use: <br>
`git commit -m “Describe what you've done”`<br>
(if you made new files, git may complain, check git status for info).

You can let others start working on you feature by doing:<br>
`git push origin feature/BranchName`

In this way others can do a:<br>
`git pull feature/BranchName`

If you have to switch from one branch to another, then you use git checkout:<br>
`git checkout feature/OtherBranch `<br>
This replaces the files in your working directory . It is a good idea to use `git pull feature/OtherBranch `first to make sure you have the latest copy of this branch downloaded to your local computer, otherwise you may being working on an outdated version (forcing you to do a merge later when you push it to origin).

You can return to your original branch with:<br>
`git checkout feature/BranchName`

After you finish coding, and do a final git commit you can end this feature branch and merge it into the develop branch with:<br>
`git flow feature stop BranchName` → This deletes the branch BranchName and merges it into develop
