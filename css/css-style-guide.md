## Style Guide: Building Blocks

### Breakpoints

Shopware provides media queris for the Responsive theme and does not ressomend to put custom breakpoints in between. However, it is necessary to add custom media queries sometimes.  In order to maintain the overview, the main breakpoints are listed below.

 __Standard Breakpoints__

 ```less
  @phoneLandscapeViewportWidth: 30em;     // 480px
  @tabletViewportWidth: 48em;             // 768px
  @tabletLandscapeViewportWidth: 64em;    // 1024px
  @desktopViewportWidth: 78.75em;         // 1260px
 ```

 __Custom Breakpoints__

 ```less
  // 570px
  // 840px
  // 1120px
  // (min-width: 1120px) and (max-width: 1260px)
 ```

 ### Colors

 - primary yellow: `#ffd500` defined as `@yellow`
 - secondary yellow: `#d9b600`  defined as `@yellow-second`
 - primary-red: `#fd122a` defined as `@red`
 - secondary-red: `#780202` defined as `@red-second`
 - black: `#000` defined as `@black`
 - dark grey: `#252525` defined as `@grey-dark`
 - light grey `#f6f6f6` defined as `@grey-light`