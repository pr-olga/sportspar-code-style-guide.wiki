## Style Guide: Building Blocks

### Breakpoints

Shopware follows __mobile first__ concept:  you start creating your styles for the mobile viewport and proceed upwards by using the min-width media query to start a new breakpoint at the given minimum screen size. It means, you must apply `min-width` media query and __not__ `max-width` media query.

Shopware provides media queries for the Responsive theme and does not recommend to put custom breakpoints in between. However, it is necessary to add custom media queries sometimes.  In order to maintain the overview, the main breakpoints are listed below.

 __Standard Breakpoints__

 ```less
  @phoneLandscapeViewportWidth: 30em;     // 480px
  @tabletViewportWidth: 48em;             // 768px
  @tabletLandscapeViewportWidth: 64em;    // 1024px
  @desktopViewportWidth: 78.75em;         // 1260px
 ```
 ```less
 @media only screen and (min-width: @phoneLandscapeViewportWidth) {

 }

 @media only screen and (min-width: @tabletViewportWidth) {

 }

 @media only screen and (min-width: @tabletLandscapeViewportWidth) {

 }

 @media only screen and (min-width: @desktopViewportWidth) {

 }
```


 __Custom Breakpoints__

 ```less
  // 330px*
  // 368px
  // 375px
  // 400px
  // 440px
  // 570px
  // 830px
  // 840px
  // 1120px
  // 1160px
  // (min-width: 768px) and (max-width: 880px)
  // (min-width: 1120px) and (max-width: 1260px)

  // max-width: 760px**
 ```
 *_why do we need queries under 480px? following the mobile-first principle, it must be a standard_
 **_must be deleted/overwritten_

 ### Colors

Use these variables. If you need another color, put it in hexadecimal notation, if possible, or create a new variable with an appropriate documentation.

| Color                 | Hexadecimal   | Variable              | Usage         |
| :-------------------- | ------------- | --------------------- | ------------- |
| primary yellow        | `#ffd500`     | `@yellow`             |               |
| secondary yellow      | `#d9b600`     | `@yellow-second`      |               |
| primary-red           | `#fd122a`     | `@red`                |               |
| secondary-red         | `#780202`     | `@red-second`         |               |
| black                 | `#000`        | `@black`              |               |
| dark grey             | `#252525`     | `@grey-dark`          |               |
| light grey            | `#f6f6f6`     | `@grey-light`         | background    |
| border grey           | `#dfdfdf`     | `@border-color`       | borders       |
| lead grey             | `#73787e`     | `@grey-inactive`      | font, inactive|