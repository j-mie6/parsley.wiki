Previously, in
[Basics of Combinators](https://github.com/j-mie6/Parsley/wiki/Basics-of-Combinators) and
[Building Expression Parsers](https://github.com/j-mie6/Parsley/wiki/Building-Expression-Parsers),
we've seen parsers for languages that do not account for whitespace. In this page I'll discuss
the best practices for handling whitespace in your grammars.

## Defining whitespace readers
The first step in the correct handling of whitespace is to build the small parsers that
recognise the grammar itself.  The two concerns usually are spaces and comments. For
comments, the combinator `combinator.manyUntil` is _very_ useful. For example:

```scala
import parsley.Parsley, Parsley._
import parsley.character.{whitespace, string, anyChar, endOfLine}
import parsley.combinator.{manyUntil, skipMany}

def token(str: String): Parsley[String] = attempt(string(str))

val lineComment = token("//") *> manyUntil(anyChar, endOfLine)
val multiComment = token("/*") *> manyUntil(anyChar, token("*/"))
val comment = lineComment <|> multiComment

val skipWhitespace = skipMany(whitespace <|> comment).hide
```

Here, the `manyUntil` combinator is used to read up until the end of the comment. You may
notice the `hide` method having been called on `skipWhitespace`. This handy operation
hides the "expected" error message from a given parser. In other words, when we have a
parse error, it isn't particularly useful to see in the suggestions of what would have
worked that we could type some whitespace! Producing informative and tidy error messages,
however, is a more general topic for another post. Now that we have the `skipWhitespace`
parser we can start using it!

## Lexemes
Lexemes are indivisible chunks of the input, the sort usually produced by a lexer in a
classical setup. The `token` combinator I defined above forms part of this: it uses `attempt`
to make an indivisible string, either you read the entire thing or none of it. The next piece
of the puzzle is a combinator called `lexeme`, which should perform a parser and then always
read spaces after it:

```scala
import parsley.Parsley, Parsley._

...

def lexeme[A](p: =>Parsley[A]): Parsley[A] = p <* skipWhitespace

implicit def implicitSymbol(s: String): Parsley[String] = lexeme(token(s))
```

With the `implicitSymbol` combinator, we can now treat all string literals as lexemes. This
can be very useful, but ideally this could be improved by also recognising whether or not the
provided string is a keyword, and if so, ensuring that it is not followed by another
alphabetical character. This is out of scope for this post, however, because as we'll see,
there is a better way of doing all of this. Now let's take the example from
[Building Expression Parsers](https://github.com/j-mie6/Parsley/wiki/Building-Expression-Parsers)
and see what needs to change to finish up recognising whitespace.

```scala
import parsley.Parsley, Parsley._
import parsley.character.{digit, whitespace, string, anyChar, endOfLine}
import parsley.combinator.{manyUntil, skipMany}
import parsley.expr.{precedence, Ops, InfixL}

def token(str: String): Parsley[String] = attempt(string(str))

val lineComment = token("//") *> manyUntil(anyChar, endOfLine)
val multiComment = token("/*") *> manyUntil(anyChar, token("*/"))
val comment = lineComment <|> multiComment
val skipWhitespace = skipMany(whitespace <|> comment).hide

def lexeme[A](p: =>Parsley[A]): Parsley[A] = p <* skipWhitespace

implicit def implicitLexeme(s: String): Parsley[String] = lexeme(token(s))

val number = lexeme(attempt(digit.foldLeft1[Int](0)((n, d) => n * 10 + d.asDigit)))

lazy val atom: Parsley[Int] = "(" *> expr <* ")" <|> number
lazy val expr = precedence[Int](
  atom,
  Ops(InfixL)("*" #> (_ * _)),
  Ops(InfixL)("+" #> (_ + _), "-" #> (_ - _)))
```

Other than introducing our new infrastructure, I've changed the characters in the original
parser to strings: this is going to make them use our new `implicitLexeme` combinator! Notice
how I've also marked the _whole_ of `number` as a lexeme: we don't want to read whitespace
between the digits, but instead after the entire number has been read. Now that we've done this
we can try running it on some input and see what happens:

```scala
expr.runParser("5 + \n6 /*hello!*/ * 7")
// returns Success(47)

expr.runParser(" 5 * (\n2 + 3)")
// returns Failure(..), talking about unexpected space at line 1 column 1
```

Ah, we've forgotten one last bit! The way we've set it up so far is that every lexeme reads
whitespace _after_ the token. This is nice and consistent and reduces any unnecessary extra
work reading whitespace before and after a token (which inevitably means whitespace will be
unnecessarily checked in between tokens _twice_). But this means we have to be careful to
read whitespace once at the very beginning of the parser. Using `skipWhitespace *> expr` as
our parser we run is the final step we need to make it all work. If we use `expr` in another
parser, however, we don't want to read the whitespace at the beginning in that case. It should
**only** be at the very start of the parser (so when `runParser` is called).

## Using `token.LanguageDef` and `token.Lexer`
Whilst everything we have done above is nice and instructive, in practice all this work is
already done for us with `token.Lexer`. By providing a suitable `token.LanguageDef`, we can
get a whole bunch of combinators for dealing with tokens for free. Some of these are very
powerful but they tend to follow the rules for literals like ints, floats and strings from
Haskell so they may not be well-suited to your needs. However, there is still plenty of
helpful (and optimised) functionality to be found inside. Let's see how our original parser
would compare:

```scala
import parsley.Parsley, Parsley._
import parsley.character.{digit, isWhitespace}
import parsley.combinator.{manyUntil, skipMany, eof}
import parsley.expr.{precedence, Ops, InfixL}
import parsley.token.{LanguageDef, Lexer, Parser}

val lexer = new Lexer(LanguageDef.plain.copy(
    commentLine = "//",
    commentStart = "/*",
    commentEnd = "*/",
    space = Predicate(isWhitespace)
  ))

implicit def implicitSymbol(s: String): Parsley[String] = lexer.symbol_(s)

val number = lexer.decimal
lazy val atom: Parsley[Int] = "(" *> expr <* ")" <|> number
lazy val expr = precedence[Int](
  atom,
  Ops(InfixL)("*" #> (_ * _)),
  Ops(InfixL)("+" #> (_ + _), "-" #> (_ - _)))

val p = lexer.whiteSpace *> expr <* eof
p.runParser("5 + \n6 /*hello!*/ * 7") // Success(47)
p.runParser(" 5 * (\n2 + 3)")         // Success(25)
```

This is not only more efficient, but takes a lot of the work away from us, notice that,
in particular, the `number` parser from before is just the same as `lexer.decimal`. This
will already handle the whitespace and atomicity of the token for us. It is well worth
having a play around with this functionality and getting used to it!


## Indentation-sensitive Grammars
TODO