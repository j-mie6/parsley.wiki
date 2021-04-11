Previously, we saw the most basic approach to improving error messages: `.label` and `.explain`. However, the other tools I listed in the post are valuable in their own right, but can be slightly less common. I would like to demonstrate their use here, as well as some more advanced patterns. Let's recap who the remaining players are:

* `fail` is useful, but a bit of a sledgehammer. When `fail` (or any of its derivative combinators
  like `guardAgainst`) is used, it removes the unexpected and expected information and just replaces it
  with a given message. If there are multiple `fail`s that appear in the same message, they are
  each written on a newline.
* `unexpected` is the least commonly used combinator in practice. When it is used, it will,
  like `fail`, immediately fails except it reports a custom unexpected message.
* `amend` and `entrench` are a pair of combinators that work together to correct the position of
  some error messages. These are quite rare in practice.

This post will cover the use of these combinators and a couple of useful patterns to provide very fine grained error messages. Additionally, I want to introduce the `ErrorBuilder` and `DefaultErrorBuilder` classes that can be used to customise the format of an error message. They can be, at first look, a little intimidating, so I'll illustrate how they work here.

## Using `amend` and `entrench`
I'm going to start by introducing this dynamic duo, as they can be very useful in the right
circumstances. In fact, let's revisit the `identifier` parser we made when we did _Effective Lexing_:

```scala
object lexer {
    private val keywords = Set("while", "then", "else")

    private def lexeme[A](p: =>Parsley[A]): Parsley[A] = p <* skipWhitespace

    val identifier =
        lexeme {
            attempt {
                some(alphaNum).map(_.mkString).filterOut {
                    case v if keywords(v) =>
                        s"keyword $v may not be used as an identifier"
                }
            }
        }.label("identifier")
}
```

To recap, the idea behind this parser is that it first reads some alpha-numeric characters, then
converts them to a string. After this it ensures that the parsed identifier is not in `keywords`.
The `attempt` is wrapped round that entire block so that, if we did read a keyword, we are able to
backtrack out in case the keyword was indeed valid (for another branch). After we are done we can
read whitespace. This time, let's take a look at the error messages when it goes wrong:

```
lexer.identifier.parse("then")
(line 1, column 5):
  unexpected end of input
  expected identifier
  keyword then may not be used as an identifier
  >then
       ^
```

Cool! But there is something bugging me about this message. It's pointing at column 5, but since we
used `attempt`, surely no input was consumed? Let's verify:

```
(lexer.identifier <|> "then").parse("then")
Success("then")
```

Yup, it can backtrack out, so this is perhaps a little misleading. But you can argue that, since it
doesn't affect the working of the parser surely it's fine? Well, let's take a look at another error
message:

```
(lexer.identifier <|> "then").parse("while")
(line 1, column 6):
  unexpected end of input
  expected identifier
  keyword while may not be used as an identifier
  >while
        ^
```

Now, this might seem fine at first look, but the expected clause is _wrong_. We expect either an
identifier _or_ `then`, but the message doesn't reflect this. The problem is that when Parsley looks
to unify error messages, it will always favour error messages that happened later in the input.
identifier fails at column 6, but `then` fails at column 1. So, how to proceed? Well, we need a way
of either having consumed no input before we perform the filter, or we need to adjust the position
of the error message. I'm actually going to show both approaches, even though one is clearly better
than the other, purely so you can see the technique: it might come in handy for all I know.

Let's start by fixing the error message as opposed to fiddling with the way the parser works. Here
is where our new friend `amend` comes in. What `amend` does is, simply put, change the positions of
error messages that occur inside it so that they happen at the same position that the combinator
started to be executed at. Let's see the effect in action:

```scala
val identifier =
    lexeme {
        attempt {
            amend {
                some(alphaNum).map(_.mkString).filterOut {
                    case v if keywords(v) =>
                        s"keyword $v may not be used as an identifier"
                }
            }
        }
    }.label("identifier")
```

Easy! Now, what happens to the error?

```
(lexer.identifier <|> "then").parse("while")
(line 1, column 1):
  unexpected "whil"
  expected "then" or identifier
  keyword while may not be used as an identifier
  >while
   ^
```

Great! So, what happens is the following: first we enter the `attempt`, and then the `amend`. At
this point, no input has been consumed, so `amend` will make any messages start at column 1. Then
the identifier is read and filter excludes it at column 6. Then `amend` fixes the error message.
Simple technique, but what if there are errors inside the combinator we _don't_ want to change? Let's artificially make identifiers more complex, and say that the second letter must be a digit:

```scala
val identifier =
    lexeme {
        attempt {
            //amend {
                (alphaNum <::> (digit <::> many(alphaNum))).map(_.mkString).filterOut {
                    case v if keywords(v) =>
                        s"keyword $v may not be used as an identifier"
                }
            //}
        }
    }//.label("identifier")
```

I've removed the `amend`, so we can see what happens:

```
(lexer.identifier <|> "then").parse("abc")
(line 1, column 2):
  unexpected "b"
  expected digit
  >abc
    ^
```

Right, this is good, the second letter isn't a digit, so the parser failed, and that's
the reason. But what about when the `amend` is there:

```
(lexer.identifier <|> "then").parse("abc")
(line 1, column 1):
  unexpected "abc"
  expected "then" or digit
  >abc
   ^
```

This is right at all! If the label wasn't commented out then this would be ok (in practice it
wouldn't be), but even if we overlook the expected digit in column 1, the error has backed out with
no indication of what happened. This is where `entrench` comes in. This combinator is found inside
an `amend` and blocks its effect. In our case, we want to protect the errors from within the first
part of the parser, and amend those from the `filterOut` only:

```scala
val identifier =
    lexeme {
        attempt {
            amend {
                entrench(alphaNum <::> (digit <::> many(alphaNum))).map(_.mkString).filterOut {
                    case v if keywords(v) =>
                        s"keyword $v may not be used as an identifier"
                }
            }
        }
    }//.label("identifier")
```

Now that the first part has been entrenched, the amendment to the message will be prevented:

```
(lexer.identifier <|> "then").parse("abc")
(line 1, column 2):
  unexpected "b"
  expected digit
  >abc
    ^
```

Now, obviously, we don't have any keywords with the second character a digit, so this is a little esoteric, but there are much larger examples of the `filterOut` (or indeed `guardAgainst`) technique
where this might come in handy. For our case, however, we can make do with just `amend`.

### Using `lookAhead` instead
As promised, here is another way we could fix our problem (and it's less efficient!). Like I said
earlier, the crux of the issue is that we consumed input on the successful parse _before_ we perform
the filter, which means the error message is pointing after that input. The `lookAhead` combinator,
however, doesn't consume input on success (but it might on fail!). So we can split the work into
two parts: first is validation and then the second commital:

```scala
val identifier =
    lexeme {
        lookAhead(some(alphaNum).map(_.mkString)).filterOut {
            case v if keywords(v) =>
                s"keyword $v may not be used as an identifier"
        } <* some(alphaNum)
    }.label("identifier")
```

Now, I've missed out an `attempt` here because I know that if an identifier fails to read anything
(barring keywords), it won't consume input in the process. In this parser, we first look ahead at
the next piece of input and try and read an identifier, if we are successful, we filter it to check
for keywords (but have consumed no input). If that fails then we have already backed out of the
input reading. If the identifier is not a keyword then, unfortunately, we have to read the whole
thing again to actually get the input consumed. The silver lining is that we at least get to make
use of the work we already did to turn it into a string by using `<*`. This will have the same
effect as using `amend` on the errors but it is a bit more expensive and duplicates code. That being
said, in this form we can get a finer control over how the labelling might work, since we don't have
a label outside an attempt, we can label inside the parser as well. In fact, our esoteric example
behaves itself a little better in this form:

```scala
val identifier =
    lexeme {
        lookAhead((alphaNum <::> (digit <::> many(alphaNum))).map(_.mkString)).filterOut {
            case v if keywords(v) =>
                s"keyword $v may not be used as an identifier"
        } <* some(alphaNum)
    }.label("identifier")
```

This time, even with the `.label("identifier")`, we still get information about our digit in errors.
We also don't need to change the commital parser, since it knows there must have been a digit to
get to that point anyway. Again though, this is not the best practice to do: if `amend` and
`entrench` get the job done, I would advise using them!

## Using `unexpected` to refine messages

## Using `fail` and `guardAgainst`