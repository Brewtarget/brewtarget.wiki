Below are basic guidelines of how to use Git with Gitorious. The content is derived from [here](http://qt-jambi.org/developers/merge_requests).

# Brewtarget

Brewtarget maintains a repository whose master branch is always in a releasable state. To add a feature to brewtarget, [create a clone](https://gitorious.org/brewtarget) of its repository into your own private repository. Then, create exactly one branch per feature you want to add. It will be merged back to the brewtarget repository using Gitorious' merge request system.

# Git

If you have never used git before, you need to read [Understanding Git Conceptually](http://www.sbf5.com/~cduan/technical/git/). It is a concise and well-written document about how git operates.

First, please `cd` to your local brewtarget git repository and run

    $ ./setupgit.sh

This script sets up the brewtarget git repository to conform with our policies about the code within.

Next, set up a really useful alias for viewing your repository by placing the following in `~/.gitconfig`.

    [alias]
       lg = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative
Then, `git lg` will display a nicely-formatted graph of your local repository.

If I don't have a personal clone of the brewtarget repository, I'd [make it](https://gitorious.org/brewtarget). Let's say it's at `git@gitorious.org:~me/brewtarget/my-brewtarget.git`. To get a working copy on my machine:

    git clone git@gitorious.org:~me/brewtarget/my-brewtarget.git ~/brewtarget
    git remote add upstream git://gitorious.org/brewtarget/brewtarget.git

will copy the repository to my local folder `~/brewtarget` and start me out in the `master` branch. Never make changes to this branch since it is "owned" by the upstream brewtarget repository. The second command adds the alias `upstream` which points to the brewtarget repository.

Now, I create exactly one branch per feature that I want to add or bug I wanted to fix. Supposing I have 2 features in mind:

    cd ~/brewtarget
    git fetch upstream
    git branch feature1 upstream/master
    git branch feature2 upstream/master

This creates 2 branches in my local repository, starting from the upstream `master` branch (you should always initialize new branches from `upstream/master` and run `git fetch upstream` before doing so). To start working on feature1:

    git checkout feature1

and then modify files until I get tired of working on this feature. At that point:

    git commit -a -m 'Some message talking about what I just did.'
    git push origin feature1

The first command makes a commit object in the local repository and saves the work. The second uploads those changes back to the `origin` , which is an alias for the place you cloned from (`git@gitorious.org:~me/brewtarget/my-brewtarget.git ~/brewtarget`).  Now, you are free to continue working on `feature2`:

    git checkout feature2

This changes the files in your local directory to match the `feature2` branch. Now, you can edit, commit, and push just like you did with `feature1`.

You can also branch from upstream/master and check it out at the same time with 
    
    git checkout -b feature3 upstream/master

When you are done with your feature1, you might want it merged back upstream. To do this, first bring your branch up-to-date with upstream/master with a rebase:

    git checkout feature1
    git fetch upstream
    git rebase upstream/master

This may require you to [resolve some conflicts](http://blog.wuwon.id.au/2010/09/painless-merge-conflict-resolution-in.html) that have occured, though usually they should be trivial. When this is done, push your branch to your personal clone and request a merge of that branch to upstream/master through the Gitorious web interface.

# Merge Requests

Gitorious Merge Requests are a mechanism for code review. A merge request is a staging area for others to view your changes and provide feedback. In the Brewtarget project, a merge request can have one of several "statuses":

1. New (request has not been viewed)
1. Reviewing (request is being reviewed by another team member)
1. Revise and Resubmit (request has been reviewed and needs more work before merging)
1. Rejected (request has been reviewed and will not be merged)
1. Updated (author has made changes to the request for further review)
1. Staged for Merge (review found no issue, and request will be merged)
1. Merged (request has been merged into the baseline)

A Brewtarget team member other than the author must review each request. The reviewer will inspect the code changes after moving the status to *Reviewing*. The reviewer will then provide comments and move the status to *Revise and Resubmit*, *Rejected*, or *Staged for Merge*. If further work is required (as denoted by *Revise and Resubmit*), the author should make the changes, update the request, and move the status to *Updated*.

The process repeats until the status is either *Rejected* or *Staged for Merge*. If the status is *Staged for Merge*, the Brewtarget lead developer will merge the change to the baseline and move it to *Merged*.

Please note that once a merge request is created, you should not merge any changes from any other branch into the request branch. This makes merge requests dependent on each other, which can get very messy. You may rebase onto the current upstream/master, but only if absolutely necessary to complete the change. If changes are required, simply continue work on the request branch independently of your other branches.

# Some tools
One of the things I have been having a problem with is remembering what branch I am before I start editing files. I found [this](https://github.com/olivierverdier/zsh-git-prompt) for zsh and a [port](https://github.com/magicmonty/bash-git-prompt) to bash. There are a lot of different canned prompts like these, but I liked the brevity (I do not like my prompt to be 2+ lines long) and the easy customization.

A subversion user's [guide](http://git.or.cz/course/svn.html) to git provides a useful cheat sheet for those used to svn but not so much git.

A very nice guide to [conflict](http://blog.wuwon.id.au/2010/09/painless-merge-conflict-resolution-in.html) resolution, since I seem to get a lot of conflicts, particularly when playing with the UI files. If you are a vim junky like I am, use vimdiff and this [guide](http://vim.wikia.com/wiki/A_better_Vimdiff_Git_mergetool) to explain the display.