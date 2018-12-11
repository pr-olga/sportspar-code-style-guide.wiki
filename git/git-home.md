# GIT Style Guide

## Branching

In order to preserve clear branching and commit structures and simplify updating (merging) divergent branches, use _subbranches_ of the main Issue Tracker. It looks as follows
 <img src="https://github.com/pr-olga/sportspar-code-style-guide/blob/master/diagram_branching.svg" width="100%" height="100%">


## Commit Messages

A commit messages consists of two parts: (i) title and (ii) body.

### Title

Title has a following syntax:
```
Tc: [commit type]: [Name of Trellocard]
```
- Tc := Trellocard
- commit types:
  1. __feat__: a new feature
  2. __fix__: a bug fix
  3. __docs__: changes to documentation
  4. __style__: formatting, missing semi colons, etc; no code change
  5. __refactor__: refactoring production code
  6. __test__: adding tests, refactoring test; no production code change
  7. __chore__: updating build tasks, package manager configs, etc; no production code change

### Body
Body contains short explanation of commit and its optional.