# Local TM Environment Setup

## Table of Contents

- [Clone main TM repo to your local environment](#clone-main-tm-repo-to-your-local-environment) 
- [Run setup scripts](#navigate-into-the-new-tm-directory-and-run-the-setup-scripts) 
- [Create your development branches in the main TM repo](#create-your-development-branches-in-the-main-tm-repo) 
- [Create your development branches in a submodule](#create-your-development-branches-in-a-submodule) 
- [Push your changes to GitHub](#push-your-changes) 
- [Keep your working copies in synch](#keep-your-local-repository-and-submodules-up-to-date) 


### Clone main TM repo to your local environment

```bash
~/GitRepo/WebstormProjects/tekgirl77 
  $ git clone git@github.com:TeamMentor/TM.git
  Cloning into 'TM'...
  remote: Counting objects: 256, done.
  remote: Compressing objects: 100% (39/39), done.
  remote: Total 256 (delta 17), reused 0 (delta 0), pack-reused 214
  Receiving objects: 100% (256/256), 28.14 KiB | 0 bytes/s, done.
  Resolving deltas: 100% (123/123), done.
  Checking connectivity... done.
```

### Navigate into the new /TM directory and run the setup scripts

- This will be our main repo which contains all of the submodules:

    ```bash
    $ cd TM
    ```

- The *npm_install.sh* script will initialize and fetch all submodule repos, as well as run *node package manager (npm) install* on them to ensure all dependencies are installed and registered with node.  

    ```bash
    $ cat npm_install.sh 
    #!/usr/bin/env bash

    git submodule init
    git submodule update

    cd code

    function npm_Install() {
      echo Running npm install on folder: $1
      cd $1
      npm install
      cd ..
    }

    npm_Install TM_GraphDB
    npm_Install TM_Shared
    npm_Install TM_Website
    cd ../build
    npm_Install TM_4_0_JSON_Data
    ```

  - Here is a snippet of the typical stdout when running the *npm_install.sh* script:

        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM
          $ bin/npm_install.sh 
          Submodule 'TM_4_0_JSON_Data' (git@github.com:TeamMentor/TM_4_0_JSON_Data.git) registered for path 'build/TM_4_0_JSON_Data'
          Submodule 'code/TM_4_Flare' (git@github.com:TeamMentor/TM_Flare.git) registered for path 'code/TM_Flare'
          Submodule 'TM_4_0_GraphDB' (git@github.com:TeamMentor/TM_GraphDB.git) registered for path 'code/TM_GraphDB'
          Submodule 'code/TM_4_Jade' (git@github.com:TeamMentor/TM_Jade.git) registered for path 'code/TM_Jade'
          Submodule 'code/TM_Shared' (git@github.com:TeamMentor/TM_Shared.git) registered for path 'code/TM_Shared'
          Submodule 'code/TM_4_Static' (git@github.com:TeamMentor/TM_Static.git) registered for path 'code/TM_Static'
          Submodule 'code/TM_Website' (git@github.com:TeamMentor/TM_Website.git) registered for path 'code/TM_Website'
          Submodule 'config/SiteData_TM_4' (git@github.com:TMClients/SiteData_TM.git) registered for path 'config/SiteData_TM'
          Submodule 'Lib_Docs-json' (git@github.com:TMContent/Lib_Docs-json.git) registered for path 'data/Lib_Docs-json'
          Submodule 'Lib_UNO' (git@github.com:TMContent/Lib_UNO.git) registered for path 'data/Lib_UNO'
          Submodule 'Lib_UNO-json' (git@github.com:TMContent/Lib_UNO-json.git) registered for path 'data/Lib_UNO-json'
          Submodule 'TM_QA' (git@github.com:TeamMentor/TM_QA.git) registered for path 'qa/TM_QA'
          Cloning into 'build/TM_4_0_JSON_Data'...
          remote: Counting objects: 210, done.
          remote: Total 210 (delta 0), reused 0 (delta 0), pack-reused 210
          Receiving objects: 100% (210/210), 33.43 KiB | 2.00 KiB/s, done.
          Resolving deltas: 100% (107/107), done.
          Checking connectivity... done.
          Submodule path 'build/TM_4_0_JSON_Data': checked out '8da9592ead888edd53fb4032a5dd7bb8c9e59436'
          Cloning into 'code/TM_Flare'...
          remote: Counting objects: 64, done.
          remote: Total 64 (delta 0), reused 0 (delta 0), pack-reused 64
          Receiving objects: 100% (64/64), 13.14 KiB | 0 bytes/s, done.
          Resolving deltas: 100% (31/31), done.
          Checking connectivity... done.
          Submodule path 'code/TM_Flare': checked out '6c6bdc6c9f93baf0a93114021303e96897a7031f'
          ...
        ```

### Create your development branches in the main TM repo

- First, let's checkout the **Dev** branch within our main TM repo.  We are going to use the *--track* parameter upon our **first** checkout of this branch, to make sure our new local **Dev** branch is tracking to it's remote counterpart:

  ```bash
  ~/GitRepo/WebstormProjects/tekgirl77/TM 
    $ git checkout --track remotes/origin/Dev
    M   code/TM_Flare
    M   code/TM_GraphDB
    M   code/TM_Jade
    M   code/TM_Static
    M   code/TM_Website
    M   config/SiteData_TM
    M   qa/TM_QA
    Branch Dev set up to track remote branch Dev from origin.
    Switched to a new branch 'Dev'
  ```

  ```bash
  ~/GitRepo/WebstormProjects/tekgirl77/TM 
    $ git status
    On branch Dev
    Your branch is up-to-date with 'origin/Dev'.
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git checkout -- <file>..." to discard changes in working directory)

      modified:   code/TM_Flare (new commits)
      modified:   code/TM_GraphDB (new commits)
      modified:   code/TM_Jade (new commits)
      modified:   code/TM_Static (new commits)
      modified:   code/TM_Website (new commits)
      modified:   config/SiteData_TM (new commits)
      modified:   qa/TM_QA (new commits)

    no changes added to commit (use "git add" and/or "git commit -a")
    ```

  - You can see the submodules need to be updated to be in synch with the **Dev** branch that we are now on.  You will read a bit more detail on this in the section below about [keeping your working copies in synch](#keep-your-local-repository-and-submodules-up-to-date)

  - For now, we will simply run the *git submodule update* command to synch them up:

        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM 
          $ git submodule update --recursive
          Submodule path 'code/TM_Flare': checked out 'a7d98d7b0164f183c4a745459e77bbbe5e9d73b4'
          Submodule path 'code/TM_GraphDB': checked out 'c1191396c5e77ee50e9f5732795eabcfed9c26a5'
          Submodule path 'code/TM_Jade': checked out '5f11fac01ef4b011bf45211d1a73866e6e809fd3'
          Submodule path 'code/TM_Static': checked out 'bd6eef45c1c05304daa4c02246147ca911ade13e'
          Submodule path 'code/TM_Website': checked out 'ae391be43a08838fcb35da4d4ee9a0631053fb2d'
          Submodule path 'config/SiteData_TM': checked out '5a2fe18c6924b2ee2d8777750acb3207742f76ea'
          Submodule path 'qa/TM_QA': checked out 'ed430a55532098403c0cc7c4b638554c71030883'
        ```

        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM 
          $ git status
          On branch Dev
          Your branch is up-to-date with 'origin/Dev'.
          nothing to commit, working directory clean
        ```

- Next we will create our own **Dev_[name]** working branch:

    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM 
      $ git checkout -b Dev_Salle
      Switched to a new branch 'Dev_Salle'
    ```
    - Since this **Dev_[name]** branch will be in synch with both the local and remote copies of the **origin/Dev** branch that we just fetched and created locally, this will help to control and isolate your local working copy.  

    - If you are going to do work in the main TM repo, then your next step would be to create an **Issue_[nn]** branch here:

        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM 
          $ git checkout -b Issue_100_some_description_here
          Switched to a new branch 'Issue_100_some_description_here'
        ```

        - The *git branch* command now shows all of our branches we have either cloned or created locally so far:
            ```
            ~/GitRepo/WebstormProjects/tekgirl77/TM 
              $ git branch
                Dev
                Dev_Salle
              * Issue_100_some_description_here
                master
            ```

        - You can list all local and remote branches on the main repo or any submodule by using the *-a* switch. To show what commit they are at, add the *-v* switch as well.  Notice the three **Dev** branches we just created (**Dev**, **Dev_[name]**, and **Issue_[nn]**) are all in synch, at the same commit:

            ```bash
            ~/GitRepo/WebstormProjects/tekgirl77/TM 
              $ git branch -av
                Dev                                        3a02156 Merge pull request #2 from tekgirl77/Dev
                Dev_Salle                                  3a02156 Merge pull request #2 from tekgirl77/Dev
              * Issue_100_some_description_here            3a02156 Merge pull request #2 from tekgirl77/Dev
                master                                     6165d13 updating master with fix for #864
                remotes/origin/CR.Beta.11                  6165d13 updating master with fix for #864
                remotes/origin/Dev                         3a02156 Merge pull request #2 from tekgirl77/Dev
                remotes/origin/HEAD                        -> origin/master
                remotes/origin/Issue_618_Flare_Wired       e65472c added tool to do checkout of branch in all repos, updated commit
                remotes/origin/Issue_859_Config_Refactor   17036bb updated to latest commit
                remotes/origin/master                      6165d13 updating master with fix for #864
                remotes/upstream/Dev                       3a02156 Merge pull request #2 from tekgirl77/Dev
                remotes/upstream/Dev_Salle                 3a02156 Merge pull request #2 from tekgirl77/Dev
                remotes/upstream/Issue_859_Config_Refactor 17036bb updated to latest commit
                remotes/upstream/master                    6165d13 updating master with fix for #864
            ```

### Create your development branches in a submodule 

- To view the relative path to all submodules including their current status, from our main /TM repo use the *git submodule status --recursive* command:

    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM/code 
      $ git submodule status --recursive
       00be9cd41f5d101f0d9b57828e829b5e505022e4 ../build/TM_4_0_JSON_Data (heads/master)
       b5eaf460284771ebff43b932f3f34eb20824e053 TM_Flare (heads/Dev)
       ba706ca08deb96c09e2a8ed2f71a858e6ddddb30 TM_GraphDB (4.0.1-4-gba706ca)
       5f11fac01ef4b011bf45211d1a73866e6e809fd3 TM_Jade (heads/Dev)
       eb5d7e361ac72cdaee514c3e49922e9d29a1b13d TM_Shared (heads/master)
       7baed52cbbec13aa203c7cc993c91ffc23092a57 TM_Static (heads/master)
       1e3032d1d4bfb93f23a7ddae5052312a88508690 TM_Website (CR.Beta.11)
       be6b8dc7910b03b0633ff5f58c11f7e6009e3787 ../config/SiteData_TM (heads/master)
       5286dbd12f0e6118db3946980d2fae8056343b56 ../data/Lib_Docs-json (heads/master)
       62511d89212260ae02ee183ff22b1dfc15ec8756 ../data/Lib_UNO (heads/master)
       c10d4b6bc634f151820e2264ca98eee46b57fa28 ../data/Lib_UNO-json (heads/master)
       f419718b9822a7d09d099f8f0c2595f1598cefab ../qa/TM_QA (4.0.1-6-gf419718)
    ```

- Navigate to the submodule you would like to work on within your local cloned environment: 
    
    ```bash
    $ cd code/TM_Flare
    ```

- Checkout the **Dev** branch, if one exists, in the remote project repository. Remember, since this is the **first** checkout of a remote branch, we will use the *--track* parameter to make sure our new local **Dev** branch is tracking to it's remote counterpart:
    
    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM/code/TM_Flare 
      $ git checkout --track remotes/origin/Dev
      Branch Dev set up to track remote branch Dev from origin.
      Switched to a new branch 'Dev'
    ```

  - Remember, you can list all local and remote branches on the main repo or any submodule by using the *-a* switch. To show what commit they are at, add the *-v* switch:
        
        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM/code/TM_Flare 
          $ git branch -av
          * Dev                                           b5eaf46 working on navigate for editor interface #817
            master                                        6c6bdc6 updated links to remove '/static'
            remotes/origin/Dev                            b5eaf46 working on navigate for editor interface #817
            remotes/origin/HEAD                           -> origin/master
            remotes/origin/Issue_99_some_description_here 05f8773 Testing github workflow
            remotes/origin/master                         6c6bdc6 updated links to remove '/static'
        ```
  - To verify which branches are tracking to which remote branches, you can use the *git remote show origin* command:
    
    ```bash
    $ git remote show origin
    * remote origin
      Fetch URL: git@github.com:TeamMentor/TM_Flare.git
      Push  URL: git@github.com:TeamMentor/TM_Flare.git
      HEAD branch: master
      Remote branches:
        Dev                                                tracked
        Dev_Lucy                                           tracked
        Issue_618_Flare_Wired                              tracked
        master                                             tracked
        refs/remotes/origin/Issue_99_some_description_here stale (use 'git remote prune' to remove)
      Local branches configured for 'git pull':
        Dev    merges with remote Dev
        master merges with remote master
      Local refs configured for 'git push':
        Dev    pushes to Dev    (up to date)
        master pushes to master (up to date)
     ````

- Next create your own **Dev_[Name]** branch:
    
    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM/code/TM_Flare
      $ git checkout -b Dev_Salle
      Switched to a new branch 'Dev_Salle'
    ```

- And finally create your **Issue_[nn]** branch:
    
    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM/code/TM_Flare 
      $ git checkout -b Issue_99_some_issue_description
      Switched to a new branch 'Issue_99_some_issue_description'
    ```
    
    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM/code/TM_Flare 
      $ git branch
        Dev
        Dev_Salle
      * Issue_99_some_issue_description
        master
    ```
 
### Push your changes

- Now that you have modified some content in a submodule, you can review and commit your changes.

  - For the purposes of our example, we have simply added a line to the *README.md* file using VI:
        
        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM/code/TM_Flare 
          $ vim README.md 
        ```
        
        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM/code/TM_Flare 
          $ git status
          On branch Issue_99_some_description_here
          Changes not staged for commit:
            (use "git add <file>..." to update what will be committed)
            (use "git checkout -- <file>..." to discard changes in working directory)

            modified:   README.md

          no changes added to commit (use "git add" and/or "git commit -a")
        ```

- Use the various "git diff" commands to view and compare a summary of all changes: 
  
  - Either from within the submodule:
        
        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM/code/TM_Flare 
          $ git diff
          diff --git a/README.md b/README.md
          index eb5760f..0bfa785 100644
          --- a/README.md
          +++ b/README.md
          @@ -1,2 +1,3 @@
           # TM_4_Flare
           Repo to hold TM 4.x Flare files
          +
        ```

  - Or from the main TM repo to verify changes within all submodules:
        
        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM/code/TM_Flare 
          $ cd ..
        ```
        
        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM/code 
          $ git diff
          diff --git a/code/TM_Flare b/code/TM_Flare
          --- a/code/TM_Flare
          +++ b/code/TM_Flare
          @@ -1 +1 @@
          -Subproject commit b5eaf460284771ebff43b932f3f34eb20824e053
          +Subproject commit b5eaf460284771ebff43b932f3f34eb20824e053-dirty
        ```
        
        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM/code 
          $ git diff --submodule
          Submodule code/TM_Flare contains modified content
        ```

- Once you have reviewed and are satisfied with your changes, let's navigate back into the submodule directory and commit them:
    
    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM/code
      $ cd TM_Flare/ 
    ```
    
    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM/code/TM_Flare 
      $ git commit -am "Testing git workflow with submodules"
      [Issue_99_some_description_here 399e574] Testing git workflow with submodules
       1 file changed, 1 insertion(+)
    ```
    
    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM/code/TM_Flare 
      $ git status
      On branch Issue_99_some_description_here
      nothing to commit, working directory clean
    ```
 
- Once committed, push your changes as normal.  You can verify configured origin and upstream repositories using the *-v* switch:
    
    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM/code/TM_Flare 
      $ git remote -v
      origin  git@github.com:TeamMentor/TM_Flare.git (fetch)
      origin  git@github.com:TeamMentor/TM_Flare.git (push)
    ```

- Here we are pushing and naming our new **Issue_[nn]** branch to the origin location, which is our remote repository hosted on the GitHub server:

    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM/code/TM_Flare 
      $ git push origin Issue_99_some_description_here:Issue_99_some_description_here
      Counting objects: 3, done.
      Delta compression using up to 8 threads.
      Compressing objects: 100% (2/2), done.
      Writing objects: 100% (3/3), 328 bytes | 0 bytes/s, done.
      Total 3 (delta 1), reused 0 (delta 0)
      To git@github.com:TeamMentor/TM_Flare.git
       * [new branch]      Issue_99_some_description_here -> Issue_99_some_description_here
    ```

- If you change directories from the submodule back up into the main TM repo, you will notice that it sees the submodule has been modified:

    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM/code/TM_Flare 
      $ cd ../..
    ```

  - In our case we are on our **Dev_[name]** branch within the main TM repo:
    
    ```bash 
    ~/GitRepo/WebstormProjects/tekgirl77/TM
      $ git status
      On branch Dev_Salle
      Changes not staged for commit:
        (use "git add <file>..." to update what will be committed)
        (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   TM_Flare (new commits)

      no changes added to commit (use "git add" and/or "git commit -a")
    ```

- Running the *git diff --submodules* command will now display your new commit and any associated comment:
    
    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM
      $ git diff --submodule
      Submodule code/TM_Flare b5eaf46..05f8773:
        > Testing github workflow
    ```

- Since the submodules are only pointers to other repositories, updating your submodules will synch them back up with the branch you are on in the main repo:
    
    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM
      $ git submodule update
      Submodule path 'TM_Flare': checked out 'b5eaf460284771ebff43b932f3f34eb20824e053'
    ```

    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM
      $ git status
      On branch Dev_Salle
      nothing to commit, working directory clean
    ```

### Keep your local repository and submodules up-to-date

- Remember, to verify which branches are tracking to which remote branches, you can use the *git remote show origin* command:
    
    ```bash
    $ git remote show origin
    * remote origin
      Fetch URL: git@github.com:TeamMentor/TM.git
      Push  URL: git@github.com:TeamMentor/TM.git
      HEAD branch: master
      Remote branches:
        CR.Beta.11                tracked
        Dev                       tracked
        Issue_618_Flare_Wired     tracked
        Issue_859_Config_Refactor tracked
        master                    tracked
      Local branches configured for 'git pull':
        Dev    merges with remote Dev
        master merges with remote master
      Local refs configured for 'git push':
        Dev    pushes to Dev    (up to date)
        master pushes to master (up to date)
    ```

- First we will make sure we have the **Dev** branch checked out in our main TM repo so we can synch up with any changes on our remote **origin/Dev** GitHub repo:
    
    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM 
      $ git checkout Dev
      M code/TM_Flare
      M code/TM_Jade
      M code/TM_Website
      Switched to branch 'Dev'
      Your branch is up-to-date with 'origin/Dev'.
    ```

- You can see the submodules need to be synched up with our local **Dev** branch as well. Since we were on the **master** branch, we were working with a different set of submodule branches and commits.  Now that we have checked out the **Dev** TM branch, the submodules need to be updated so that the corresponding commits are checked out.  
  
  - Here is the submodule status before running the *git submodule update* to synch them up with our TM **Dev** branch.  These are the commits that were "pinned" to our **master** branch we were previously on:
        
        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM
          $ git submodule status
           00be9cd41f5d101f0d9b57828e829b5e505022e4 build/TM_4_0_JSON_Data (heads/master)
           6c6bdc6c9f93baf0a93114021303e96897a7031f code/TM_Flare (heads/master)
           ba706ca08deb96c09e2a8ed2f71a858e6ddddb30 code/TM_GraphDB (4.0.1-4-gba706ca)
           d9f8b149b0715d184e4940a1f66cf60576ccf145 code/TM_Jade (heads/master)
           eb5d7e361ac72cdaee514c3e49922e9d29a1b13d code/TM_Shared (heads/master)
           7baed52cbbec13aa203c7cc993c91ffc23092a57 code/TM_Static (heads/master)
           2a32e72f0c98d289441a05fd0f0adacaaca7c2ca code/TM_Website (CR.Beta.11-2-g2a32e72)
           be6b8dc7910b03b0633ff5f58c11f7e6009e3787 config/SiteData_TM (heads/master)
           5286dbd12f0e6118db3946980d2fae8056343b56 data/Lib_Docs-json (heads/master)
           62511d89212260ae02ee183ff22b1dfc15ec8756 data/Lib_UNO (heads/master)
           c10d4b6bc634f151820e2264ca98eee46b57fa28 data/Lib_UNO-json (heads/master)
           f419718b9822a7d09d099f8f0c2595f1598cefab qa/TM_QA (4.0.1-6-gf419718)
        ```

  - Here we will run our command to synch back up. Notice the submodules are checking out the latest commits that are "pinned" to our TM **Dev** branch:
        
        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM 
          $ git submodule update
          Submodule path 'code/TM_Flare': checked out 'b5eaf460284771ebff43b932f3f34eb20824e053'
          Submodule path 'code/TM_Jade': checked out '5f11fac01ef4b011bf45211d1a73866e6e809fd3'
          Submodule path 'code/TM_Website': checked out '1e3032d1d4bfb93f23a7ddae5052312a88508690'
        ```

  - Here is the updated *git status* now showing that we are in synch and nothing appears to be modified on our **Dev** branch or in any of the submodules yet:

        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM 
          $ git status
          On branch Dev
          Your branch is up-to-date with 'origin/Dev'.
          nothing to commit, working directory clean
        ```

  - And here is the updated *git submodule* status. Notice the three submodules that were updated previously for our **Dev** branch are now showing these updated commits and branch names:
        
        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM 
          $ git submodule 
           00be9cd41f5d101f0d9b57828e829b5e505022e4 build/TM_4_0_JSON_Data (heads/master)
           b5eaf460284771ebff43b932f3f34eb20824e053 code/TM_Flare (heads/Dev)
           ba706ca08deb96c09e2a8ed2f71a858e6ddddb30 code/TM_GraphDB (4.0.1-4-gba706ca)
           5f11fac01ef4b011bf45211d1a73866e6e809fd3 code/TM_Jade (heads/Dev)
           eb5d7e361ac72cdaee514c3e49922e9d29a1b13d code/TM_Shared (heads/master)
           7baed52cbbec13aa203c7cc993c91ffc23092a57 code/TM_Static (heads/master)
           1e3032d1d4bfb93f23a7ddae5052312a88508690 code/TM_Website (CR.Beta.11)
           be6b8dc7910b03b0633ff5f58c11f7e6009e3787 config/SiteData_TM (heads/master)
           5286dbd12f0e6118db3946980d2fae8056343b56 data/Lib_Docs-json (heads/master)
           62511d89212260ae02ee183ff22b1dfc15ec8756 data/Lib_UNO (heads/master)
           c10d4b6bc634f151820e2264ca98eee46b57fa28 data/Lib_UNO-json (heads/master)
           f419718b9822a7d09d099f8f0c2595f1598cefab qa/TM_QA (4.0.1-6-gf419718)
        ```

- Next, we will do a *git pull* to **fetch and automatically merge** any remote changes into our local working directory:
    
    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM 
      $ git pull origin Dev
      From github.com:TeamMentor/TM
       * branch            Dev        -> FETCH_HEAD
      Already up-to-date.
    ```

- Or you can choose to do a *git fetch* if you'd like to examine the changes before deciding whether to merge into your local working copy:
    
    ```bash
    (need actual example showing changes here)

    ~/GitRepo/WebstormProjects/tekgirl77/TM
      $ git fetch origin Dev
      From github.com:TeamMentor/TM
       * branch            Dev        -> FETCH_HEAD
    ```

  - After doing a *git fetch*, you will need to explicitly merge any changes into your branch:
        
        ```bash
        ~/GitRepo/WebstormProjects/tekgirl77/TM
          $ git merge (need actual example here when we have new commits)
        ```

- Now we need to synch up our **Dev_[name]** branch with any changes we just pulled into the **Dev** branch in the previous step:
    
    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM/code 
      $ git checkout Dev_Salle
    ```

    ```bash
    ~/GitRepo/WebstormProjects/tekgirl77/TM/code 
    (add example of actual changes being merged as well as ability to cherry-pick merged commits here)
      $ git merge Dev
      Already up-to-date.
    ```