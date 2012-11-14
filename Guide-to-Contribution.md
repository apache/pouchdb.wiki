So you want to contribute some code to PouchDB? awesome, here is where you can get some help getting started. The first step is to fork the PouchDB repository and clone it (you will also want to add a remote to point to the pouchdb repo):

    $ git clone git@github.com:myname/pouchdb.git
    $ git remote add pouchdb https://github.com/daleharvey/pouchdb.git

Once you have done that, you should make sure you can run the current test suite. There is a page documenting how to do that: https://github.com/daleharvey/pouchdb/wiki/Running-and--Writing-Tests

Now, if there isnt an issue open about the change you are making, it is usually best to open one. This makes sure that you dont spend time working on something that someone else is already working on and that if anyone has looked at this issue before they can give you some guidance.

Once you have an issue, create a new branch for that issue:

    $ git checkout -b 121-issue-keyword master 

For almost all functional changes, fixing a bug or adding a new feature, you should almost always write a test that highlights the bug / feature. This makes sure that 1. you know when it works! and 2. that we dont break it in future. It also helps explain what your code is supposed to do.

Now you have written your test and your code, add the files you have changed and commit with a relevant commit message and a pointer to the issue

    $ git add src/afile.js
    $ git commit -m "#121 - A brief description of what I changed"
    $ git push origin 121-issue-keyword

Then visit your home page on github and submit your pull request. 

When your pull request is submitted, the tests will run and you can check their status from the pull request page, dont worry if the tests fail, they do that sometimes. Someone with merge access to the repository will review your code and merge it or give you some feedback for things to change. If you want a particular person to look at the code then feel free to @ping their username, if you dont get any comments within a day or so then feel free to ping / email / shout at the committers. 

If you need to make changes to your commit, make sure you are on its branch. Make any changes you need, make sure your branch is up to date with the latest PouchDB changes.

    $ git fetch pouchdb
    $ git merge pouchdb master 

(if you want to generate cleaner commit messages by rebasing and force pushing, that is fine) Then push your updated branch again, the pull request will automatically update. 

    $ git log 
    # Just checking that the changes are sensible
    $ git push origin 121-issue-keyword

All Done! thanks for contributing :)