# Example_Repository
This is a sample repo, Hello Becky!

# Important Git commands
git --version
git clone https://github.com/divyarebecca/example-repo1.git example_repo
Create README.md file from VS code editor and save
git status #Untracked red file
git add .\README.md    -- staging done
git status -- file name in green
git commit -m "Initial Commit"   -- ready to send
git status
 git branch -M mai
 git push -u origin main -- uploading the file to main branch
git diff README.md -- shows the newly added or the modification in this file

# Clone
Copying the specified git repo into your local machine

# Fork
Copying a desired repo of anyone into your own git repo

# Undo any change made in the file which is not yet committed or pushed
git checkout README.md
git log
IF in case, I made a mistake in my latest commit which almost broke my code, then I can move my code to an older version of my commits
git checkout README.md <give the hash of the git bar code from logs of the required commit>

# Use the below command to see customised nice git logs
git log --topo-order --all --graph --date=local --pretty=format:'%C(green)%h%C(reset) %><(55,trunc)%s%C(red)%d%C(reset) %C(blue)[%an]%C(reset) %C(yellow)%ad%C(reset)%n'

#To add SSH username
PS D:\example_repo> git config --global user.email "divyarebeccajw@gmail.com"
PS D:\example_repo> git config --global user.name "divyarebecca"
