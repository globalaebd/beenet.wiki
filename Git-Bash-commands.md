I have not yet found a need to use git from the Windows command line. Rather, Git Bash is all one needs. Git Bash is a linux command line like environment that will give you access to 
linux commands:
mkdir – make directory
cd – change directory
ls – list contents of directory

eg. Go from desctop to C:\Stuff
C\Users\Tom\Desktop
$ cd C:\Stuff
C\Stuff
$

eg. mkdir
C\Stuff
$mkdir .\MyProject   (.\ means from within current folder, same as typing mkdir C:\Stuff\MyProject)

git commands, eg.-
git status
git push
git pull
git commit -m “”

git flow commands, eg.-
git flow start feature NewBranch
git flow stop feature NewBranch

