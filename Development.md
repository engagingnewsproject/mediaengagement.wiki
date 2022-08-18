# First Day on the Job

1. Make sure you have logins for the WordPress site ([mediaengagement.org](mediaengagement.org)), wpengine, and the appropriate permissions for the Github repository. You might have to talk to the lead developer and your manager to get this taken care of.
2. Then visit the [README](https://github.com/engagingnewsproject/enp-platform/blob/master/Readme.md) and get your local environment set up. Using an IDE like Atom or Visual Studio Code makes life easier when it comes to version control and syntax checking, but this is all up to preference.
3. Once the website is working properly on your machine, you're good to begin working. We have a system of tracking ongoing projects using Github issues that you'll use eventually. There will be some projects that don't require any code to be written as you'll be working solely in the admin panel of WordPress. When the time to code does come around, you'll need to follow the steps that we take to keep versioning sound so everyone can work independently. Please read the [Wiki](https://github.com/engagingnewsproject/enp-platform/wiki) on Git Usage to get an understanding of how branching and taking on a project is handled. 
4. Finally, talk to the lead developer and your manager to figure out what would be the best project to get you familiar with WordPress and our code.

If you haven't worked with WordPress before, I encourage you to traverse the admin panel on your local site. Break some things, fix them, change some posts, do anything you think will help you gain familiarity. If something breaks on your local, you can always `git reset --hard origin/master` to get back to a working version at the cost of losing your changes. So create new branches and commit often. 

When it comes to the code, you'll be working under the engage directory `~/Local Sites/mediaengagementorg/app/public/wp-content/themes/engage`. It will take some time to get used to the structure and knowing where in the code you need to access for your project. To help get you going in the right direction, if the change you're making is to the front-end you'll want to look inside the templates folder and scss under assets. Backend logic and querying happen inside of PHP files, the src folder has a lot of it, but there are some lose PHP files out and about. 

- [Learn more about the Engage Theme Structure](https://github.com/engagingnewsproject/enp-platform/wiki/Coding-and-Workflow#engage-structure).

It might be a little overwhelming at first, but after a couple of weeks, things will begin to make sense. You'll be on your way to making big changes in no time. Don't hesitate to ask for help from each other if you get stuck. Welcome to the CME team!

# Issue tracking & Git usage

Direct links: **[Branching](#branching) | [Deployment Summary](#deployment-summary) | [Workflow Diagram](#workflow-diagram) | [Help](#help)**

Important things to remember:

* ### Make sure you are always pulling from master.

* ### Thorough testing after big changes. Deploy in a more piecemeal manner

* ### Only one person to push to the production.

After changes have been pushed to the [Staging Site](https://cmestaging.wpengine.com/) send a link to Kat for review.

***


## **Quick Working Guide**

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

### 4. When your code is ready to be reviewed

* Go to your branch on github.com and create a new pull request to be merged into master (or stable if a hotfix).

* Drop any implementation notes into the github.com Issue and link the pull request to the github.com Issue in the Issue right sidebar.


##### 6. After your code is reviewed, 

* It will either be merged or comments will be left so you can finish up the issue. Go ahead and repeat from #1 while you wait for the review.

* For deployment flow, see the [Deployment Summary](https://github.com/engagingnewsproject/enp-platform/wiki/CME-%7C-Git-Usage/_edit#deployment-summary).

# Branching


#### 
**Quick Legend**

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



### 
**Main Branches**

The main repository will always hold two evergreen branches:



*   `master`
*   `stable`

The main branch should be considered `origin/master` and will be the main branch where the source code of `HEAD`always reflects a state with the latest delivered development changes for the next release. As a developer, you will be branching and merging from `master`.

Consider `origin/stable` to always represent the latest code deployed to production. During day to day development, the `stable` branch will not be interacted with.

When the source code in the `master` branch is stable and has been deployed, all of the changes will be merged into `stable` and tagged with a release number. _How this is done in detail will be discussed later._


### 
**Supporting Branches**

Supporting branches are used to aid parallel development between team members, ease tracking of features, and to assist in quickly fixing live production problems. Unlike the main branches, these branches always have a limited life time, since they will be removed eventually.

The different types of branches we may use are:



*   Feature branches
*   Bug branches
*   Hotfix branches

Each of these branches have a specific purpose and are bound to strict rules as to which branches may be their originating branch and which branches must be their merge targets. Each branch and its usage is explained below.


#### 
**Feature Branches**

Feature branches are used when developing a new feature or enhancement which has the potential of a development lifespan longer than a single deployment. When starting development, the deployment in which this feature will be released may not be known. No matter when the feature branch will be finished, it will always be merged back into the master branch.

During the lifespan of the feature development, the lead should watch the `master` branch (network tool or branch tool in GitHub) to see if there have been commits since the feature was branched. Any and all changes to `master` should be merged into the feature before merging back to `master`; this can be done at various times during the project or at the end, but time to handle merge conflicts should be accounted for.

`<tbd number>` represents the project to which Project Management will be tracked.

*   Must branch from: `master`
*   Must merge back into: `master`
*   Branch naming convention: `feature-<tbd number>`

##### Working with a feature branch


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

#### Bug Branches

Bug branches differ from feature branches only semantically. Bug branches will be created when there is a bug on the live site that should be fixed and merged into the next deployment. For that reason, a bug branch typically will not last longer than one deployment cycle. Additionally, bug branches are used to explicitly track the difference between bug development and feature development. No matter when the bug branch will be finished, it will always be merged back into `master`.

Although likelihood will be less, during the lifespan of the bug development, the lead should watch the `master` branch (network tool or branch tool in GitHub) to see if there have been commits since the bug was branched. Any and all changes to `master` should be merged into the bug before merging back to `master`; this can be done at various times during the project or at the end, but time to handle merge conflicts should be accounted for.

`<tbd number>` represents the github.com Issue # to which Project Management will be tracked.

*   Must branch from: `master`
*   Must merge back into: `master`
*   Branch naming convention: `bug-<tbd number>`

##### Working with a bug branch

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



#### Hotfix Branches

A hotfix branch comes from the need to act immediately upon an undesired state of a live production version. Additionally, because of the urgency, a hotfix is not required to be be pushed during a scheduled deployment. Due to these requirements, a hotfix branch is always branched from a tagged `stable` branch. This is done for two reasons:



*   Development on the `master` branch can continue while the hotfix is being addressed.
*   A tagged `stable` branch still represents what is in production. At the point in time where a hotfix is needed, there could have been multiple commits to `master` which would then no longer represent production.

`<tbd number>` represents the Basecamp project to which Project Management will be tracked.

*   Must branch from: tagged `stable`
*   Must merge back into: `master` and `stable`
*   Branch naming convention: `hotfix-<tbd number>`

##### Working with a hotfix branch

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

Before doing any deployment, **make sure the .js and .css files are minified**.

There are three sites that make up our deployment flow:

1. Dev:         [https://cmedev.wpengine.com](https://cmedev.wpengine.com)
2. Staging:     [https://cmestaging.wpengine.com](https://cmestaging.wpengine.com)
3. Production:  [https://mediaengagement.org](https://mediaengagement.org)

If it is not [a hotfix](#hotfix-branches), the flow for a normal deployment is:



1. `master` gets deployed to [https://cmedev.wpengine.com](https://cmedev.wpengine.com) for testing.

    ```
    $ git push dev master                    // deploy to dev
    ```


2. If all checks out well, `master` gets merged into `stable`:

    ```
    $ git checkout stable                    // change to the stable branch
    $ git merge master                       // merge without the commit object so we can just tag the spot instead of having a separate commit. Kind of like an active, rolling release branch
    ```
    > In terminal VIM enter `:wq` to write the current file and exit.
    ```
    $ git tag -a <tag> -m "<and message if you want or just the tag>"    // tags the fix
    $ git push origin stable --tags           // push tag changes

    ```

3. Push stable to staging for testing:

    ```
    $ git push staging stable                 // push stable to staging
    ```

4. If all checks out well, push stable to production for the launch:

    ```
    $ git push production stable               // push stable to production
    ```

5. Login to WP Engine and clear all caches

![WP Engine Clear all caches](https://i.ibb.co/dQY3vR6/Screen-Shot-2021-06-22-at-9-33-49-AM.png)


### 
**Troubleshooting**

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

# Resources

- [Creating an issue on GitHub (video)](https://streamja.com/noaGB)

- [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)

- [Timber ACF Cookbook](https://timber.github.io/docs/guides/acf-cookbook/)

- [Twig Docs](https://www.branchcms.com/learn/docs/developer/twig)

- [Advanced Custom Fields Docs](https://www.advancedcustomfields.com/resources/)

- [SASS/SCSS Basics](https://sass-lang.com/guide)

# Command line

## `npm` commands

Open the the project folder in your text editor. 

Open terminal and run:
- `npm run watch`
  - this tells BrowserSync to open a new browser window with live reloading on file changes.

When you are done developing make sure to run:
- `npm run production`
  - this will compile your code (minify CSS & JS) for the production server.

## Terminal commands

##### see where you are at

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

## SSH commands

Connect to site (_replace_ `environment` _with site name._):

`$ ssh -i ~/.ssh/wpengine_rsa -o IdentitiesOnly=yes environment@environment.ssh.wpengine.net`


Get directory sizes:

`$ du -h --max-depth 1` 

# Coding and Workflow

A collection of general tips and rules of thumb when coding and building a project.

#### Think about the performance impact of your code and solutions

For example: 
- will the change increase the weight of our page?
- will the change increase our load time?


#### Don't include large files/libraries when you only need a small subset of it.

For example:
- importing jQuery for one thing when the site doesn't need it otherwise
- including the entire Font Awesome icon set when you only need 5 icons.
- using Bootstrap. You likely don't need to use Bootstrap for one of our projects.


#### Simple is better than Clever

Clever can be fun, but always at the risk of complicating things and making life more difficult for your future self and others. Opt for unglamorous, simple code to save yourself a headache down the road. 

If being clever is going to save you a lot of time or be a big performance boost, be sure to put it in a very simple, well-documented standalone function or module with a simple name that clearly explains what it does, why it should be done this way, and how it works.


#### Functions should do one thing

When writing a new function, make sure that it accomplishes one, specific thing. This keeps the code:
- more testable, 
- easier to debug, 
- easier to read / understand,
- easier to maintain

Some rules of thumb. You probably need to break apart your function into several smaller functions if:
- if you have a really long function name
- if your function code is many lines long or has many steps


#### If you can't figure something out, ask for help. But not before trying to solve it yourself first.

This advice isn't in order to stop you from asking questions, but because some of the best learning happens when you think hard about trying to figure it out on your own. Google it. Read an article or two. Chances are you'll learn something, even if it doesn't lead you to the exact thing you needed to know.

##### When asking questions, be sure to be detailed on:
- what you're trying to solve
- why you need to solve it
- what you've already tried

##### Writing a good question does a few things:
- helps you organize your thoughts
- gives you a chance to think about the problem in a different way
- often leads you to the correct answer

I'd estimate 30% of the time I've written a detailed question, I figure out the answer before I finish writing it or right after I ask it :)


#### Make sure your editor doesn't reformat on save, unless we have something like `prettier` implemented

When people have different format on save rules, it makes it really hard to review Pull Requests (PR). For example, if one person uses a two tab vs four spacing autoformat on save, the PR will show everyone of those lines from the file as a change rather than just the work that was completed. So, maybe you made one small change, but now every line in the file is shown as a change. This makes it difficult to identify the real change.


#### Get only the data you need

When writing a query or requesting data, it's best to get just what you need (or will likely need) rather than 


#### Keep things organized
- Look at the existing code base and see if it makes sense for code to be in one place or another. If it doesn't have an obvious place, create a new file using the existing standards of the code.

## CSS

#### Don't use !important in your CSS unless you have a really, really good reason

That's it.


#### Keep specificity low.

CSS uses specificity to determine which rules get applied. The rule with the highest specificity will get used.

So:
- `body .classname p { color: red; }` would win over `p { color: blue; }`

A few tips:
- Don't use `#ids`, as those increase the specificity a lot
- Use classnames or HTML elements to target things
- Try to keep two levels deep at the most, like: `.classname-one .classname-two {}`.
- Ideally keep things one level deep: `.classname__item {}`


#### Use BEM naming conventions

This helps keep specificity low and helps you organize your code. Google it to find out more. Here's the basics:

1. `.article` is like the root element or block
2. `.article__title` is the element underneath the block. Use `__` to indicate this.
3. `.article--research` or `.article__title--red` is the modifier of the element/block. Use `--` to do this.
4. Don't bother doing more than one element, even if it is technically built that way. For example, `.article__title__link` would technically be used for this structure `<article><h1><a></a></h1></article>`, but it's really annoying and doesn't benefit that much. Just give it a unique element name like `.article__title-link`.

## CSS via SCSS

Engage CSS is compiled with [SCSS](https://sass-lang.com/). 

- When you start up your dev environment with `npm run watch` changes to SCSS files located in the `assets/scss` directory are compiled (via the `assets/scss/app.scss` file) to `engage/dist/css/app.css`. 
- When running `npm run production` at the end of your development session `engage/dist/css/app.css` is minified for the production environment. 

## SCSS Workflow

Since we use [mobile first](https://medium.com/@Vincentxia77/what-is-mobile-first-design-why-its-important-how-to-make-it-7d3cf2e29d00) design the first properties you call on an element will be for the mobile display. The same with [@supports](https://developer.mozilla.org/en-US/docs/Web/CSS/@supports) at-rule. 

This way you shouldn't really ever have to use `@include media($mobile)` mixin because you identify the mobile styles first. Just as will the fallback (flex) rules. So you wont have to use the `not` keyword in the `@supports` rules. They are simply the default :)

For example:
```
.archive__content {
  display; block;                    // for mobile we want the content to span the entire width so we set it to block.
  @include media($tablet) {
    display: grid;                   // for all screensizes larger than tablet we want a flex layout.
    flex-flow: row wrap;
    flex: 0 0 80%;                   // for tablets we want the sidebar to be next to the content so we allow it 20%.
  }
  @include media($laptop) {
    flex: 0 0 85%;                   // for desktop screens we want the content to allow 15% (a bit less) for the sidebar.
  }
  @supports (display: grid) {        // at the end of our rule we add out styles for browsers that support grid layout.
    grid-column: 1 / -1;
    @include media($tablet) {
      grid-column: 3 / -1;           // we can get real crafty and add the media query mixin inside of the @supports rule. 
  }
}
```
A simple breakdown:

1. Styles for mobile and older browsers(aka fallback rules)
2. Styles for larger screens
3. `@supports` rules for supporting browsers. Within the `@supports` at-rules refer back to #1 (mobile first, then larger screens).

### Mixins & Variables
As a general rule try to use the mixins and variables as much as you can. This will ensure design continuity and better code maintenance for future devs. A good example is the `$spacer` variable. If we always use this variable, or the other variants that apply (`$spacer-sm`, `$spacer-md`, `$spacer-lg` ext.) we can easily change them in one file. Same with mixins.

### Mixins In Depth
#### Media Queries
See the `assets/scss/global/_mixins.scss` file.

For **PHONES** use:
```
@include media($mobile) {
  .home-section {
    margin: $spacer;
  }
}
```
this outputs: 
```
@media (min-width: 400px) {
  .home-section {
    margin: 1.6rem;
  }
}
```
_TIP: you should generally not have to use the `$mobile` mixin because we use [mobile first](https://medium.com/@Vincentxia77/what-is-mobile-first-design-why-its-important-how-to-make-it-7d3cf2e29d00) design so the first properties you call on an element will be for the mobile display._

For **PHABLETS** use:
```
@include media($phablet) {
  .selector {
  }
}
```
outputs: 
`@media (min-width: 600px) {}`

For **TABLETS** use:
```
@include media($tablet) {
  .selector {
  }
}
```
- outputs:
`@media (min-width: 800px) {}`

For **LAPTOPS** use:
```
@include media($laptop) {
  .selector {
  }
}
```
outputs: 
`@media (min-width: 1000px) {}`

For **DESKTOP** use:
```
@include media($desktop) {
  .selector {
  }
}
```
outputs: 
`@media (min-width: 1200px) {}`

_TIP: if you add 'max' before the device name your media query will output a 'max-width:' up to the number right below the 'min-width:' values above._

For example:
```
@include media('max', $desktop) {
  .selector {
  }
}
```
outputs:
```
@media (max-width: 1199px) {
  .selector {
  }
}
```
. . . and so on for the other media query mixins

`@supports (display:grid){}` -- [Mozilla Documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Conditional_Rules/Using_Feature_Queries#how_to_use_feature_queries_for_progressive_enhancement)


## Engage Structure

### VIDEO: [Finding a template file](https://drive.google.com/file/d/1grUKaQCQELhGl8spyl9MU63Y7TZmA0_z/view?usp=sharing)

### Timber & Twig

Engage is based on the [Timber Framework](https://upstatement.com/timber/) using the [Twig templating engine](https://twig.symfony.com/). Explore the links below to learn more.

- [Timber Documentation](http://timber.github.io/timber/#getting-started)
- [Timber Learning Guides](https://code.tutsplus.com/series/kick-start-wordpress-development-with-twig--cms-974)
- [Twig Documentation](https://twig.symfony.com/doc/3.x/)

## Working on tasks

Read through our [Issue Tracking and Git Usage](https://github.com/engagingnewsproject/enp-platform/wiki/Git-Usage) wiki for details.

# ACF How To

## 1) Find your fields and repo template file.

When working on an existing page the best way to find the fields associated with that page is to 
1) visit the page, 
2) edit the page, 
3) open the custom fields in a new tab with the gear icon in the fields header:
![Edit custom fields](https://i.ibb.co/wgWSkyN/Screen-Shot-2021-09-21-at-8-43-35-AM.png)

You will then have access to the field names, which you can copy and search the repo code to find the associated template.

## 2) Export/Import new fields

Once you are done on your local dev site, you will need to export your new ACF's for import on the Dev, Staging & Production site.

1) On your local dev site WP Admin dashboard navigate to Custom Fields/Tools.
2) Select your custom fields and click Export.
3) Log in to the Dev site WP Admin dashboard and navigate to Custom Fields/Tools.
4) Import the file you exported from your Local Dev site.
5) Repeat steps 1-4 for the Staging and Production sites.

## Links

> [ACF Docs](https://www.advancedcustomfields.com/resources/)

> [Timber ACF Cookbook](https://timber.github.io/docs/guides/acf-cookbook/)

> [Repeater docs](https://www.advancedcustomfields.com/resources/repeater/) (The best way to make it easy for editors to replicate a section on the site is to use the Advanced Custom Fields(custom fields) _Repeater field_)

> _[Flexible Content](https://www.advancedcustomfields.com/resources/flexible-content/) is another "repeatable" block_

> [Timber Repeater field docs](https://timber.github.io/docs/guides/acf-cookbook/#repeater-field)