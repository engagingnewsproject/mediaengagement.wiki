**[Quick Guide](#quick-working-guide) | [Branching](#branching) | [Deployment Summary](#deployment-summary) | [Troubleshooting](#troubleshooting) | [Workflow Diagram](#workflow-diagram) | [Commands](#command-line)**

# Git usage

Important things to remember:

* ### Make sure you are always pulling from master.

* ### Thorough testing after big changes. Deploy in a more piecemeal manner

* ### Make sure you run `npm run production` after your development session is over (this command compiles & minifies the files for production)

* ### Only one person to push to the production.

After changes have been pushed to the [Staging Site](https://cmestaging.wpengine.com/) send a link to Kat for review.

# Quick Working Development Guide

### 1. When you take on a task:

1. Go to the applicable [Github repo](https://github.com/engagingnewsproject) and choose the issue to work on
2. Assign this issue to yourself


### 2. Create your Git Branch

##### a. If this is a critical hotfix that needs to get released immediately:

```
$ git checkout -b hotfix-[hotfix-name] stable      // creates a local branch
$ git push origin hotfix-[hotfix-name]             // makes the branch remotely available
```

##### b. If this is a new feature/improvement:

```
$ git checkout -b feature-[feature-name] master    // creates a local branch 
$ git push origin feature-[feature-name]           // makes the branch remotely available
```

##### c. If this is a non-critical bugfix:

```
$ git checkout -b bug-[bug-name] master           // creates a local branch
$ git push origin bug-[bug-name]                  // makes the branch remotely available
```

### 3. As work gets to stable stopping points or completion, push it to github:

```
$ git push origin your-branch-name                // pushes branch to github
```

### 4. When your code is ready to be reviewed:

* Go to your branch on github.com and create a new pull request to be merged into master (or stable if a hotfix).

* Drop any implementation notes into the github.com Issue and link the pull request to the github.com Issue in the Issue right sidebar.


### 5. After your code is reviewed:

* It will either be merged or comments will be left so you can finish up the issue. Go ahead and repeat from #1 while you wait for the review.

* For deployment flow, see the [Deployment Summary](https://github.com/engagingnewsproject/enp-platform/wiki/Development#deployment-summary).

# Branching

### Quick Legend

<table>
  <tr>
   <td><strong>Instance</strong>
   </td>
   <td><strong>Branch</strong>
   </td>
   <td><strong>Description, Instructions, Notes</strong>
   </td>
  </tr>
  <tr>
   <td>Stable
   </td>
   <td>stable
   </td>
   <td>Accepts merges from Working and Hotfixes
   </td>
  </tr>
  <tr>
   <td>Working
   </td>
   <td>master
   </td>
   <td>Accepts merges from Features/Issues and Hotfixes
   </td>
  </tr>
  <tr>
   <td>Features/Issues
   </td>
   <td>topic-*
   </td>
   <td>Always branch off HEAD of Working
   </td>
  </tr>
  <tr>
   <td>Hotfix
   </td>
   <td>hotfix-*
   </td>
   <td>Always branch off Stable
   </td>
  </tr>
</table>

### Main Branches

The main repository will always hold two evergreen branches:

*   `master`
*   `stable`

The main branch should be considered `origin/master` and will be the main branch where the source code of `HEAD`always reflects a state with the latest delivered development changes for the next release. As a developer, you will be branching and merging from `master`.

Consider `origin/stable` to always represent the latest code deployed to production. During day to day development, the `stable` branch will not be interacted with.

When the source code in the `master` branch is stable and has been deployed, all of the changes will be merged into `stable` and tagged with a release number. _How this is done in detail will be discussed later._

### Supporting Branches

Supporting branches are used to aid parallel development between team members, ease tracking of features, and to assist in quickly fixing live production problems. Unlike the main branches, these branches always have a limited life time, since they will be removed eventually.

The different types of branches we may use are:

*   Feature branches
*   Bug branches
*   Hotfix branches

Each of these branches have a specific purpose and are bound to strict rules as to which branches may be their originating branch and which branches must be their merge targets. Each branch and its usage is explained below.

### Feature Branches

Feature branches are used when developing a new feature or enhancement which has the potential of a development lifespan longer than a single deployment. When starting development, the deployment in which this feature will be released may not be known. No matter when the feature branch will be finished, it will always be merged back into the master branch.

During the lifespan of the feature development, the lead should watch the `master` branch (network tool or branch tool in GitHub) to see if there have been commits since the feature was branched. Any and all changes to `master` should be merged into the feature before merging back to `master`; this can be done at various times during the project or at the end, but time to handle merge conflicts should be accounted for.

`<tbd number>` represents the project to which Project Management will be tracked.

*   Must branch from: `master`
*   Must merge back into: `master`
*   Branch naming convention: `feature-<tbd number>`

### Working with a feature branch

If the branch does not exist yet (check with the Lead), create the branch locally and then push to GitHub. A feature branch should always be 'publicly' available. That is, development should never exist in just one developer's local branch.


```
$ git checkout -b feature-id master                 // creates a local branch for the new feature
$ git push origin feature-id                        // makes the new feature remotely available
```

Periodically, changes made to `master` (if any) should be merged back into your feature branch.

```
$ git merge master                                  // merges changes from master into feature branch
```

When development on the feature is complete, the lead (or engineer in charge) should merge changes into `master` and then make sure the remote branch is deleted.

```
$ git checkout master                               // change to the master branch  
$ git merge --no-ff feature-id                      // makes sure to create a commit object during merge
$ git push origin master                            // push merge changes
$ git push origin :feature-id                       // deletes the remote branch
```

### Bug Branches

Bug branches differ from feature branches only semantically. Bug branches will be created when there is a bug on the live site that should be fixed and merged into the next deployment. For that reason, a bug branch typically will not last longer than one deployment cycle. Additionally, bug branches are used to explicitly track the difference between bug development and feature development. No matter when the bug branch will be finished, it will always be merged back into `master`.

Although likelihood will be less, during the lifespan of the bug development, the lead should watch the `master` branch (network tool or branch tool in GitHub) to see if there have been commits since the bug was branched. Any and all changes to `master` should be merged into the bug before merging back to `master`; this can be done at various times during the project or at the end, but time to handle merge conflicts should be accounted for.

`<tbd number>` represents the github.com Issue # to which Project Management will be tracked.

*   Must branch from: `master`
*   Must merge back into: `master`
*   Branch naming convention: `bug-<tbd number>`

### Working with a bug branch

If the branch does not exist yet (check with the Lead), create the branch locally and then push to GitHub. A bug branch should always be 'publicly' available. That is, development should never exist in just one developer's local branch.

```
$ git checkout -b bug-id master                     // creates a local branch for the new bug
$ git push origin bug-id                            // makes the new bug remotely available
```

Periodically, changes made to `master` (if any) should be merged back into your bug branch.


```
$ git merge master                                  // merges changes from master into bug branch
```


When development on the bug is complete, [the Lead] should merge changes into `master` and then make sure the remote branch is deleted.

```
$ git checkout master                               // change to the master branch  
$ git merge --no-ff bug-id                          // makes sure to create a commit object during merge
$ git push origin master                            // push merge changes
$ git push origin :bug-id                           // deletes the remote branch
```

### Hotfix Branches

A hotfix branch comes from the need to act immediately upon an undesired state of a live production version. Additionally, because of the urgency, a hotfix is not required to be be pushed during a scheduled deployment. Due to these requirements, a hotfix branch is always branched from a tagged `stable` branch. This is done for two reasons:

*   Development on the `master` branch can continue while the hotfix is being addressed.
*   A tagged `stable` branch still represents what is in production. At the point in time where a hotfix is needed, there could have been multiple commits to `master` which would then no longer represent production.

`<tbd number>` represents the Basecamp project to which Project Management will be tracked.

*   Must branch from: tagged `stable`
*   Must merge back into: `master` and `stable`
*   Branch naming convention: `hotfix-<tbd number>`

### Working with a hotfix branch

If the branch does not exist yet (check with the Lead), create the branch locally and then push to GitHub. A hotfix branch should always be 'publicly' available. That is, development should never exist in just one developer's local branch.

```
$ git checkout -b hotfix-id stable                  // creates a local branch for the new hotfix
$ git push origin hotfix-id                         // makes the new hotfix remotely available
```

When development on the hotfix is complete, [the Lead] should merge changes into `stable` and then update the tag.

```
$ git checkout stable                               // change to the stable branch
$ git merge --no-ff hotfix-id                       // forces creation of commit object during merge
$ git tag -a <tag>                                  // tags the fix
$ git push origin stable --tags                     // push tag changes
```

Merge changes into `master` so not to lose the hotfix and then delete the remote hotfix branch.

```
$ git checkout master                               // change to the master branch
$ git merge --no-ff hotfix-id                       // forces creation of commit object during merge
$ git push origin master                            // push merge changes
$ git push origin :hotfix-id                        // deletes the remote branch
```

# Deployment Summary

There are three sites that make up our deployment flow:

1. Dev:         [https://cmedev.wpengine.com](https://cmedev.wpengine.com)
2. Staging:     [https://cmestaging.wpengine.com](https://cmestaging.wpengine.com)
3. Production:  [https://mediaengagement.org](https://mediaengagement.org)

If it is not [a hotfix](#hotfix-branches), the flow for a normal deployment is:

1. _FIRST_ make sure you run `npm run production` before deploying.

2. `master` gets deployed to [https://cmedev.wpengine.com](https://cmedev.wpengine.com) for testing.

    ```
    $ git push dev master                    // deploy to dev
    ```


3. If all checks out well, `master` gets merged into `stable`:

    ```
    $ git checkout stable                    // change to the stable branch
    $ git merge master                       // merge without the commit object so we can just tag the spot instead of having a separate commit. Kind of like an active, rolling release branch
    ```
    > In terminal VIM enter `:wq` to write the current file and exit.
    ```
    $ git tag -a <tag> -m "<and message if you want or just the tag>"    // tags the fix
    $ git push origin stable --tags           // push tag changes

    ```

4. Push stable to staging for testing:

    ```
    $ git push staging stable                 // push stable to staging
    ```

5. If all checks out well, push stable to production for the launch:

    ```
    $ git push production stable               // push stable to production
    ```

6. Login to WP Engine and clear all caches

![WP Engine Clear all caches](https://i.ibb.co/dQY3vR6/Screen-Shot-2021-06-22-at-9-33-49-AM.png)

or clear the cache & reset file permissions per-site through the WordPress WP Engine plugin:

![cme-reset-file-permissions](https://user-images.githubusercontent.com/30611098/191086368-e0056a02-0c5d-4f8f-a450-01e71e0ff2c3.png)


# Git Troubleshooting

1. Merge conflicts: `$ git merge --abort    // aborts the merge`
2. If the merge issue is in the .css or .js files, rebuild production assets:  `$ npm run production `then commit it with the merge if it works.
3. If someone updated something on the WP Engine codebase (like a wordpress update got run or a plugin added), it’ll throw an error when you try to push. You’ll need to pull from that source and resolve conflicts, if any.
4. If you get a `failed to push some refs` error like this: 

```
 ! [rejected]          stable -> stable (fetch first)
error: failed to push some refs to 'git@git.wpengine.com:production/cmengage.git'
```

> !!AT YOUR OWN RISK!! run a force push:

```
$ git push -f production stable
```

# Workflow Diagram

![Workflow Diagram](https://i.ibb.co/WP5xNFt/687474703a2f2f662e636c2e6c792f6974656d732f3369315a336e3154316b3339327231413351306d2f676974666c6f772d6d6f64656c2e3030312e706e67.png)

# Command line

### `npm` commands

Open the the project folder in your text editor. 

Open terminal and run:
- `npm run watch`
  - this tells BrowserSync to open a new browser window with live reloading on file changes.

When you are done developing make sure to run:
- `npm run production`
  - this will compile your code (minify CSS & JS) for the production server.

### Terminal commands

##### see where your local files are at

`git status`
 
##### move to master branch

`git checkout master`
 
##### pull from master

`git pull origin master`
 
##### merge feature branch with master branch

`git merge feature-slider-mobile-fix`
 
##### attempt to push to dev master

`git push dev master`
 
##### check your remote setup

`git remote -v `
 
##### add dev remote to your setup

`git remote add dev git@git.wpengine.com:production/cmedev.git`
 
##### again, attempt to push to dev master

`git push dev master`
 
##### pull changes from master

`git pull`
 
##### force push to dev master

`git push -f dev master`
 
`git add .`
 
`git commit -m "remove files"`
 
`git push origin master`
 
`git push -f dev master`
 
`git remote add staging git@git.wpengine.com:production/cmestaging.git`
 
`git remote add production git@git.wpengine.com:production/cmengage.git`
 
`git remote -v`
 
`ssh git@git.wpengine.com info`
 
`git status`
 
`git checkout feature-slider-mobile-fix`
 
`git push staging master`