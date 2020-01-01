# Welcome to the Javascript-RegExp-methods-match-and-test- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-methods-split-and-join-/wiki)|
[NEXT PROJECT  :arrow_forward: ](#)
***

With the help of [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) constructor, regular expressions should be possible to use.

Two methods should be of interest here:
1. [_**test**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/test)
2. [_**match**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/match)

🔖 It should be clarified that _**match**_ is a String method and not a RegExp.

The big difference between the two methods should be that _**test**_ prints a Boolean value to check for a match, while _**match**_ should print an array or null if it is used.

An example follows for both cases:

```javascript
var myString = "Hello World!";
var myRegExp = new RegExp("Hello");

//---test---//

// Searches for a match with the word "Hello" within "Hello World"
var result = myRegExp.test(myString);
// Outputs: true
console.log(result);


//---match---//

// Searches for a match with the word "Hello" within "Hello World"
result = myString.match(myRegExp);
// Outputs: ["Hello", index: 0, input: "Hello World!", groups: undefined]
console.log(result);
```

STILL IN WORK!