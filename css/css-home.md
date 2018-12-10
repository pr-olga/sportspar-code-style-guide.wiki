# CSS/LESS Code Style Guide

## General Formatting Rules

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


## CSS/LESS Style Rules

### Naming conventions: Relationship and Modification

Shopware Guidelines are based on the modified mixture of BEM and SMACCS. In order to preserve contiguity, we have to adopt these style. Next, we are taking a closer look on it and point out the most confusing parts of this mixtured framework and how to deal with it.

#### Parent-Child Relationship

The motivation behind this rule is (i) to increase the perfomance, (ii) promote the readability and (iii)simplify the maintaining. So far the system allows to do it, one should put the class name at the lowest possible level, and, at the same time, this name must be informative, so that one could easily get the reference to a particluar element. BEM-Syntax  solves this problem by providing the following structure:

Instead of using this:

```diff
-.post {
-    margin: 2em
-}

-.post .title {
-    font-size: 2em;
-    font-weight: normal;
}
```

BEM (_in Shopware's interpretation_) suggests to do it this way
```diff
+.post {
+    margin: 2em
+}

+.post--title {
+    font-size: 2em;
+    font-weight: normal;
}
```

The double hyphen `--` represents the parent-child relationship between the elements `.post` and `.title` and saves one nesting level.


#### Modifications and _Subclassing_

According to BEM and Shopware's Documentation, modifiers describe (i) appearance, (ii) state and (iii) behaviour. To define it, Shopware provides the prefix `is--` as the SMACSS's naming scheme defines it.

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

__Subclasses__

The Shopware's Guidelines introduce _subclassing_ objects: _This is useful when you want to extend the properties of the object & define additional properties._

The only possible situation to apply this concept if we can apply (i) neither parent-child relationship (ii) nor modification. This element must be a "_big_" object (or _block_ in BEM-Terminilogy) and could not be extended by any other way. It seems to be very seldom situation. It could look as follows:

```html
<div class="object"></div>
<div class="sub--object"></div>
```


### Naming Conventions for Blocks/Objects

_There are only two hard things in Computer Science: cache invalidation and naming things._
-- _Phil Karlton_

A Rule of Thumb: _Describe the content (i.e. semantics) and not presentation_

1. Use meaningful or generic names.
2. Both of them must be in one or two words, or code will be hard to maintain.
    ```diff
    - .dropdown-button {...};
    + .dropdown-button-part-one-admin {...};
    ```
3. Meaningful names reflect the __purpose__ of the element in question and __not__ its presentation. They answer the question _What is it?_ and not _What does it look like?_
Otherwise these name are generic.
    ```diff
    - .blue {...}
    - .left {...}
    - .big {...}
    + .menu {...}
    + .navigation {...};
    ```
4. Names that are specific and reflect the purpose of the element should be preferred as these are most understandable and the least likely to change. Do not use abbreviations and cryptic names in this case.
    ```diff
    - .icke-top {...}
    - .sticky-advtmt {...}
    - .p-998 { … }
    + .sticky-advertisement {...}
    ```
5. Generic names are simply a fallback for elements that have no particular meaning different from their siblings. They are typically needed as helpers and contain content names.
    ```diff
    - .btn-green { … }
    ```
    ```diff
    + .btn-default { … }
    ```

### Type Selectors

Avoid qualifying ID and class names with type selectors, it is useful for performance reasons.

Unless necessary (for example, with helper classes), do not use element names in conjunction with IDs or classes. It is also considered bad practice to use IDs in your CSS files.

```diff
- ul#example { … }
- div.error { … }
```

```diff
+ .example { … }
+ .error { … }
```

### Shorthand Properties
Shorthand should be used.


### ID and Class Name Delimiters
Do not use _camelCase style_. Separate words in ID and class names by a hyphen (-).

```diff
- .blockGroup {...}
+ .block-group {...}
```

### Put the class name at the lowest possible level

It impacts how classes will be named. Always use the class name directly on the HTML element you want to style, even if seems to cost an extra effort.

Further readings:
- https://css-tricks.com/strategies-keeping-css-specificity-low/#article-header-id-3

### Naming Conventions

Follow BEM naming convention for classes. Again, the only thing we do differently is prefix all classes with #{$prefix}--.

.#{$prefix}--block
.#{$prefix}--block__element
.#{$prefix}--block--modifier
Avoid nesting selectors, this will make it easier to maintain in the future.


## CSS Formatting Rules
'_Good Code is self-documenting_'