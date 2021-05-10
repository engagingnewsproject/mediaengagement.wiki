# SCSS Workflow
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

# Mixins & Variables
As a general rule try to use the mixins and variables as much as you can. This will ensure design continuity and better code maintenance for future devs. A good example is the `$spacer` variable. If we always use this variable, or the other variants that apply (`$spacer-sm`, `$spacer-md`, `$spacer-lg` ext.) we can easily change them in one file. Same with mixins.

# Mixins In Depth
### Media Queries
See the `assets/scss/global/_mixins.scss` file.
PHONES use:
```
@include media($mobile) {
  .home-section {
    background-color: red;
  }
}
```
this outputs: 
```
@media (min-width: 400px) {
  .home-section {
    background-color: red;
  }
}
```
_TIP: you should generally not have to use the `$mobile` mixin because we use [mobile first](https://medium.com/@Vincentxia77/what-is-mobile-first-design-why-its-important-how-to-make-it-7d3cf2e29d00) design so the first properties you call on an element will be for the mobile display._

PHABLETS use:
```
@include media($phablet) {
  .home-section {
    background-color: red;
  }
}
```
outputs: 
`@media (min-width: 600px) {}`

TABLETS use:
```
@include media($tablet) {
  .home-section {
    background-color: red;
  }
}
```
- outputs:
`@media (min-width: 800px) {}`

LAPTOPS use:
```
@include media($laptop) {
  .home-section {
    background-color: red;
  }
}
```
outputs: 
`@media (min-width: 1000px) {}`

DESKTOP use:
```
@include media($desktop) {
  .home-section {
    background-color: red;
  }
}
```
outputs: 
`@media (min-width: 1200px) {}`

_TIP: if you add 'max' before the device name your media query will output a 'max-width:' up to the number right below the 'min-width:' values above._

For example:
```
@include media('max', $desktop) {
  .home-section {
    background-color: red;
  }
}
```
outputs:
```
@media (max-width: 1199px) {
  .home-section {
    background-color: red;
  }
}
```
. . . and so on for the other media query mixins

`@supports (display:grid){}` -- [Mozilla Documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Conditional_Rules/Using_Feature_Queries#how_to_use_feature_queries_for_progressive_enhancement)