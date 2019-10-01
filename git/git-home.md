# GIT Style Guide

## Branching

In order to preserve clear branching and commit structures and simplify updating (merging) divergent branches, use _subbranches_ of the main Issue Tracker. It looks as follows:
 <img src="https://github.com/pr-olga/sportspar-code-style-guide/blob/master/diagram_branching.svg" width="60%" height="60%">

where:
 1. __dev__: develop
 1. __feature:__ feature/SSS-XXX
 2. __feature_x1:__ feature/SSS-XXX_[short name of assignment]

The structure has the following hierarchy:

```
develop
|_ feature/SSS-XXX
  |_ feature/SSS-XXX_x1
  |_ feature/SSS-XXX_x2
```

## Commit Messages

A commit message consists of two parts: (i) title and (ii) body.

### Title

Title has a following syntax:
```
Tc [number]: [commit type]: [short description]
```
- Tc := Trellocard
- commit types:
  1. __feat__: a new feature
  2. __fix__: a bug fix
  3. __docs__: changes to documentation
  4. __style__: formatting, missing semi colons, etc; no code change
  5. __refractor__: refractoring production code
  6. __test__: adding tests, refactoring test; no production code change
  7. __chore__: updating build tasks, package manager configs, etc; no production code change
  8. __patch__: add changes to vendor code 

### Body
Body contains short explanation of commit and its optional.