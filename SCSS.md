# SCSS Workflow
## Mixins
### Media Queries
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

************************
************************
************************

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