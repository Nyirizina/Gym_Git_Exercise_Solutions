# Exercise 1 for git
-> following are the git commands used.
# creating a folder and opening of folder:
Manzi@DESKTOP-FU2K2FN MINGW64 ~
$ cd desktop

Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop
$ mkdir bundle_exercise_1

Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop
$ cd bundle_exercise_1

Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1
$ code .

Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1
$

# git intialization and also manipulating the git library
Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1
$ git init
Initialized empty Git repository in C:/Users/Manzi/Desktop/bundle_exercise_1/.git/

Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1 (master)
$ git branch -m master main

Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1 (main)
$ git add README.md
Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1 (main)
$ git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README.md


Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1 (main)
$ git commit -m "adding a README.md"
[main (root-commit) df1ab40] adding a README.md
 1 file changed, 28 insertions(+)
 create mode 100644 README.md


Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1 (main)
$ git remote add origin https://github.com/Nyirizina/Gym_Git_Exercise_Solutions.git


Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1 (main)
$ git branch -M main


Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1 (main)
$ git push -u origin main
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 4 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 508 bytes | 127.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/Nyirizina/Gym_Git_Exercise_Solutions.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.

Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1 (main)
$ git branch dev

Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1 (main)
$ git branch
  dev
* main

Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1 (main)
$ git checkout dev
M       README.md
Switched to branch 'dev'

Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1 (dev)
$ git branch test

Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1 (dev)
$ git branch
* dev
  main
  test

Manzi@DESKTOP-FU2K2FN MINGW64 ~/desktop/bundle_exercise_1 (dev)
$ git branch -d test
Deleted branch test (was df1ab40).


