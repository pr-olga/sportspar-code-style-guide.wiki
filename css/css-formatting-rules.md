## Declaration Order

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
  width: 100px;
  height: 100px;
  padding: 10px;
  border: 10px solid #333;
  margin: 10px;

  /* Other */
  background: #000;
  color: #fff;
  font-family: sans-serif;
  font-size: 16px;
  text-align: right;
}
```


## Block Content Indentation

Indent all block content with __2__ spaces, that is rules within rules as well as declarations to reflect hierarchy and improve understanding.

```css
@media screen, projection {
  html {
      background: #fff;
      color: #444;
  }
}
```

## Declaration Stops
Use a semicolon after every declaration.

```diff
-.test {
-  display: block;
-  height: 100px
-}
```

```diff
+.test {
+  display: block;
+  height: 100px;
+}
```

## Property Name Stops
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

## Declaration Block Separation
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

## Selector and Declaration Separation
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

## Rule Separations
Always put a blank line between rules.

Do not put blank line if the the elements are nested inside parent _less_-element.