## General Meta Rules
'_Good Code is self-documenting_'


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

Explain code as needed, where possible. Use comments to explain code: What does it cover, what purpose does it serve, and why is the respective solution used or preferred?

Those __Descriptions__ must have the following format:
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