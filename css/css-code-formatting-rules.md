## CSS Code Formatting Rules

### Capitalization

Use only lowercase. There are browser problems with case sensitivity, so we are safe always lowercasing.

All code has to be lowercase. This applies to:
- selectors
- properties
- property values (with the exception of strings)

```diff
- background-color: #EA3737;
+ background-color: #ea3737;
```

### Declaration Order

Related property declarations should be grouped together following the order:

 1. Generated Content
 2. Positioning
 3. Display & Box Model (Inside out)
 4. Visual
 5. Typography
 6. Animation
 7. Other


```css
.selector {
  /* Generated Content */
  content: "";

  /* Positioning */
  position: absolute;
  z-index: 10;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  float: left;

  /* Display & Box Model */
  display: inline-block;
  overflow: hidden;
  box-sizing: border-box;
  .unitize-width(100);
  .unitize-height(100);
  .unitize-padding(100);
  border: 10px solid #333;
  .unitize-margin(10);

  /* Visual */
  background: #000;
  color: #fff;

  /* Typography */
  font: normal 13px "Helvetica Neue", sans-serif;
  line-height: 1.5;
  text-align: center;

  /* Animation */
  transform: opacity 0.2s ease-in-out;
  transform-origin: right center;

  /* Other */
  opacity: 1;
  cursor: pointer;
}
```

### Media Queries

Place media queries __next__ to the object in question. Don't bundle them all at the end of the document. Doing so only makes it easier for folks to miss them in the future. Think in objects (blocks/components)!

*_it follows, media queries bubbling is allowed_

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

### Delete Useless Properties

If an element does not come up in media queries, the first two lines in this examples must be deleted. They make no sense and file bigger.

```diff
+ .hr--line {
-    border: solid 0.5px #a5a5a4;
-    background-color: #a5a5a4;
+    display: none;
+  }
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

Do not put blank line if the the elements are nested inside a parent _less_-element and there is no property declaration in between.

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