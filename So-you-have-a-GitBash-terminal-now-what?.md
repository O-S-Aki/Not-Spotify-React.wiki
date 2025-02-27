# So you have a GitBash terminal now what?

![Alt Text](https://j.gifs.com/o2kxJz.gif)


------------

# Lets look at some commands that you will need!

## Basic Terminal Commands 
> Changing directories 
> ```bash
> cd <dir> # Goes into the specified dir
> cd .. # Goes out into the parent dir 
> ```


> Viewing Files in a dir
> ```bash
> ls -l
> ```
#### We can see the files and folders along with there permissions (which could be important when accessing files/executing code)
<img src="https://github.com/Wilsonator123/DSS/assets/106590637/33ab796d-5658-4027-8258-67a4a61f5e5c" height=200
width=600>

-------

## !!! Git Commands !!!
These are the big ones! The ones you've been waiting for!

> Git
> ```bash
> git clone <repo_link> # Clones repo
> git pull # Pulls the origin changes (changes that are not on your computer e.g. branches etc.)
> git fetch <branch_name> (or origin) # Get changes for specific branches
> ```

> Commits etc.
> ```bash
> git add . # Stages file to be committed
> git add -A # Adds all files (including untracked) to be commited
> git commit -m "My Epic Message" # Commits all tracked branches with the message (Make sure to close the "" or you will just go to a new line)
> git log # Shows the previous commits 
> git status # Files that are currently changed but not commited
> ```

> Branches
>```bash
> git checkout <branch_name> # Changes to an existing branch
> git checkout -b <branch_name> # Creates a new branch based of the current branch
> git stash (list, apply) # If you have changes you dont want to save/want to temporerily store.
># 'list' shows all the stored changes. 'apply' adds the stored changes to the current branch
> ```

--------

## Extra commands (if needed)
> ```bash
> touch <file_name>.<file_type> # Creates a file in the dir
> cat <file_name> # Prints file in terminal 
> mkdir <folder_name> # Creates a folder in the dir 
> chmod <+ or -><perm_code (x,r,w)> <file_name> # Give permissions to files 
> clear #Clears the terminal
> ```

