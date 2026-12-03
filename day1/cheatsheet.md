# Day 1: Linux Basics Cheat Sheet

## Navigation
pwd                 # show current folder
ls                  # list files
ls -la              # list all files (including hidden) with details
ls -R               # list folders and everything inside them
cd folder           # go into a folder
cd ..               # go up one level
cd ~                # go to home folder
cd /                # go to root folder

## Files & folders
mkdir name          # create a folder
mkdir -p a/b/c      # create nested folders
mkdir -p app/{src,logs}   # create several folders at once
touch file.txt      # create an empty file
cp a.txt b.txt      # copy a file
cp -r dir1 dir2     # copy a folder
mv a.txt b.txt      # rename or move
rm file.txt         # delete a file (permanent!)
rm -r folder        # delete a folder

## Reading & writing
echo "text" > file  # write (OVERWRITES)
echo "text" >> file # append to the end
cat file            # show the whole file
less file           # scroll through a file (q to quit)
head -n 5 file      # first 5 lines
tail -n 5 file      # last 5 lines
tail -f file        # follow a log live (Ctrl+C to stop)
nano file           # edit (Ctrl+O save, Ctrl+X exit)

## Searching
grep "word" file    # find lines containing a word
grep -c "word" file # count matching lines
grep -i "word" file # search ignoring upper/lower case

## Help & shortcuts
man command         # full manual (q to quit)
command --help      # short help
history             # list past commands
clear               # clear the screen (or Ctrl+L)
Tab                 # auto-complete names
Up arrow            # previous command
Ctrl+C              # stop a running command

## Important folders
/home/you   your files
/etc        configuration files
/var/log    log files
/tmp        temporary files
/usr/bin    installed programs
