### **Animator Controller and GIT**

* Changes in animator controller is not reflected in git unless u save the scene. therefore save the scene to pass the scene changes and animator controller changes to GIT

### **Github Merge Conflict**

The conflicted files are 'Editor Build Settings', 'Editor User Settings' and 'Project Settings'. Whenever a push is made, make sure the build settings, project settings and editor settings are not pushed. If these changes are to be pushed, do the following:

1.  merge the branch to main before the changes in build and user settings are made.
2. Create a new branch with the same name and a v2 suffix at the end. eg, s_2PredatorV2
3. Make the build settings/user settings/project settings changes. Push it.

FIX:

while pushing the files, make sure the build settings, user settings and project settings files are not pushed. If found before commiting, select these files and discard them from the commit. Push the rest.