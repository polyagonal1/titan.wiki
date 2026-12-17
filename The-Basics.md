## The Basic Program

The classic hello world code is written like this:

`print Hello world`

Breaking the program down:
* `print` function outputs the parameters after it
* `Hello world` is the parameters of the function

**SO** the program outputs "Hello world"

***

## Variables

Variable can be assigned with a `=` for example:

`x = 5`

The variable `x` now has the value `5` This means if you reference it later, keeps the same value:

`print {x}` _THIS OUTPUTS "5"_

`{}` lets you insert numbers in a print statement, they can also be used in current with text:

`print The value of x is {x}` _THIS OUTPUTS "The value of x is 5"_

## Data types

There are 5 datatypes:

* Integer (whole numbers) e.g. `5`
* Decimal (fractional numbers) e.g. `3.14`
* Text (text) e.g. `Hello`
* Condition (true or false) e.g. `true`
* Array (a collection of lots of data) e.g. `{john = {age = 36, male}}`

All these datatypes are assigned using "="

## Numbers

### Integer

Can store any whole numbers, positive or negative

### Decimal

Can store any number with a fractional part

Titan can support recurring decimals (17/90 = 0.1.8 _THAT IS 0.188888888888888..._)

### Arithmetic

Arithmetic is done like in mathematics but instead of × and ÷ it is * and /

`x = 5 * (6 + 3)` _X IS 45_

## Text

Any piece of text, it doesn't matter (known in other languages as a string)

### Text methods

Text methods are performed using the `text` keyword. The common text methods are:
* `text.concat` -Takes two pieces of text and glues them together
* `text.subtext` -Takes a piece of text and cuts a piece out out of it

