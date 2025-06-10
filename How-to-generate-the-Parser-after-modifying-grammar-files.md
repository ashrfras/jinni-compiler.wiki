# Parser Generation and Updates

This document outlines the steps to generate a parser from `grammar.json` and the necessary updates to the generated parser file.

## Generating the Parser

To generate the parser, use the following command:

```bash
jison grammar.jison -o jparser.mjs
```

This command will create the jparser.mjs file from the specified grammar.jison file.

## Modify the lexer

If you modified the lexing part (adding or removing tokens), you need to mirror those updates to lexonly.json file, then generate:

```bash
jison lexonly.jison -o jlexer.mjs
```

## Updates to jparser.mjs

After the jparser.mjs file is generated, make the following updates:

**1- Make the parse function asynchronous:**

* Locate the parse function at around line 2224.
* Update the function definition to be asynchronous as follows:

```javascript
parse: async function parse(input)
```

**2- Make the performAction function asynchronous:**

* Find the performAction function at around line 88.
* Change the function definition to be asynchronous:

```javascript
performAction: async function anonymous
```

**3- Move import statements to the top of the document:**
* Locate the following code block around line 80 and move it to the top of the jparser.mjs file:

```javascript
import SymbolScopes from './SymbolScopes.mjs';
import vfs from './vfs.mjs';
import ErrorManager from './ErrorManager.mjs';
import ImportManager from './ImportManager.mjs';
import Symbol from './Symbol.mjs';
export var createParser;
```

**4- Add await to the performAction call:**
* Find the line around 2432 where performAction is called and update it to include await:

```javascript
r = await this.performAction.apply
```

**5- Modify the createParser function:**
* Find the line around 2543:

```javascript
function createParser (yy) {
```

* And change it to:

```javascript
createParser = function (yy)
```

**6- Initialize ErrorManager variables:**
* Add ErrorManager lines right after lexer declaration:

```javascript
// right after this line
var lexer = Object.create(this.lexer);
// add these two lines
ErrorManager.lexer = lexer;
ErrorManager.input = input;
```

## Updates to jlexer.mjs

**1- Export the lexer:**

Find this line at around line number 74:

```javascript
var jlexer = (function(){
```

And change it to:
```javascript
export let jlexer = (function(){
```

**2- Remove unecessary module code:**

Find this line at around 719:

```javascript
if (typeof require !== 'undefined' && typeof exports !== 'undefined') {
```

And remove everything starting that line down to the end of the file (16 lines).