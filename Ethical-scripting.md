_Disclaimer: I am no ethicist, so these are just my opinions on ethical scripting. Feedback welcome!_

Here are some thoughts on what sort of scripts can be written with a good feeling, for the benefit of humanity. These thoughts apply in the context of the jamp project in particular.

## The script is for the script user's benefit
The scripts are written for the benefit of the users that use them. Their benefits must be visible and accepted by the user.

This means that the script must be understandable by the user, in order for them to understand what the benefit of the script is. In this spirit, shareable scripts should be liberally commented and reasonably short (files of less than 300 lines is a good guideline, comments and whitespace included.) Associated documentation such as the script usage notes should also be well explained and written in simple, clear language.

Further, as the script is running, it should also ensure it's actions are for the benefit of the user. For example, if a script is about to make a network request, it should confirm with the user that they want to make the network request before proceeding. Similarly, if the script is about to make changes to the filesystem, especially changes that affect the user's own directories, the script should let the user know what these changes will be and confirm that the user would like to make such changes.

In essence, the script is acting on the user's behalf and should not take any action that the user would not do themselves.