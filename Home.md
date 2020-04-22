# Welcome to the Javascript-RegExp-methods-match-and-test- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-methods-split-and-join-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-implict-binding-of-this-/wiki)
***
Personal Note :bowtie::
```
This entire mini project is not designed as a regular expression tutorial.
Please, use the links in the footer to find out about regular expressions in Javascript.
The project could then be used as a simple test for the newly acquired regular expressions skills.
```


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

The output for the method _**match**_ should be read as follows:
* _**"Hello"**_ should be the match
* _**index**_ should be the position where the match was found
* _**input**_ should be the text in which the search was done

Personal Note :wink::
```
For this mini project a research for the output element "groups" was not needed, 
but there should be a link which could contain more information found in 
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions/Groups_and_Ranges
```
Also RegExp should give the opportunity to set flags.
Flags could be used to adavnce the search.

An example follows:
```javascript
var myString = "Hello World! Hello Person!";
var myRegExp = new RegExp("Hello", "g");

//---test---//

// Searches globaly for all matches 
// with the word "Hello" within "Hello World! Hello Person!"
var result = myRegExp.test(myString);
// Outputs: true
console.log(result);


//---match---//

// Searches globaly for all matches 
// with the word "Hello" within "Hello World! Hello Person!"
result = myString.match(myRegExp);
// Outputs: ["Hello", "Hello"]
console.log(result);
``` 

There should be a lot more flags, but only two should be relevant in this mini project to keep things simple.
These two would be:
* _**g**_ should mean global search. It should look for all matches in the entire string and store them in an array.

* _**i**_ should mean search without taking upper and lower case into account. It should look for the first match and store it in an array.


## Content

The user interaction part could look like the content as seen below by starting "**index.html**" in a web browser and interacting with its features.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-RegExp-methods-match-and-test-/blob/master/wiki_images/Figure1.gif)

* Dropdown box "_Search for:_" should contain a variety of possible regular expressions.

* Dropdown box "_Use flag(s)_" should contain four flag options. These would be "_none_","_g_", "_i_" and "_ig_".

* "_Used tokens_" within area "_Recreate RegEx Code_" would show the user given tokens which are triggered by pressing the buttons found in the "_RegEx token_" area.

* 🅱️ utton "_Literal string_" would output _**ltrStr**_ when pressed.
* 🅱️ utton "_Or_" would output _**|**_ when pressed.
* 🅱️ utton "_Wildcard character_" would output _**.**_ when pressed.
* 🅱️ utton "_Character line up OPEN_" would output _**[**_ when pressed.
* 🅱️ utton "_Character line up CLOSE_" would output _**]**_ when pressed.
* 🅱️ utton "_Range of letters/numbers_" would output _**-**_ when pressed.
* 🅱️ utton "_Not/Negate_" would output _**^**_ when pressed.
* 🅱️ utton "_One or more times_" would output _**+**_ when pressed.
* 🅱️ utton "_Zero or more times_" would output **_*_** when pressed.

* 🅱️ utton "_DELETE ALL_" would reload the page and thus would delete all changes made when pressed.
* 🅱️ utton "_START_" would check whether the user token matches the system solution, which depends on the selected regular expression.

* Area "_Result_" should contain the results of the methods _**match**_ and _**test**_.
* Area "Text" should contain the text in which the search is done.

To use the project just download the files and execute "_**index.html**_". Note that all files(folder "_**wiki_images**_" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.