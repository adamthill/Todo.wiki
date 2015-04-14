## 2015-04-13 ##
Learned about merge conflicts with git.  Now that we have all forked the repo, if we develop in our own branches, it will make rebasing the repo easier.  All new features will be created in a local branch.  Android Studio can create and switch branches under VCS -> Git -> Branches.

Started (loosely) following [this tutorial](http://www.mysamplecode.com/2012/07/android-listview-checkbox-example.html) to create a replacement for using simple_list_item_1.  The goal is to get a list item preceded by checkbox.

Next time: Need to finish up the code to use our new stuff.


## 2015-04-06 ##
Our goal is to get a custom list view working with hard-coded data.  The data right now consists of a list item and a checkbox.  We created a singleton MockDataProvider to replace the ArrayList<String> hardcoded in the main activity.  This might be a useful class later for testing, or it might just be throw away.

Next time: Start working on the presentation