# General Tips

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




# WordPress

#### Learn about WordPress hooks and filters

They're the foundation of how to build things in WordPress. The very, very basic idea is: 
- Hooks are used when you want something to happen at a certain time. Like, when a post is saved, do this unrelated thing.
- Filters are used when you want to change the data that gets used. Like, when a post is saved, change it to all caps or whatever...


#### Learn about [WP_Query()](https://developer.wordpress.org/reference/classes/wp_query/)

You'll use this A LOT. It's very powerful and you can access whatever posts you want by building the right query. You shouldn't ever really need to write your own SQL query to get what you need. `WP_Query()` can likely do what you want.

#### Plugins

Only make edits on the Engage theme & never use the Theme Editor. 

![Never use the WP Theme Editor](https://i.ibb.co/WKg3z0F/Screen-Shot-2021-01-28-at-12-11-17-PM.png)

Wordpress core and plugin files should not be edited/changed due to ongoing updates, as your edits will be overwritten. If you would like to make changes related to plugins do those from within the plugin’s admin settings inside the WordPress admin dashboard on your local install.


# CSS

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

# Engage Structure

### Timber & Twig

Engage is based on the [Timber Framework](https://upstatement.com/timber/) using the [Twig templating engine](https://twig.symfony.com/). Explore the links below to learn more.

- [Timber Documentation](http://timber.github.io/timber/#getting-started)
- [Timber Learning Guides](https://code.tutsplus.com/series/kick-start-wordpress-development-with-twig--cms-974)
- [Twig Documentation](https://twig.symfony.com/doc/3.x/)

### CSS via SCSS

Engage CSS is compiled with [SCSS](https://sass-lang.com/). 

- When you start up your dev environment with `npm run watch` changes to SCSS files located in the `assets/scss` directory are compiled (via the `assets/scss/app.scss` file) to `engage/dist/css/app.css`. 
- When running `npm run production` at the end of your development session `engage/dist/css/app.css` is minified for the production environment. 

# Working on tasks

Read through our [Issue Tracking and Git Usage](https://github.com/engagingnewsproject/enp-platform/wiki/Git-Usage) wiki for details.

