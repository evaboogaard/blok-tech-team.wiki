# Git strategy

## Version control
Version control is a system that keeps track of changes in files over a period of time. There are many advantages to using version control, for example you can easily retrieve older versions, compare new versions with old versions, see who last modified something to the project, etc. There are different types of version control, but we will using a Distributed Version Control Systems (DVCSs), specifically Git(hub). In a DVCS you can not only view the latest changes, but you can retrieve the history of the entire repository. If a server fails, any of the client repositories can be copied to the server for recovery. Each clone is actually a full backup of all data.

## Git merge strategy



## Git commit messages
### The seven rules of a great Git commit message
1. Separate subject from body with a blank line
1. Limit the subject line to 50 characters
1. Capitalize the subject line
1. Do not end the subject line with a period
1. Use the imperative mood in the subject line
1. Wrap the body at 72 characters
1. Use the body to explain what and why vs. how

More info about these rules: [How to Write a Git Commit Message](https://cbea.ms/git-commit/)


### Gitmoji
We are going to use [gitmoji](https://gitmoji.dev/) when writing our commit messages. At a glance you can see what the change is that has been made, and the subject line behind it serves as support. Here are the main emojis we use and what they mean:

:fire: ```:fire:``` Remove code or files.

:bug: ```:bug:``` Fix a bug.

:sparkles: ```:sparkles:``` Introduce new features.

:memo: ```:memo:``` Add or update documentation.

:lipstick: ```:lipstick:``` Add or update the UI and style files.

:tada: ```:tada:``` Begin a project.

:white_check_mark: ```:white_check_mark:``` Add, update, or pass tests.

:rotating_light: ```:rotating_light:``` Fix compiler / linter warnings.

:construction: ```:construction:``` Work in progress.

:see_no_evil: ```:see_no_evil:``` Add or update a .gitignore file.

:package: ```:package:``` Add or update compiled files or packages.