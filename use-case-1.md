PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git diff
diff --git a/my-html.html b/my-html.html
index 783b0da..1626599 100644
--- a/my-html.html
+++ b/my-html.html
@@ -7,6 +7,6 @@
 </head>
 <body>
     <h1>Testing my first file</h1>
-    
+        <h2>Lorem ipsum dolor sit amet consectetur adipisicing elit. Consequatur, itaque!</h2>
 </body>
 </html>
\ No newline at end of file
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git add -A
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git status
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   .gitignore
        modified:   my-html.html

PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git commit -am "Added git ignore file"
[master 8e765a4] Added git ignore file
 2 files changed, 2 insertions(+), 1 deletion(-)
 create mode 100644 .gitignore
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git status
On branch master
nothing to commit, working tree clean
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git log --online
fatal: unrecognized argument: --online
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git log --oneline
8e765a4 (HEAD -> master) Added git ignore file
6bfa18b Im commiting my all files
6a60592 Im commiting my first git html file
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git remote add origin https://github.com/<USER_NAME>/<folder_name>.git  
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> gh --version                                                          
gh version 2.90.0 (2026-04-16)
https://github.com/cli/cli/releases/tag/v2.90.0
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> winget install --id GitHub.cli
Found an existing package already installed. Trying to upgrade the installed package...
Found GitHub CLI [GitHub.cli] Version 2.106.0
This application is licensed to you by its owner.
Microsoft is not responsible for, nor does it grant any licenses to, third-party packages.
Downloading https://github.com/cli/cli/releases/download/v2.106.0/gh_2.106.0_windows_amd64.msi
  ██████████████████████████████  14.7 MB / 14.7 MB
Successfully verified installer hash
Starting package install...
Successfully installed
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> gh --version
gh version 2.106.0 (2026-11-25)
https://github.com/cli/cli/releases/tag/v2.106.0
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> gh auth login
? Where do you use GitHub? GitHub.com                                                                                                                                                                                      
! Did you know that expiring tokens can be requested with --expiring? Read more at https://gh.io/gh-expiring-tokens                                                                                                        
? How would you like to authenticate GitHub CLI? Login with a web browser                                                                                                                                                  
? What is your preferred protocol for Git operations on this host? HTTPS                                                                                                                                                   
                                                                                                                                                                                                                           
! One-time code (6BC7-0C3F) copied to clipboard                                                                                                                                                                            
Press Enter to open https://github.com/login/device in your browser...                                                                                                                                                     
✓ Authentication complete.
- gh config set -h github.com git_protocol https
✓ Configured git protocol
✓ Logged in as msadeedashraf
! You were already logged in to this account
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> gh auth status
github.com
  ✓ Logged in to github.com account msadeedashraf (keyring)
  - Active account: true
  - Git operations protocol: https
  - Token: gho_************************************
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git status
On branch master
nothing to commit, working tree clean
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git log --oneline
8e765a4 (HEAD -> master) Added git ignore file
6bfa18b Im commiting my all files
6a60592 Im commiting my first git html file
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git remote -v
origin  https://github.com/<USER_NAME>/<folder_name>.git (fetch)
origin  https://github.com/<USER_NAME>/<folder_name>.git (push)
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> gh auth status
github.com
  ✓ Logged in to github.com account msadeedashraf (keyring)
  - Active account: true
  - Git operations protocol: https
  - Token: gho_************************************
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git remote remove origin
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git remote -v
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> gh repo create --source=. --private --remote=origin --push
✓ Created repository msadeedashraf/FSWD-GitHub-Nov-2026-pm on github.com
  https://github.com/msadeedashraf/FSWD-GitHub-Nov-2026-pm
✓ Added remote https://github.com/msadeedashraf/FSWD-GitHub-Nov-2026-pm.git
Enumerating objects: 11, done.
Counting objects: 100% (11/11), done.
Delta compression using up to 24 threads
Compressing objects: 100% (9/9), done.
Writing objects: 100% (11/11), 1.09 KiB | 279.00 KiB/s, done.
Total 11 (delta 3), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (3/3), done.
To https://github.com/msadeedashraf/FSWD-GitHub-Nov-2026-pm.git
 * [new branch]      HEAD -> master
branch 'master' set up to track 'origin/master'.
✓ Pushed commits to https://github.com/msadeedashraf/FSWD-GitHub-Nov-2026-pm.git
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git remote -v
origin  https://github.com/msadeedashraf/FSWD-GitHub-Nov-2026-pm.git (fetch)
origin  https://github.com/msadeedashraf/FSWD-GitHub-Nov-2026-pm.git (push)
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> gh repo view --web
Opening https://github.com/msadeedashraf/FSWD-GitHub-Nov-2026-pm in your browser.
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git status
On branch master
Your branch is up to date with 'origin/master'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        test.md

nothing added to commit but untracked files present (use "git add" to track)
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git add .\test.md
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git commit -m "Added my test.md after GitHub initial upload"
[master a5cdd0f] Added my test.md after GitHub initial upload
 1 file changed, 1 insertion(+)
 create mode 100644 test.md
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm> git push                                                    
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 24 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 341 bytes | 341.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/msadeedashraf/FSWD-GitHub-Nov-2026-pm.git
   8e765a4..a5cdd0f  master -> master
PS D:\CBC\SEProject\FSD-APR-20226\10-GitHub\FSWD-GitHub-Nov-2026-pm>   