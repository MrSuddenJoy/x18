# API structure

## Language

API is written in vanilla `JavaScript`

## Code structure

`x18` API is organised in **classess**, **methods** and **units**.&#x20;

### Class

The most general form of API. Used as a form of container for other members.  Each class is in separate file (`*.class.js`)

Example of class is `LoginRequestHandler.class.js` file.

### Methods

Resides inside classess that groups them by shared goal. One class can have multiple methods (both public & private).

Example of method is `sanitizeUserNameLoginField()` method

### Units

Units can be:

* `constant`
* `var`/`let`
* `post`/`get`/`put`/`req`/`res`, etc
