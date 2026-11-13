# WordPress hooks and filters

They're the foundation of how to build things in WordPress. The very, very basic idea is: 
- Hooks are used when you want something to happen at a certain time. Like, when a post is saved, do this unrelated thing.
- Filters are used when you want to change the data that gets used. Like, when a post is saved, change it to all caps or whatever...


**Learn about [WP_Query()](https://developer.wordpress.org/reference/classes/wp_query/)**

You'll use this A LOT. It's very powerful and you can access whatever posts you want by building the right query. You shouldn't ever really need to write your own SQL query to get what you need. `WP_Query()` can likely do what you want.

# Images

When small images are resized to make them larger, it is very noticeable and the larger they become, the more blurred they are. It is a serious problem. Upload an image that is too small for your website and the result will be blurred images.

If you don’t know what size to use, upload a larger image than you might need rather than a smaller one because there is less blurring with shrinking images to fit than with stretching them.

[More info here.](https://rawinfopages.co.uk/are-your-photos-blurry-on-wordpress-solve-image-problems/)

# Editing
Simple interface for adding new publications to the publications page: 

![CME Publications Page Edit](https://i.ibb.co/Px51VXv/cme-publications-edit.png)

1. Add a new publication
2. Drag to reorder
3. Delete a publication.
4. Add a publication in between.

# ADDING A NEW POST TYPE OR TAXONOMY
1. Add the post type and taxonomy as one file under /Managers/Structures/PostTypes
2. Add the rewrites for the new post type following the format under /Managers/Permalinks
3. Add the rewrites for the vertical under /Managers/Permalinks/addVerticalRewrites()
4. Add the taxonomy slug to the $taxRewriteMap in /Models/Permalinks
5. Register the Post Type to the Vertical Taxonomy under /Managers/Taxonomies/Taxonomies
6. Update Permalinks
7. Register a new filter menu for the item in Globals.php following the format for the other post types
8. Edit /archive.php to specify what filter menu should apply for your new archive, however you need it set-up
9. Go to Options -> Custom Fields -> Archive Landing Pages -> Landing Pages -> Landing Page Type and add the post type slug as an option for this field
10. Test it out!

# Plugins

Only make edits on the Engage theme & never use the Theme Editor. 

![Never use the WP Theme Editor](https://i.ibb.co/WKg3z0F/Screen-Shot-2021-01-28-at-12-11-17-PM.png)

Wordpress core and plugin files should not be edited/changed due to ongoing updates, as your edits will be overwritten. If you would like to make changes related to plugins do those from within the plugin’s admin settings inside the WordPress admin dashboard on your local install.

## ENP Registration Plugin

WordPress registration email edit

See the [enp-custom-registration](https://github.com/engagingnewsproject/enp-custom-registration) repo/plugin.

## SEO / Rank Math

**Understanding Rank Math**

Important links:

- Use [Google Trends](https://trends.google.com/trends/) to explore the keyword's search ranking.
- [Choosing Focus Keywords](https://rankmath.com/kb/score-100-in-tests/#first-step-choosing-focus-keywords)
- [Understanding Rank Math Color Codes](https://rankmath.com/kb/score-100-in-tests/#making-sense-of-rank-math-s-recommendations-the-color-codes)
- [Focus Keyword in the Meta Description](https://rankmath.com/kb/score-100-in-tests/#focus-keyword-in-the-meta-description-primary-focus-keyword-only)
- [Focus Keyword in the URL](https://rankmath.com/kb/score-100-in-tests/#focus-keyword-in-the-url-primary-focus-keyword-only)
- [Focus Keyword at the beginning of the content](https://rankmath.com/kb/score-100-in-tests/#focus-keyword-at-the-beginning-of-the-content)

**SEO on Research pages**

1. Add the focus keyword

  ![add the focus keyword here](https://user-images.githubusercontent.com/30611098/125837621-c8e3d7fc-0915-47bc-ab99-c2ceca544742.png)

2. Add meta description (with the focus keyword in copy)
  ![meta-description-01](https://user-images.githubusercontent.com/30611098/125838079-a760f9ee-8512-4fe2-9b4b-c734910dc322.png)
  ![meta-description-02](https://user-images.githubusercontent.com/30611098/125838081-07fcea36-c79d-44de-a03c-056c899b9d16.png)

3. Add the focus keyword as alt text to Featured Image.
  
![feat-image-01](https://user-images.githubusercontent.com/30611098/125838239-24de3647-d49f-4c2b-aa18-321c8fd5dd8d.png)
![feat-image-02](https://user-images.githubusercontent.com/30611098/125838665-5e621a82-98da-482f-b5cf-eedd3f8289ff.png)


**Use the _Analytics_ & _SEO Analysis_  pages to dig into:**

- Top pages, posts and research to optimize.
- Possible errors highlighted in red on the _SEO Analysis_ page

  ![Screen Shot 2021-07-15 at 11 05 37 AM](https://user-images.githubusercontent.com/30611098/125836219-36b56b4d-f995-45c1-b004-3c3ac8325ba9.png)

- [Also, check out these Rank Math pages for more help.](https://github.com/engagingnewsproject/mediaengagement/wiki/WordPress-Plugins#rank-math)
