How to use Phabricator code reviewEdit this section
The source code of aui must be reviewed before committing to the repository.
The test code is not mandatory.

Edit this section
Steps:
cd aui, aliplatform or elephant-secure
git pull
change the file
commit the change, but don't push it to the the remote repository
arc diff
the first time to run this command, it will ask you to install CERTIFICATE, just run arc install-certificate and do what it asks
arc diff
Usage Exception: YOU NEED TO INSTALL A CERTIFICATE TO LOGIN TO PHABRICATOR

You are trying to connect to 'http://192.168.9.155:8155/api/' but do not have a certificate installed for this host. Run:

      $ arc install-certificate

...to install one.
it will request you to add reviewers, a sample is provided here
  GNU nano 2.2.6                    File: /tmp/edit.1iucaozhkgn4w0kk/new-commit                                               

Fix Bug #123

Summary: Fix BUG #123

Test Plan: aui_xxx_test.py

Reviewers: vis.lan, davy.wu  

CC:

multiple reviewers can be added, separated by comma and space
 
When finish edit, it will ask
Do you want to mark this file as binary and continue? [Y/n]

You have to set 'n' if it is source code , otherwise Reviewer can not see the source code.
 
note
arc diff GBK file need to add encoding option
Diff GBK file use: arc diff --encoding GBK
Modify a existed diff D1: arc diff --update D1 --encoding GBK
 
Change the default editor: arc set-config editor "vi" 
And you can check the config with: arc set-config --show
the reviewer should go to Phabricator server http://192.168.9.155:8155/
check "Revisions Waiting on You" on the front page

click the item to review
after the revision is accepted by the reviewer, you can commit the change
if the you need to commit the change to git directly, just "git push origin master:master". Note. the master branch of aui can only be committed to P4
if you need to commit to P4 (the master branch of aui), please use P4V to commit, after the commit in P4, you can remove the change in git repository by "git reset --hard origin/master"
------
https://secure.phabricator.com/book/phabricator/article/arcanist_quick_start/