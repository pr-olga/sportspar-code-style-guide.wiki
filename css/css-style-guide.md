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

 - primary yellow: `#ffd500` <span style="color:#ffd500">primary yellow</span>
 - secondary yellow: `#d9b600` <span style="color:#d9b600">secondary yellow</span>