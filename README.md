# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). 

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

### indexOf()
The ``indexOf()`` method of Array instances takes an **element** to locate in the array returns the first index at which a given element can be found in the array, or -1 if it is not present.

* The ``indexOf()`` method compares searchElement to elements of the array using [strict equality](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Strict_equality) (the same algorithm used by the ``===`` operator). NaN values are never compared as equal, so ``indexOf()`` always returns -1 when searchElement is ``NaN``.

* The ``indexOf()`` method is [generic](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#generic_array_methods). It only expects the ``this`` value to have a ``length`` property and integer-keyed properties.

```javascript
const beasts = ["ant", "bison", "camel", "duck", "bison"];

console.log(beasts.indexOf("bison"));
// Expected output: 1
```
### findIndex()
The ``findIndex()`` method allows you to search for an element based on a **condition** or **callback** function, rather than an exact match. It also returns the index of the first element that satisfies the condition—or -1 if none do.

```js
const numbers = [5, 12, 8, 130, 44];
const largeNumberIndex = numbers.findIndex(num => num > 10);
console.log(largeNumberIndex); // 1 (because 12 is the first number > 10)
```
### Summary
You would use ``indexOf()`` when you know the exact value you’re searching for (like "bison" or 42).

You would use ``findIndex()`` when you need to find an element that meets a specific condition (for example, “the first number greater than 10” or “the first object with an active status”).