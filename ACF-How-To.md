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