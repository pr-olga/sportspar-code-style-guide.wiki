## CSS Formatting Rules

### Declaration Order

Cluster related properties accoring to positioning and box-model. The order must be the following:

```css
.selector {
  /* Positioning */
  position: absolute;
  z-index: 10;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;

  /* Display & Box Model */
  display: inline-block;
  overflow: hidden;
  box-sizing: border-box;
  .unitize-width(100);
  .unitize-height(100);
  .unitize-padding(100);
  border: 10px solid #333;
  .unitize-margin(10);

  /* Other */
  background: #000;
  color: #fff;
  font-family: sans-serif;
  .unitize(font-size, 16);
  text-align: right;
}
```

### DRY

Do not repeat yourself!

```diff
- .title {
-   display: block;
-   color: red;
-   .unitize(font-size, 22);
- }

- @media only screen and (min-width: @tabletViewportWidth) {
-   .title {
-     display: block;
-     color: red;
-     .unitize(font-size, 26);
-  }
- }

- @media only screen and (min-width: @desktopViewportWidth) {
-  .title {
-    display: block;
-    color: red;
-    .unitize(font-size, 30);
-  }
- }
```

```diff
+ .title {
+   display: block;
+   color: red;
+   .unitize(font-size, 22);
+ }

+ @media only screen and (min-width: @tabletViewportWidth) {
+   .title {
+     .unitize(font-size, 26);
+  }
+ }

+ @media only screen and (min-width: @desktopViewportWidth) {
+  .title {
+    .unitize(font-size, 30);
+  }
+ }
```

### Block Content Indentation

Indent all block content with __2__ spaces, that is rules within rules as well as declarations to reflect hierarchy and improve understanding.

```css
@media screen, projection {
  html {
      background: #fff;
      color: #444;
  }
}
```

### Declaration Stops
Use a semicolon after every declaration.

```diff
-.test {
-  display: block;
-  .unitize-height(100)
-}
```

```diff
+.test {
+  display: block;
+  .unitize-height(100);
+}
```

### Property Name Stops
Always use a space after a property name's colon, but no space between property and colon.

```diff
- font-weight : bold;
- padding :0;
- margin:0;
```
```diff
+ font-weight: bold;
+ padding: 0;
+ margin: 0;
```

### Declaration Block Separation
Always use a single space between the last selector and the opening brace that begins the declaration block.


```diff
-.video-block{
-  margin: 0;
-}

-.audio-block
-{
-  margin: 0;
-}
```
```diff
+.video-block {
+  margin: 0;
+}

+.audio-block {
+  margin: 0;
+}
```

Do not put a blank line after last property.
```diff
-.video-block {
-  margin: 0;
-
-}
```
```diff
+.video-block {
+  margin: 0;
+}
```

### Empty Rules
Do not use empty rules, they pollute the code and make it larger.

```diff
- &.payment--transfer {
-
- }

- @media only screen and (min-width: @tabletLandscapeViewportWidth) {
-
- }
```

### Selector and Declaration Separation
Always start a new line for each selector and declaration.

```diff
-.is--ctl-checkout.is--minimal-header .header-main .btn--back-top-shop, .is--ctl-register.is--minimal-header.is--target-checkout .header-main .btn--back-top-shop, h2, h3 {
-  background: #cecece;
-  color: @brand-secondary;
-}
```


```diff
+.is--ctl-checkout.is--minimal-header .header-main .btn--back-top-shop,
+.is--ctl-register.is--minimal-header.is--target-checkout .header-main .btn--back-top-shop,
+ h2,
+ h3 {
+  background: #cecece;
+  color: @brand-secondary;
+}
```

### Rule Separations
Always put a blank line between rules.

```diff
+ html {
+   background: #fff;
+}
+
+ body {
+   margin: auto;
+   width: 50%;
+}
```

Do not put blank line if the the elements are nested inside parent _less_-element.

```diff
-.emotion--banner-slider {
-
-  .image-slider--dots {
-
-    .dot--link {
-      .unitize(max-width, 13);
-      .unitize(max-height, 13);
-    }
-  }
-}
```

```diff
+.emotion--banner-slider {
+  .image-slider--dots {
+    .dot--link {
+      .unitize(max-width, 13);
+      .unitize(max-height, 13);
+    }
+  }
+}
```

### CSS Quotation Marks

Use double quotation marks for attribute selectors or property values. Do not use quotation marks in URI values `url()`.

```diff
- @import url("css/links.css");
-
- html {
-   font-family: 'Open Sans', arial, sans-serif;
- }
```
```diff
+ @import url(css/links.css);
+
+ html {
+   font-family: "Open Sans", arial, sans-serif;
+ }
```

### Unnessesary Comments
Delete all unnessesary comments. The comment is important if it provides any explanation or information that is helpful for understanding.

```diff
- .link-default {
-   .unitize(margin-right, 5);
-   //.unitize(width, 60);
-   //.unitize(height, 60);
- }

+ .link-default {
+   .unitize(margin-right, 5);
+ }
```

### Comments

Use following style for __section__ block comment:

```
/* ==========================================================================
   Section comment block
   ========================================================================== */
```

Use following style for __subsection__ block comment:
```
/* Sub-section comment block
   ========================================================================== */
```

__Descriptions__ must have the following format:
```
/**
 * Short description using Doxygen-style comment format
 *
 * The first sentence of the long description starts here and continues on this
 * line for a while finally concluding here at the end of this paragraph.
 *
 * The long description is ideal for more detailed explanations and
 * documentation. It can include example HTML, URLs, or any other information
 * that is deemed necessary or useful.
 *
 * @tag This is a tag named 'tag'
 *
 * TODO: This is a todo statement that describes an atomic task to be completed
 *   at a later date. It wraps after 80 characters and following lines are
 *   indented by 2 spaces.
 */
 ```

 __Basic comments__
 ```
 /* Basic comment */
 ```