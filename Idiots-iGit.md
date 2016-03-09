Git should be easy but I still get into the basic mode oh shit what do I do now. So here are few simple steps I decided to write down.

I am assuming you are interested in pulling some existing code and then working on it. So,

1. Clone the workspace to your local disk.
```
git clone https://smajee@github.org/path/repo.git
```
1. Create some new directory and files
```
   git add newdir
   git add newdir/* // to add all files under it
   git add newdir/foo.go  // one single file
```
1. The next step is to commit 
```
git commit -m "my first commit, yeah!"
```
1. It is good to check what all are going to commit.
```
git status
git diff  // for full diff of all changes
```
For just the name of files
```
git diff --names-only
```
1. Things look okay so lets push this
```
git push origin master 
git push -f origin master
```
Sometimes there could be conflict or your buddy may have checked in before you, so you must pull the new changes.
```
git pull

```
if you want to ignore all local changes then,
```
git reset --hard HEAD
git pull

If there are local untracked files that you want to ignore,

git clear -xdf
```

```
make sure to merge any conflicts and then again push