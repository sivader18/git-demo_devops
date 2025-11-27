Git Commands are written here:
------------------------------------------------------------
1) git init 
    --it initalizes a empty git repository

2) git status
   --it gives the information of the which branch your in,
   how many commits have been made,how many tracked or untracked files are there

3) git checkout -b dev
   --creating a new branch "dev" from the main branch

4) git checkout -b master 
   --switching from any branch to master branch

5) git add file_name.py
  --to add files from untracked to tracked 

6) git commit -m "message"
  --commiting the files to the branch with message

7) git restore filename
  -- it restores the deleted file , when someone deletes the files accidently.
     we use restores command to get back

8) git restore --staged filename
  --when we added files accidently from untracked to the staging,and we want 
    revert back from staging to the untracked we use this command