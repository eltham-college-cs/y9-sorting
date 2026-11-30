# Y9 Sorting · interactive workbooks

Static site for GitHub Pages. No build step. Same style as `y9-searching`.

```
index.html            landing page
lesson-1/index.html   Lesson 1 · Bubble Sort Code Builder (Task 4)
lesson-2/index.html   Lesson 2 · Insertion Sort Stepper (Task 4, no code)
```

## Lesson 1 · Bubble Sort Code Builder
- Route A: 9 lines, each checked with plain-English feedback. The code is kept simple on purpose: two `for` loops (`i` and `j`, both `< nums.Length - 1`) and a `temp` swap, with no `swapped` flag and no `- i`. Route B: brief, requirements, toolbox and test plan.
- Two **compulsory** traces on {5, 2, 4, 1, 3}: A is the list after each pass (2 4 1 3 5 / 4 swaps, 2 1 3 4 5 / 2, 1 2 3 4 5 / 1, 1 2 3 4 5 / 0). B is pass 1, step by step. Lists can be typed with spaces, commas or braces.
- CodeBash (Year 9 Programming › Searching and Sorting, task 1900): *C# · Bubble Sort: Sort Five Numbers*. The starter reads 5 numbers into `nums`, and students paste their loops under it.
- localStorage key `y9-bubble-builder-v1`. Teacher mode `#teacher`.

## Lesson 2 · Insertion Sort Stepper
- Part 1: the sorted part is left of a gold line. Students click the gap where the next card belongs and get hints when they're wrong. 3 perfect sorts finish Part 1.
- Part 2: two **compulsory** traces with columns card inserted / list after / shifts. A {7, 3, 9, 2, 5} and B {8, 1, 6, 4}.
- localStorage key `y9-insertion-stepper-v1`. Teacher mode `#teacher`.
