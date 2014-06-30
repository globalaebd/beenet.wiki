You can be given git read and write access to our git repository without having to log in each time. Git uses ssh authentication, which gives your user account a private and public key used to authenticate with our server. Your account's public key is a .pub file, that allows you to pull from origin as an authenticated user over an encrypted channel.

## How to make a .pub file:
If you use linux, you may already have a .pub file for your username. Check
$HOME/.ssh/id_rsa.pub <br>
`ls $HOME/.ssh`<br>
If you have one already, send me that one.<br>

For reference you may use: [https://help.github.com/articles/generating-ssh-keys](https://help.github.com/articles/generating-ssh-keys) – Steps 1 & 2

Steps: <br>
Open Git Bash.<br>
`ssh-keygen -t rsa -C "your_email@example.com"`<br>
Keep the default suggested location for your .pub file, or Git Bash won't be able to authenticate properly on Windows.<br>
The location will be: /C/Users/YOUR_USERNAME/.ssh/id_rsa <br>

You will be asked of a passphrase, but entering one is optional.

Make a copy of your .pub file from C:/Users/YOUR_USERNAME/.ssh/id_rsa<br>
Rename the copy to your first name, and email me this .pub file.<br>
Matthew Zamora – mzamora@globalaebd.org<br>
Wait till I say I've granted you read/write access before attempting-<br>
`git clone git@beenet.mooo.com:beenet`<br>

I will add it to the server allowed list, and you THEN be able to clone, push, and pull to the remote server, an essential first step.

Once I tell you that you are granted access to the repository,<br>
Add your name to the README.txt file under the line “Developers, please sign in:”

How do add your name in detail:

`git clone git@beenet.mooo.com:beenet`<br>
`git flow init` (use defaults)<br>
note: If you have not installed gitflow yet, please see [how to install gitflow](https://github.com/globalaebd/beenet/wiki/Using-Git#how-to-install-gitflow)<br>
You will be on the develop branch after the last command (if not, use git checkout develop)<br>
Open README.txt in a text editor, add your name and save.<br>
`git commit -m “Added YOUR NAME to the READMD.txt file”`<br>
`git push origin develop`     - Remember to only ever push to feature branches or develop. The master branch is sacred in gitflow, and we do not normally push to it.<br>