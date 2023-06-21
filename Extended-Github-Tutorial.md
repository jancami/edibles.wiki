You can continue the hello-world here.
So far, your repository is only online, so lets clone it to your computer.

First you have to install git on your computer. Please google that yourself.
Then, clone it:

`git clone https://github.com/user-name/hello-world.git`

Now, you have the repository on your computer.
You see the remote url with this command:
`git remote -v`

And you see all branches with this command:
`git branch -a`

Make a new branch on the github website, lets call it "user".
In this directory, make a Python file which defines a function.
This function can be imported for other applications.

Now look if the branch is listed on your computer:
`git branch -a`

You see that it is not listed. This is because we did not fetch the latest information from the github project. We can do this by using:
`git fetch`

Now run `git branch -a` again, and the branch is listed.

Switch to the branch using:
`git switch -c user --track origin/user`

Make a new directory:

`mkdir w-dir`

and a Python file, which uses the function in 


