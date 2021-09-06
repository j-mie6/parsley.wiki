Previously, in
[Effective Whitespace Parsing](https://github.com/j-mie6/Parsley/wiki/Effective-Whitespace-Parsing)
we saw how we could extend our parsers to handle whitespace. In this wiki post we'll finally address
error messages. Thoughout all the other entries in this series I have neglected to talk about error
messages at all, but they are a very important part of a parser. Recently, Parsley 2.6.1 overhauled
the entire way error messages work and what they look like, and Parsley 3.0.0 added the `ErrorBuilder`
mechanism, so I will be targeting 3.0.0 and above for this post.

# Adjusting Error Content
I'm going to start with the parser from last time, but before we introduced the `Lexer` class. The
reason for this is that the `Lexer` functionality has error messages baked into it, which means this
post would be even shorter! It's not perfect, however, but it does make some good error messages for
your basic lexemes. There is nothing stopping you from using the techniques here to change those
messages if you wish though. Simply put: the original grammar has more room for exploration for us.

```scala
import parsley.Parsley, Parsley._
import parsley.character.{digit, whitespace, string, anyChar, endOfLine}
import parsley.combinator.{manyUntil, skipMany, eof}
import parsley.expr.{precedence, Ops, InfixL}

object lexer {
    private def token(str: String): Parsley[String] = attempt(string(str))
    private implicit def implicitLexeme(s: String): Parsley[String] = lexeme(token(s))

    private val lineComment = "//" *> manyUntil(anyChar, endOfLine)
    private val multiComment = "/*" *> manyUntil(anyChar, "*/")
    private val comment = lineComment <|> multiComment
    private val skipWhitespace = skipMany(whitespace <|> comment)

    private def lexeme[A](p: =>Parsley[A]): Parsley[A] = p <* skipWhitespace
    def topLevel[A](p: =>Parsley[A]): Parsley[A] = skipWhitespace *> p <* eof

    val number = lexeme(attempt(digit.foldLeft1[Int](0)((n, d) => n * 10 + d.asDigit)))

    object implicits {
        implicit def implicitLexeme(s: String): Parsley[String] = lexeme(token(s))
    }
}

object expressions {
    import lexer.implicits.implicitLexeme
    import lexer.{number, topLevel}

    lazy val atom: Parsley[Int] = "(" *> expr <* ")" <|> number
    lazy val expr = precedence[Int](atom)(
    Ops(InfixL)("*" #> (_ * _)),
    Ops(InfixL)("+" #> (_ + _), "-" #> (_ - _)))

    val p = topLevel(expr)
}
```

So, before, we saw how this ran on succesful cases. Let's now start to see how it works on _bad_
input.

```
expressions.p.parse("5d")
(line 1, column 2):
  unexpected "d"
  expected "*", "+", "-", "/*", "//", digit, end of input, or whitespace
  >5d
    ^
```

Let's start by breaking this error down first and understanding what the components of it are and
why this information has appeared. The first line of the error reports the line and column number
of the message (in Parsley hard tabs are treated as aligning to the nearest 4th column). If you are
using `parseFromFile` then this will also display the filename. The last two lines always show the
location at which the error occured. This is going to be _the point_ at which the error that
eventually ended up being reported occured, _not_ necessarily where the parser ended up. This can
be improved in the future. Next you can see the _unexpected_ and _expected_ clauses. The unexpected
"d" here is telling us roughly what we already knew. The expected clause on the other hand tells us
all the things we could have used to fix our problem. There is definitely a lot of noise here though.

First let's just make sure we understand where each of these alternatives came from. Firstly, it's
clear that since the last thing we read was a 5, a good way of carrying on would be reading another
digit to make the number bigger. We could also read a space or start a comment as a way of making
more progress too. Of course, another way we could make progress would have been using one of the
operators and in the process continued our expression. Finally we could simply remove the d and it
would run perfectly fine. Notice how `(` and `)` are not suggested as alternatives despite appearing
in the parser: `5(` or `5)` makes no sense either. As another small example, let's see what happens
to the error if we add a space between the 5 and the d.

```
expressions.p.parse("5 d")
(line 1, column 3):
  unexpected "d"
  expected "*", "+", "-", "/*", "//", end of input, or whitespace
  >5 d
     ^
```

Neat, so this time round `digit` is no longer a valid alternative: clearly the number has come to
an end because we wrote a space. But the other possibilities from before are still valid. So, how
can we start making improvements? There are seven combinators available to us for this purpose:

* `.label` or `?` is the most common combinator you'll be using. It influences the way an _expected_
  behaves for the parser it annotates. Importantly, if the parser it is annotating failed _and_
  consumed input in the process, then the label will not be applied. We'll see an example of why
  this is useful later.
* `fail` is useful, but a bit of a sledgehammer. When `fail` (or any of its derivative combinators
  like `guardAgainst`) is used, it removes the unexpected and expected information and just replaces it
  with a given message. If there are multiple `fail`s that appear in the same message, they are
  each written on a newline.
* `unexpected` is the least commonly used combinator in practice. When it is used, it will,
  like `fail`, immediately fails except it reports a custom unexpected message. Currently, only
  one unexpected message can be present in the error at once, so this is not very useful unless you
  really know what you are doing.
* `.hide` is a method that removes the output of a parser from the error, it is essentially a nice
  name for `.label("")`
* `.explain` is a method that can provide _reasons_ for a parser's failure. If the parser can recover
  and move onto other alternatives, the reasons may be lost. But they can still be quite nice when
  used in the correct place!
* `amend` and `entrench` are a pair of combinators that work together to correct the position of
  some error messages. These are quite rare in practice.

All of these can be found in the `parsley.errors.combinator` module.

## Using `label`
From this section, we are only going to be using `label` and `hide`, as they are by far the most useful
and effective of the five methods. That being said, `explain` can be _very_ useful, but we'll find
there are no compelling use-cases for it in this example. Let's start off by giving a label to
`comment` and see what happens:

```scala
import parsley.errors.combinator._
...
val comment = (lineComment <|> multiComment).label("comment")
...
```

Now let's run our parser from before:

```
expressions.p.parse("5d")
(line 1, column 2):
  unexpected "d"
  expected "*", "+", "-", comment, digit, end of input, or whitespace
  >5d
    ^
```

Nice! So, if you compare the two, you'll notice that `"/*"` and `"//"` both disappeared from the
message, but `comment` was added. You can tell when `label` is being used because there are not
quotes surrounding the items. Knowing this, you can probably guess that `digit`, `eof`, and
`whitespace` all have error labels of their own.

### Using `hide` to trim away junk
This is a good start, but normally we might say
that whitespace suggestions in an error message are normally just noise: of course we expect to be
able to write whitespace in places, it's not _usually_ the solution to someone's problem. This makes
it a good candidate for the `hide` combinator:

```scala
import parsley.errors.combinator._
...
val skipWhitespace = skipMany(whitespace <|> comment).hide
...
```

Now let's check again:

```
expressions.p.parse("5d")
(line 1, column 2):
  unexpected "d"
  expected "*", "+", "-", digit, or end of input
  >5d
    ^
```

Great! The `hide` combinator has removed the information from the error message, and now it's
looking a lot cleaner. But what if we started writing a comment, what would happen then?

```
expressions.p.parse("5/*")
(line 1, column 4):
  unexpected end of input
  expected "*/" or any character
  >5/*
      ^
```

So, as I mentioned earlier, `hide` is just a `label`, and `label` will not relabel something if it
fails and consumes input. That means, by opening our comment but not _finishing_ it, we can see
some different suggestions. In this case, end of input is not allowed, and any character will work
to extend the comment, but clearly `*/` is a way to properly end it. Let's add a label to that,
however, to make it a bit friendlier:

```scala
...
val lineComment = "//") *> manyUntil(anyChar, endOfLine.label("end of comment"))
val multiComment = "/*" *> manyUntil(anyChar, "*/".label("end of comment"))
...
```

Now we get a more informative error message of:

```
expressions.p.parse("5/*")
(line 1, column 4):
  unexpected end of input
  expected any character or end of comment
  >5/*
      ^
```

Great! Now let's turn our attention back to expressions and not whitespace.

### Labelling our numbers
Let's take a look at a very simple bad input and see how we can improve on it:

```
expressions.p.parse("d")
(line 1, column 1):
  unexpected "d"
  expected "(" or digit
  >d
   ^
```

So this time, we can see two possible ways of resolving this error are opening brackets, or a
`digit`. Now `digit` is really a poor name here, what we really mean is `integer` or `number`:

```scala
...
val number = lexeme(attempt(digit.foldLeft1[Int](0)((n, d) => n * 10 + d.asDigit))).label("number")
...
```

Now we get, the following, nicer error message:

```
expressions.p.parse("d")
(line 1, column 1):
  unexpected "d"
  expected "(" or number
  >d
   ^

expressions.p.parse("5x")
(line 1, column 2):
  unexpected "x"
  expected "*", "+", "-", digit, or end of input
  >5x
    ^
```

But notice in the second error message, again we have been given `digit` and not `number` as our
alternative. This is good, once we've started reading a number by reading `5` it would be
inappropriate to suggest a number as a good next step. But `digit` here is not particularly descriptive
and we can do better still:

```scala
...
val number =
    lexeme(attempt(
        digit.label("end of number").foldLeft1[Int](0)((n, d) => n * 10 + d.asDigit)
    )).label("number")
...
```

This gives us, again, a much nicer message:

```
expressions.p.parse("5x")
(line 1, column 2):
  unexpected "x"
  expected "*", "+", "-", end of input, or end of number
  >5x
    ^
```

### Merging multiple labels
With an example grammar as small as this, I think we are almost done here! The last thing we could
improve is the repetition of `"*"`, `"+"`, and `"-"`. Really, we know that there is nothing special
about any of them individually, so we could more concisely replace this them with `arithmetic operator`,
or since we only have arithmetic operators here `operator` will do. we don't need to do anything
special here, when multiple labels are encountered with the same name, they will only appear once!

```scala
...
lazy val expr = precedence[Int](atom)(
  Ops(InfixL)("*".label("operator") #> (_ * _)),
  Ops(InfixL)("+".label("operator") #> (_ + _), "-".label("operator") #> (_ - _)))
...
```

Now we arrive at our final form:

```
expressions.p.parse("5x")
(line 1, column 2):
  unexpected "x"
  expected end of input, end of number, or operator
  >5x
    ^

expressions.p.parse( 67 + )
(line 1, column 7):
  unexpected end of input
  expected "(" or number
  > 67 +
         ^
```

Great! Now obviously you could take this even further and make `"("` become `opening parenthesis`
or something, but I don't really feel that adds much.

## Wrapping up the Expression Example
Hopefully, you get a sense of how much of an
art form and subjective writing good error messages is, but Parsley provides decent error messages
out of the box (now based on `megaparsec`'s error messages from Haskell). It doesn't have to be hard
though, so just play around and see what feels right. I would say, however, there is an interesting
phenomenon in the programming languages and compilers community:
**compiler writers write error messages that are tailored for compiler writers**. It's an
interesting problem when you think about it: the person who writes error messages is a compiler
expert, and so they often rely on the concepts they understand. That means they are more prone to
including the names of stuff in the grammar to describe syntax problems, and so on. While this is
great for experts and compiler writers, it seemingly forgets people who are new to programming or
this "grammar" in particular. That can make error messages needlessly intimidating for the average
Joe. The take home from this is to try and avoid labelling `expr` with `.label("expression")`,
because that just ends up making something that is no longer useful or informative:

```
expressions.p.parse("")
(line 1, column 1):
  unexpected end of input
  expected expression
  >
   ^
```

What use is that to anybody? The same idea applies to statements, and various other abstract
grammatical notions. Something like
`"expected if statement, while loop, for loop, variable declaration, or assignment"` is so much more
meaningful than `"expected statement"`. I would ask that you keep that in mind 🙂. To conclude our
work with this parser, here is the full code of the finished product. Obviously, with the
`Lexer`, some of this work is already done, but you can still apply the lessons learnt here to the
wider parser!

```scala
import parsley.Parsley, Parsley._
import parsley.character.{digit, whitespace, string, anyChar, endOfLine}
import parsley.combinator.{manyUntil, skipMany, eof}
import parsley.expr.{precedence, Ops, InfixL}
import parsley.errors.combinator._

object lexer {
    private def token(str: String): Parsley[String] = attempt(string(str))
    private implicit def implicitLexeme(s: String): Parsley[String] = lexeme(token(s))

    private val lineComment = "//" *> manyUntil(anyChar, endOfLine.label("end of comment"))
    private val multiComment = "/*" *> manyUntil(anyChar, "*/".label("end of comment"))
    private val comment = (lineComment <|> multiComment).label("comment")
    private val skipWhitespace = skipMany(whitespace <|> comment).hide

    private def lexeme[A](p: =>Parsley[A]): Parsley[A] = p <* skipWhitespace
    def topLevel[A](p: =>Parsley[A]): Parsley[A] = skipWhitespace *> p <* eof

    val number =
        lexeme(attempt(
            digit.label("end of number").foldLeft1[Int](0)((n, d) => n * 10 + d.asDigit)
        )).label("number")

    object implicits {
        implicit def implicitLexeme(s: String): Parsley[String] = lexeme(token(s))
    }
}

object expressions {
    import lexer.implicits.implicitLexeme
    import lexer.{number, topLevel}

    lazy val atom: Parsley[Int] = "(" *> expr <* ")" <|> number
    lazy val expr = precedence[Int](atom)(
        Ops(InfixL)("*".label("operator") #> (_ * _)),
        Ops(InfixL)("+".label("operator") #> (_ + _), "-".label("operator") #> (_ - _)))

    val p = topLevel(expr)
}
```

## Using `explain`
So far, we've seen how `label` can be used to clean up error messages and make them much more
presentable and informative. Another way of achieving this is by using the `explain` combinator.
Unlike `label` this is much more freeform and when used properly can be _incredibly_ effective.
Essentially, with `explain` you are leveraging your own knowledge about the context you are in
to provide a much more tailored and hand-crafted message to the user. It can be used to both provide
an additional hint in an otherwise poor message or to enrich the error with suggestions for how the
error might be fixed.

Using it is just as easy as using `label` and you can't really go wrong with it: other than being a
bit... too descriptive. Again, the `Lexer` class already makes use of this technique to improve its
own error messages, but let's suppose we wanted to write some of its functionality ourselves. Let's
cook up a string literal parser, supporting some (limited) escape sequences.

```scala
import parsley.Parsley, Parsley.LazyParsley
import parsley.implicits.character.charLift
import parsley.combinator.{many, between, choice}
import parsley.character._
import parsley.errors.combinator._

val escapeChar =
    choice('n' #> '\n', 't' #> '\t', '\"' #> '\"', '\\' #> '\\')
val stringLetter = noneOf('\"', '\\').label("string character") <|> ('\\' ~> escapeChar).label("escape character")

val stringLiteral =
    between('\"',
            '\"'.label("end of string"),
            many(stringLetter))
        .map(_.mkString)
        .label("string")
```

Let's start with something like this. If we run a couple of examples, we can see where it performs
well and where it performs less well:

```
stringLiteral.parse("")
(line 1, column 1):
  unexpected end of input
  expected string
  >
   ^

stringLiteral.parse("\"")
(line 1, column 2):
  unexpected end of input
  expected end of string, escape character, or string character
  >"
    ^

stringLiteral.parse("\"\\a")
(line 1, column 3):
  unexpected "a"
  expected """, "\", "n", or "t"
  >"\a
     ^
```

So, for the first two cases, the error message performs quite well. But the last message is a bit
noisy. One possible approach to improve this could be to label each alternative to give them a
slightly clearer name, which would result in something like:

```
(line 1, column 3):
  unexpected "a"
  expected \", \\, \n, or \t
  >"\a
     ^
```

This is _better_, but a bit misleading, we don't expect a `\`! Now, you could instead opt to remove
the backslashes, but then that doesn't give much information about why these things are expected.
Another option would be to label all alternatives with some common name:

```scala
val escapeChar =
    choice('n' #> '\n', 't' #> '\t', '\"' #> '\"', '\\' #> '\\')
        .label("end of escape sequence")
```

Which would yield

```
(line 1, column 3):
  unexpected "a"
  expected end of escape sequence
  >"\a
     ^
```

This is a bit more helpful, in that it does provide a good name to what we expected. But at the same
time it doesn't help the user to understand how to fix their problem: "what is an escape sequence".
This is similar to the "statement" problem I described above. In this case, (and indeed in the
"statement" case), we can add an `explain` to help the user understand what we mean:

```scala
val escapeChar =
    choice('n' #> '\n', 't' #> '\t', '\"' #> '\"', '\\' #> '\\')
        .label("end of escape sequence")
        .explain("valid escape sequences include \\n, \\t, \\\", or \\\\")
```

The `explain` combinator annotates failure messages with an additional reason. These can stack, and
are displayed each on their own line in the error message. With this in place, let's see what the
new error message is:

```
(line 1, column 3):
  unexpected "a"
  expected end of escape sequence
  valid escape sequences include \n, \t, \", or \\
  >"\a
     ^
```

This time, we keep the name of the expected token clear and concise, but we _also_ help the user to
understand what this actually means. The error isn't misleading in the sense that we aren't
suggesting that a `\n` would fix the parse error _after_ the `\` we already wrote, but have have
said that we expect the end of the escape as well as demonstrated what that would look like. This
is great!

There isn't much more to say about the `explain` combinator than that really. Hopefully this already
gives you a sense of how useful it can be. Like I mentioned before, the poor error problem that
compiler writers often suffer from can be nicely solved using `explain`. For instance, a message like
"... expected statement ... valid statements include 'if statements', 'loops', or 'assignments'" is
subjectively better than both of the alternatives (namely "expected statement" or the one that lists
out every single alternative). This has the benefits of both worlds: for an experienced user, the error
message gets straight to the point, and for the newcomer, the error message provides a bit more
information that can help them learn the terminology.

# Adjusting Error Formatting

As we've seen in this post, the error messages produced by parsley are fairly readable. They are
broken into two kinds: "vanilla" errors built up of "expected", "unexpected", and "reason" clauses;
and "specialised" errors built up solely of "message" clauses. So far, we have only seen examples of
the "vanilla" errors, and we will see the "specialised" errors in the next post. These have been
so far formatted using Parsley's default mechanism, which creates an error as a string. This is ok
for basic use, but in projects where there is some pre-existing error format, then maintaining consistency
across error messages is much harder without _parsing_ the resulting `String` errors to extract
their content: this is, frankly, ridiculous to expect! Moreover, suppose you wanted to unit test
your parser in both successful and failing cases, then performing raw string comparision is really
brittle, especially if Parsley adjusts the format slightly!

Luckily, Parsley 3.0.0 introduced an abstraction layer between the error messages that the parsers
work with and the final resulting error message. This means that actually, the error message format
is not only configurable, but doesn't _have_ to be a `String`! The final part of this post is dedicated
to understanding how to work with this mechanism, using Parsley's own unit test formatter as an example.

Firstly, I want to give examples of both types of format, and annotate the names given to each part
of them:

```
┌───────────────────────────────────────────────────────────────────────┐
│   Vanilla Error                                                       │
│                          ┌────────────────┐◄──────── position         │
│                  source  │                │                           │
│                     │    │   line      col│                           │
│                     ▼    │     │         ││                           │
│                  ┌─────┐ │     ▼         ▼│      end of input         │
│               In foo.txt (line 1, column 5):       │                  │
│                 ┌─────────────────────┐            │                  │
│unexpected ─────►│                     │            │  ┌───── expected │
│                 │          ┌──────────┐ ◄──────────┘  │               │
│                 unexpected end of input               ▼               │
│                 ┌──────────────────────────────────────┐              │
│                 expected "(", "negate", digit, or letter              │
│                          │    └──────┘            └────┘ ◄────── named│
│                          │       ▲                     │              │
│                          │       │                     │              │
│                          │       raw                   │              │
│                          └─────────────────┬───────────┘              │
│                 '-' is a binary operator   │                          │
│                 └──────────────────────┘   │                          │
│                                ▲           │                          │
│                ┌──────┐        │           expected items             │
│                │>3+4- │        │                                      │
│                │     ^│        │                                      │
│                └──────┘        │                                      │
│                   ▲            │                                      │
│                   │            │                                      │
│                   │            └───────────────── reason              │
│                   │                                                   │
│                   line info                                           │
└───────────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────────────┐
│   Specialised Error                                                   │
│                          ┌────────────────┐◄──────── position         │
│                  source  │                │                           │
│                     │    │   line       col                           │
│                     ▼    │     │         │                            │
│                  ─────── │     ▼         ▼                            │
│               In foo.txt (line 1, column 5):                          │
│                                                                       │
│           ┌───► something went wrong                                  │
│           │                                                           │
│ message ──┼───► it looks like a binary operator has no argument       │
│           │                                                           │
│           └───► '-' is a binary operator                              │
│                                                                       │
│                ┌──────┐                                               │
│                │>3+4- │                                               │
│                │     ^│                                               │
│                └──────┘                                               │
│                   ▲                                                   │
│                   │                                                   │
│                   │                                                   │
│                   │                                                   │
│                   line info                                           │
└───────────────────────────────────────────────────────────────────────┘
```

