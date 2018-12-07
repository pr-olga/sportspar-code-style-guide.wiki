# SportSpar Code Style Guide

This Code Style Guide aims to lay out conventions and best practices for producing maintainable, scalable code that’s easy for other team members to understand and reuse. There are many opinions on the "ideal" style in the world of development. The current Style Guide tries to pick out the most appropriate system that is easy to adjust to the existing [_Coding Standards_](https://developers.shopware.com/developers-guide/coding-standards/) provided by _Shopware AG_. :soccer:

We adopt the General Coding Standards by Shopware, with some exceptions, i.e.:

1. Unix-like newlines (Line Feed/LF, \n)
2. 4 spaces for indenting, not tabs
  2.1 _2 spaces for indenting in CSS/Less_
3. UTF-8 without BOM File encoding
4. No trailing white spaces

Some explanations:
- There are many possibilities to configure standard line ending on OS:
  a. to disable git eol conversions completely by putting it in .gitconfig (`git config --global core.autocrlf false`)
  b. set the standard line ending in your editor (PhpStorm: _Setting &rarr; Editor &rarr; Code Style_, VS CODE: _small button  on the bottom right of editor_)
- If eol of your local project is not set up to Unix LF, you have to convert it to `\n` or check out the commit _a0c1f1cf_ (convert eol to \n) of _feature/SSS-371_ branch
- Shopware CSS coding style is characterized by very deeply nesting of selectors. It follows,  that the similar deeply nested selectors' structure must be represented in order to achieve the same specificity of the current selector. In some cases, it can result in a cascading structure up to seven levels, which, in turn, has a negative effect not only on performance but also on readability. For that reason, the code indenting for CSS/LESS-Files is __2__ and not 4.

## [CSS/LESS Code Style Guide](css/css-home)

## [JS Code Style Guide](js/js-home)

## [PHP Code Style Guide](php/php-home)

## [GIT Style Guide](git/git-home)
