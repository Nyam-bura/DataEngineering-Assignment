**Data Engineering Assignment**

This assignment was based on the concepts covered during the previous week’s Data Engineering class.

**Tasks**

- Logged-in to the server.

    **ssh @root159.65.222.96 -p 22**

- Created a linux user with my first name and the last name initials

    **mkdir JaneN**

- Checked if postgres was installed on my machine

    **psql --version**

- Tested if the server allows external connections on port 5432 and if Users can successfully connect remotely to PostgreSQL. For this I tested using Dbeaver.

- For my database setup, I created a database using my linux user credentials

    **CREATE DATABASE JaneN;**

then I created a schema called staging;

  **create schema staging**

Then I generated my sample data of choice from mockaroo and called it carsdata, and then I imported my csv file and inserted it's data into my database schema. All this I did in dbeaver.

- Practiced few linux commands, will attach photos and screenshots

    **ls** - lists all files and and folders in the current directory

    **ls -a** - includes all the other hidden and dotted files.

    **ls -l** - shows the long formatted files.

    **ls -lh** - lists all files and folders in a human-readable format

    **rm -i** - confirms the deletion of a file before deleting

    **rm -r** - removes directories and everything in them recursively

    **rm** - Removes the file

    **cp** - creates a duplicate copy of a file while leaving the original copy unchanged 

    **mv** - moves the file without leaving any copy behind.

    **scp** - used to securely transfer files and directories between local and remote servers.

    **mkdir** - making directory

    **touch** - used when creating files

    **cd ..** - used to move back one step behind in a directory

    **clea**r - used to clear the terminal

    **head** - shows the first results in a certain file

    **tail** - shows the last results in a certain file

    **man ls** - displays the manual work for the ls commands

    **scp -r** - used to securely transfer directories between local and remote servers but in a recursive manner

    **whoami** - shows the current logged-in user

    **find -iname** - shows the results of the file in search

    **less** - used to view contents in a file one screen at a time unlike the cat command

    **sort** - sorts data alphabetically

    **cat** - displays the contents inside a file

    **pwd** - prints the current working directory.

    **cd** - changing directory

