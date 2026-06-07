#Setup and config

git init
-> to initiliaze empty git repository, it created a hidden .git folder

git config --global user.name "cshubham1727" 
git config --global user.email "cshubham1727@gmail.com"
-> to set global user and email for the git repository


#Basic Workflow
git add <filename>
-> will add a file to 'staging area'

git rm --cached <filename>
-> to remove the file from 'staged' to 'untracked'


git commit -m "message for the commit"
-> will commit (save) a file to git repository


git restore <filename>
-> it will not save the changes done in the file

git add -p <filename>
-> commit only part of a file 


#viewing changes
git status
-> to check on which branch you are currently working on and also shows any untracked files or staged files

git log
-> shows history of all the commits with time stamp


