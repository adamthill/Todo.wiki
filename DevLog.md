##2015-08-31##
Following instructions here to add GSON to project:
http://blog.ajduke.in/2013/07/28/getting-started-with-google-gson/
(actually, just copied the compile line; didn't need to add repositories).

We got the read/write working from DataProvider class.  We didn't need to add any extra code - GSON was able to map our class to JSON as is.

Next up will be interfacing with the view to grab real data.

## 2015-08-24 ##
Created DataProvider and List class to facilitate saving/reading files.  Looking into stringifying and parsing JSON.  Potential resource to check out: [Use Gson to work with JSON in your Android apps](http://www.techrepublic.com/blog/software-engineer/use-gson-to-work-with-json-in-your-android-apps/)

Changes pushed to AdamBranch on GitHub.

## 2015-07-27 ##
We wrote a simple JSON object to file in the group session, but we couldn't find it in the Android File Explorer.  After most people left, I read the file and displayed the content as a Toast.  Our file save had worked.  Later, I searched the internet for an answer to why we couldn't see the file.  As it turned out, Android File Explorer does not have root access to the device so it cannot see the files.


## 2015-07-20 ##
###Next feature - Persisting Data###

1. Save to file as JSON
  * UI needs a save button
  * UI needs a way to add new list items
2. Read from file

_Filename: ‘TodoLists.js'_


###JSON Structure###
####List object####
`{ title: ‘list’, items: [item objects] }, …] }`
####Item object####
`{ itemText: ‘item1’, isDone: false }`






## 2015-04-13 ##
Learned about merge conflicts with git.  Now that we have all forked the repo, if we develop in our own branches, it will make rebasing the repo easier.  All new features will be created in a local branch.  Android Studio can create and switch branches under VCS -> Git -> Branches.

Started (loosely) following [this tutorial](http://www.mysamplecode.com/2012/07/android-listview-checkbox-example.html) to create a replacement for using simple_list_item_1.  The goal is to get a list item preceded by checkbox.

Next time: Need to finish up the code to use our new stuff.


## 2015-04-06 ##
Our goal is to get a custom list view working with hard-coded data.  The data right now consists of a list item and a checkbox.  We created a singleton MockDataProvider to replace the ArrayList<String> hardcoded in the main activity.  This might be a useful class later for testing, or it might just be throw away.

Next time: Start working on the presentation