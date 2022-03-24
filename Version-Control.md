# Version Control

Version Control Systems that record changes to a file or set of files over time, so you can recall specific versions later.

***

![image](https://user-images.githubusercontent.com/94062754/158822460-ec9a5d55-772f-4e13-8317-353fe40d11c0.png)


***


**Why use a VCS?**

- revert selected files back to a previous state
- revert the entire project back to a previous state
- compare changes over time
- see who last modified something that caused a problem
- who introduced an issue and when

Screwing up or losing files → easily recovered!

## GIT
We're using GIT for version control. 

***

<img width="861" alt="Schermafbeelding 2022-03-17 om 14 45 52" src="https://user-images.githubusercontent.com/94062754/158822273-a1e074ba-4496-4f6d-953b-d7e39c959454.png">


***

### About Git
The way Git thinks about its data is unique. Other systems (CVS, Subversion, Perforce, Bazaar, etc) think of the stored info as a set of files and the changes made to each file over time (delta-based version control).

Git thinks of its data more like a series of snapshots of a miniature filesystem. Every time you commit, or save the state of the project, Git ‘takes a picture’ of what all of your files look like and stores a reference to that snapshot. If files haven’t changed, Git doesn’t store the file again, just a link to the previous identical file it has already stored. Its data is seen more like a stream of snapshots.

Git is like a mini filesystem with some incredibly powerful tools built on top of it - rather than simply a VCS.

We're planning on making many, small commits. This way we won't lose any code when we might forget to save it. Whenever we close our laptops, we (try to) make a commit.

We're using the Terminal to commit files, because it's fast and we got used to it quite easily. The way you do commits using the Command Line is:

<pre><code>
1. cd directoryname
2. git pull //just to be sure, sometimes I edit my README directly from GitHub because I'm not perfect
3. git add .
4. git commit -m "message"
5. git push
</code></pre>