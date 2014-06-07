Git Bash is a linux command line like environment (aka, a shell) that will give you access to some common
linux commands. The most relevant are: <br>
mkdir – make directory<br>
cd – change directory<br>
ls – list contents of directory<br>
mv C:/source C:/destination  - Allows you to move, or rename a file/directory<br>

eg. Go from desktop to C:\Stuff<br>
C\Users\Tom\Desktop<br>
`$ cd C:\Stuff`<br>
C\Stuff<br>
`$`<br>

eg. mkdir<br>
C\Stuff<br>
`$mkdir .\MyProject`   (.\ means from within current folder, same as typing mkdir C:\Stuff\MyProject)<br>

git commands:<br>
git status - for your current branch, what is it's state, relative to origin, working directory, and staging area<br>
git push - upload the last commit of current branch, by default it uploads to origin<br>
git pull - download the version of the specified, default is current branch, and checkout it, that is load it in your working directory.<br>
git commit -m “”       -this saves a state of the current branch with a message. These messages ultimately tell the story of development progress<br>

git flow commands, eg.-<br>
git flow start feature NewBranch<br>
git flow stop feature NewBranch<br>

