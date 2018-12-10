### Naming Conventions: Semantics

_There are only two hard things in Computer Science: cache invalidation and naming things._
-- _Phil Karlton_

Shopware Guidelines are based on the modified mixture of BEM and SMACCS. In order to preserve contiguity, we have to adopt these style. Next, we are taking a closer look on it and point out the most confusing parts of this mixtured framework and how to deal with it.

__Object/Block__

1. The names for object (or block in BEM terminilogy) reflect the __purpose__ of the element in question and __not__ its presentation. They answer the question _What is it?_ and not _What does it look like?_ A Rule of Thumb for objects: _Describe the content (i.e. semantics) and not presentation_
    ```diff
    - .blue {...}
    - .left {...}
    - .big {...}
    + .menu {...}
    + .navigation {...};
    ```
2. Use meaningful names that. Do not use abbreviations and cryptic names.
    ```diff
    - .icke-top {...}
    - .sticky-advtmt {...}
    - .p-998 { … }
    + .sticky-advertisement {...}
    ```
3. Names must be in one or two words.
    ```diff
    - .dropdown-button {...};
    + .dropdown-button-part-one-admin {...};
    ```
4. If possible, try to use content names.
    ```diff
    - .above-logo { … }
    + .header-logo { … }
    ```

__Modifiers__

According to BEM and Shopware's Documentation, modifiers describe (i) appearance (_What does it look like?_), (ii) state (_How is it different from the others?_) and (iii) behaviour (_How does it behave?_).

The naming conventions that are not allowed for objects/blocks are standard for modifiers. A Rule of Thumb for a modifier: _Describe the presentation and not content_


### Naming Conventions: Syntax

__Parent-Child Relationship__

This relationship occurs between two objects of different levels.

The motivation behind this rule is (i) to increase the perfomance, (ii) promote the readability and (iii)      simplify the maintaining. So far the system allows to do it, one should put the class name at the lowest possible level, and, at the same time, this name must be informative, so that one could easily get the reference to a particluar element. BEM-Syntax  solves this problem by providing the following structure:

Instead of using this:

```diff
-.post {
-    margin: 2em
-}

-.post .title {
-    font-size: 2em;
-    font-weight: normal;
-}
```

BEM (_in Shopware's interpretation_) suggests to do it this way
```diff
+.post {
+    margin: 2em
+}

+.post--title {
+    font-size: 2em;
+    font-weight: normal;
+}
```

The double hyphen `--` represents the parent-child relationship between the elements `.post` and `.title` and saves one nesting level.


__Modifiers__

Modifiers could apply to any object. To define it, Shopware provides the prefix `is--` as the SMACSS's naming scheme defines it.

```less
.textbox {
    font: 13px sans-serif;
    padding: 2px 4px;

    &.is--large {
        font-size: 18px;
    }
    &.is--small {
        font-size: 11px;
        padding: 1px 2px;
    }
}
```

### Subclassing objects

The Shopware's Guidelines introduce _subclassing_ objects: _This is useful when you want to extend the properties of the object & define additional properties._

The only possible situation to have a use for this concept if we can apply (i) neither parent-child relationship (ii) nor modification. This element must be an object (or _block_ in BEM-Terminology) and could not be extended by any other way. It seems to be very seldom situation. It could look as follows:

```diff
+ <div class="object"></div>
- <div class="object is--sub"></div>
- <div class="object-sub"></div>
- <div class="object--sub"></div>
+ <div class="sub--object"></div>
```

### Type Selectors

Avoid qualifying ID and class names with type selectors, it is useful for performance reasons.

Unless necessary (for example, with helper classes), do not use element names in conjunction with IDs or classes. It is also considered bad practice to use IDs in your CSS files.

```diff
- ul#example { … }
- div.error { … }
+ .example { … }
+ .error { … }
```

### Shorthand Properties
Use Shorthands.

```diff
- border-top-style: none;
- font-family: palatino, georgia, serif;
- font-size: 100%;
- line-height: 1.6;
- padding-bottom: 2em;
- padding-left: 1em;
- padding-right: 1em;
- padding-top: 0;
```

```diff
+ border-top: 0;
+ font: 100%/1.6 palatino, georgia, serif;
+ padding: 0 1em 2em;
```

### Units
Omit unit specification after `0` values. `0 === 0`

```diff
- margin: 0em;
- padding: 0px;
- .unitize-height(0);
+ margin: 0;
+ padding: 0;
+ height: 0;
```

### Leading `0`s
Include leading `0`s in decimal values for readability.

```diff
- .unitize(font-size, .8);
+ .unitize(font-size, 0.8);
```

### Use mixins
Shopware has a big amount of mixins that you should take advantage of.

```diff
- font-size: 0.8px;
+ .unitize(font-size, 0.8);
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
### Comments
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

### Hexadecimal Notation
Use 3-character hexadecimal notation where possible.

```diff
- color: #eebbcc;
+ color: #ebc;
```

### ID and Class Name Delimiters
Do not use _camelCase_ style. Separate words in ID and class names by a hyphen `-`.

```diff
- .blockGroup {...}
+ .block-group {...}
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
