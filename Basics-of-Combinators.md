Parsley is a _parser combinator_ library. In contrast to a parser generator library, like ANTLR,
this allows the users to build their parsers as part of the _host_ language: in this case Scala.
This is called being an _embedded Domain Specific Language_ or eDSL. Practically, this is useful
because it allows you to factor out repeated parts of your grammars and make them reusable, as well
as using all the language features normally at your disposal to create the grammars too. This page
will touch on both of those ideas. Another advantage is that there is less boiler-plate compared
with _some_ parser generators: you don't need to convert between the AST the generator produces and
your own, you can parse straight into the desired type.

### Contents
* [Part I: Basic Combinators and Sequencing](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators#part-i-basic-combinators-and-sequencing)
  * [What ties `char` and `anyChar` together](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators#what-ties-char-and-anychar-together)
  * [Changing the result type](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators#changing-the-result-type)
  * [Putting the pieces together: Building `string`](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators#putting-the-pieces-together-building-string)
  * [Part I takewaways](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators#takeaways)
* [Part II: Choice and Handling Failure](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators#part-ii-choice-and-handling-failure)
  * [Alternatives](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators#alternatives)
  * [Backtracking](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators#backtracking)
  * [Lookahead](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators#lookahead)
  * [Part II takeaways]()
* [Interlude: Regex Parser Examples](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators#interlude-regex-parser-examples)
* [Part III: Recursive Context-Free Parsers](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators#part-iii-recursive-context-free-parsers)
  * [Recursion via Laziness](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators#recursion-via-laziness)
  * [Example: Parsing Boolean Expressions](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators#example-parsing-boolean-expressions)
  * [Higher-Order Example: Defining `many`](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators#higher-order-example-defining-many)

<a name="headers"/>

## Part I: Basic Combinators and Sequencing
We'll start really basic: just reading a character or two and seeing how to combine the results
using _combinators_. For a first look, we will just parse one of any character. If you are familar
with regex, this would match the pattern `(.)`.

```scala
import parsley.Parsley
import parsley.character.anyChar

val p: Parsley[Char] = anyChar
p.runParser("a") // returns Success('a')
p.runParser("1") // returns Success('1')
p.runParser("")  // returns Failure(..)
```

The `Parsley` type is the type of parsers. The type parameter `Char` here represents what type
the parser will return when it has been executed using `runParser(input)`. Soon we will see an
example with a different type. Parsers, when executed, return a `Result[A]` for whatever `A` the
parser returned: this is one of `Success` containing the value or `Failure` containing an error
message. This is the basic workflow when using parsers. The `anyChar` parser will read any single
character, no matter what (so long as there is one to read). It isn't particularly useful though,
so lets match specific characters instead and parse _two_ of them this time. The regex for this
would be `(ab)`.

```scala
import parsley.Parsley, Parsley._
import parsley.character.char

val ab: Parsley[(Char, Char)] = char('a') <~> char('b')

ab.runParser("ab") // returns Success(('a', 'b'))
ab.runParser("a") // returns Failure(..)
```

A few new things have appeared in this new example. Firstly, notice that, unlike before, we are
now importing `Parsley._`, which enables the operators on parsers (to understand why this is, you
can read [Understanding the API](https://github.com/j-mie6/Parsley/wiki/Understanding-the-API)).
The `char` combinator is also new: given a specific character it will parse that character only.
We'll see how you can define this and `anyChar` in terms of another, more general, combinator soon.
Notice that the type of `ab` is no longer just a `Parsley[Char]`, but a `Parsley[(Char, Char)]`:
this is due to the `<~>` combinator with the following type (in a psuedo-syntax, for simplicity).

```scala
(_ <~> _): (p: Parsley[A], q: Parsley[B]) => Parsley[(A, B)]
```

What this combinator does (pronounced "paired") is that it first parses `p`, then `q` afterwards
and then combines their results into a tuple. Suppose we had `char('a') <~> char('b') <~> char('c')`
then this would have type `Parsley[((Char, Char), Char)]`. This is the first example of a sequencing
combinator. There are two other combinators that look similar:

```scala
(_ ~> _): (p: Parsley[A], q: Parsley[B]) => Parsley[B]
(_ <~ _): (p: Parsley[A], q: Parsley[B]) => Parsley[A]
```

They are pronounced `then` and `then discard` respectively. Again, they both parse both `p` and then
`q`, but they only return the result they are "pointing" at. Notice that `<~>` points at _both_
results. These are more commonly known as `*>` and `<*`, but they are otherwise identical, so use
whatever resonates more strongly with you. We'll see soon how we can define them in terms of `<~>`
to get a sense of how combinators can be built up in terms of more primitive ones.

### What ties `char` and `anyChar` together
We've seen both `char` and `anyChar` can be used to read characters, there is, however, a more
primitive one which can be used to implement them both. This combinator is called `satisfy` and
has the following type:

```scala
def satisfy(predicate: Char => Boolean): Parsley[Char]

def char(c: Char): Parsley[Char] = satisfy(_ == c)
val anyChar: Parsley[Char] = satisfy(_ => true)
```

The combinator `satisfy` takes a function, and will read a character when the predicate returns
`true` on that character, and fails otherwise. This makes `satisfy` a bit more versatile and it can
be used to implement a wide range of functionality. For example, we can implement a parser that
reads digits using `satisfy`:

```scala
import parsley.Parsley
import parsley.character.satisfy

val digit = satisfy(_.isDigit)
digit.runParser("1") // returns Success('1')
digit.runParser("2") // returns Success('2')
digit.runParser("a") // returns Failure(..)
```

This is, however, already implemented by `parsley.character.digit`. Parsley is very rich in terms
of the combinators it supports out of the box, so do hunt around before reinventing the wheel!

### Changing the result type
It's all well and good being able to sequence together reading single characters, but this doesn't
exactly scale well to larger, more complex, parsers. Indeed, it's likely we aren't interested in an
increasing deeply nested tuple! A good starting point for this is the humble `map` combinator:

```scala
(_.map(_)): (p: Parsley[A], f: A => B) => Parsley[B]
```

This can be used to change the result of a parser `p` with the parser `f`, presumably into something
more useful. Let's see a couple of examples of this in action! Firstly, let's suppose we wanted
our `digit` combinator from before to return an `Int` instead of a `Char`...

```scala
import parsley.Parsley, Parsley._
import parsley.character.satisfy

val digit: Parsley[Int] = satisfy(_.isDigit).map(_.asDigit)
digit.runParser("1") // returns Success(1)
```

Here we can see that the digit parser is no longer type `Parsley[Char]` but type `Parsley[Int]`.
This is because the `asDigit` method on `Char` returns an `Int`. To reinforce how this works,
let's see how `~>` and `<~` can be made out of a combination of `<~>` and `map`:

```scala
p ~> q == (p <~> q).map(_._2)
p <~ q == (p <~> q).map(_._1)
```

The first definition pairs `p` and `q` together, and then takes the second element of the pair with
`map`, and the second definition does the same but instead takes the _first_ element of the pair.
Now, using this tupling approach paired with `map`, we can do a lot of stuff! However, there is a
more general strategy to do this:

```scala
def lift2[A, B, C](f: (A, B) => C, p: Parsley[A], q: Parsley[B]): Parsley[C]

// pairs p and q's results together
p <~> q = lift2[A, B, (A, B)]((_, _), p, q)
// adds the result of p onto the list result of ps
p <::> ps = lift2[A, List[A], List[A]](_ :: _, p q)
// applies a function from pf onto the value from px
pf <*> px = lift2[A => B, A, B]((f, x) => f(x), pf, px)
...
```

The `lift` _family_ of combinators are great for combining `n` parsers with an arity `n` function.
For instance, `map` is actually the same as a `lift1`. And above we can see that `lift2` can
implement a bunch of useful combinators. In particular, let's see how we can use `<::>` to implement
a way of reading `String`s instead of just `Char`s!

### Putting the pieces together: Building `string`
Our new challenge is going to be making an implementation of the `string` combinator. Obviously,
this combinator already exists in the library, so we can play around with it first to see how it
works:

```scala
import parsley.Parsley
import parsley.character.string

val abc = string "abc"
abc.runParser("abc") // returns Success("abc")
abc.runParser("abcd") // returns Success("abc")
abc.runParser("ab") // returns Failure(..)
abc.runParser("a bc") // returns Failure(..)
abc.runParser("dabc") // returns Failure(..)
```

Notice how the result of the parser is a string. The `string` combinator reads a specific string
exactly. Here are a couple more examples to help you get your head around everything we've seen so
far:

```scala
import parsley.Parsley, Parsley._
import parsley.character.{char, string}

(string "abc" <* char 'd').runParser("abcd") // returns Success("abc")
(string "abc" ~> char 'd').runParser("abcd") // returns Success('d')
(string "abc" <~> char 'd').runParser("abcd") // returns Success(("abc", 'd'))
```

Now let's start building the `string` combinator from scratch! Bear in mind, that unlike in Haskell,
a Scala string is not `List[Char]` but is the Java `String`. This makes it a little more annoying to
implement, since we'll have to convert a `List[Char]` into a `String` at the end, with `map`.

```scala
import parsley.Parsley, Parsley._

def string(str: String): Parsley[String] = {
    def helper(cs: List[Char]): Parsley[List[Char]] = ???
    helper(str.toList).map(_.mkString)
}
```

We've started here by defining the `string` function, and made the skeleton of an internal helper
function that will turn a list of characters into a parser that reads that list of characters and
returns them all. The main body of the function uses this, and afterwards maps the `_.mkString`
method on lists to convert the result back into a string. Now we need to focus on the helper.
The first step is to consider how to handle the empty string. For this we need another very handy
combinator called `pure`, which reads no input and returns what's given to it:

```scala
import parsley.Parsley, Parsley._

// def pure[A](x: A): Parsley[A]
// pure(7).runParser("") returns Success(7)
def helper(cs: List[Char]): Parsley[List[Char]] = cs match {
    case Nil     => pure(Nil)
    case c :: cs => ???
}
```

Now the question is how to handle the recursive case? Well in the base case we transformed the
empty list into a parser that returns the empty list. We'll follow that same shape here and use
`<::>`!

```scala
import parsley.Parsley, Parsley._
import parsley.character.char

def helper(cs: List[Char]): Parsley[List[Char]] = cs match {
    case Nil     => pure(Nil)
    case c :: cs => char(c) <::> helper(cs)
}
```

What happens here is that we take each character in the string, convert it to a parser that reads
that specific character, and then add that onto the front of reading the rest of the characters. In
full:

```scala
import parsley.Parsley, Parsley._
import parsley.character.char

def string(str: String): Parsley[String] = {
    def helper(cs: List[Char]): Parsley[List[Char]] = cs match {
        case Nil     => pure(Nil)
        case c :: cs => char(c) <::> helper(cs)
    }
    helper(str.toList).map(_.mkString)
}

// string "abc" == (char('a') <::> (char ('b') <::> (char 'c' <::> pure(Nil)))).map(_.mkString)
```

Hopefully, this gives some intuition about how we can start to sequence together larger and larger
building blocks out of smaller ones. It's also a lesson in how Scala can be used to help you build
your parsers up! Again, the `string` combinator is already provided to you (and optimised) so be
sure to check around in `parsley.character` and `parsley.combinator` for combinators that might
already fit your needs. That's about everything there is to say about sequencing and combining
results, so next up is looking at _choice_.

#### Takeaways
* Characters can be read using combinators found in `parsley.character`
* To sequence two things but only use the result of one, you'll want `*>/~>` or `<*/<~`
* The result of a parser can be changed using `map`
* `N` parser's results can be combined using the `liftN` combinators with an arity `N` function
* Larger combinators are built out of smaller ones using regular Scala functionality

## Part II: Choice and Handling Failure
Most practical parsers aren't just a straight line like `string` or reading a bunch of characters,
usually there are choices to be made along the way.

### Alternatives
When parsers fail to recognise some input, most of the time, there is an alternative branch that
could have been taken instead.

### Backtracking

### Lookahead

#### Takeaways

## Interlude: Regex Parser Examples

## Part III: Recursive Context-Free Parsers

### Recursion via Laziness

### Example: Parsing Boolean Expressions

### Higher-Order Example: Defining `many`

#### Takeaways

## What Next?
The next logical step once you've digested this page, is to go and have a play around yourself! When
you feel ready, you should take a look at the
[Building Expression Parsers](https://github.com/j-mie6/Parsley/wiki/Building-Expression-Parsers)
page to start seeing how recursive parsers can go wrong, and what the typical strategies are of
addressing this.