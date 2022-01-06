This page is designed to give a quick reference for some of the most common combinators, their types
as well as their use.

## Basic Combinators
These are the basic combinators for combining smaller parsers into bigger parsers, or adjusting their
results.

| Combinator          | Type                                                             | Use                                                                                             | Pronounciation    |
|---------------------|------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-------------------|
| `pure(_)`           | `A => Parsley[A]`                                                | return a value of type `A` without parsing anything.                                            | "pure"            |
| `_ *> _` / `_ ~> _` | `(Parsley[A], Parsley[B]) => Parsley[B]`                         | sequence two parsers, returning the result of the **second**.                                   | "then"            |
| `_ <* _` / `_ <~ _` | `(Parsley[A], Parsley[B]) => Parsley[A]`                         | sequence two parsers, returning the result of the **first**.                                    | "then discard"    |
| `_.map(_)`          | `(Parsley[A], A => B) => Parsley[B]`                             | use a function to change the result of a parser.                                                | "map"             |
| `_ <#> _`           | `(A => B, Parsley[A]) => Parsley[B]`                             | use a function to change the result of a parser.                                                | "map"             |
| `_ #> _`            | `(Parsley[A], B) => Parsley[B]`                                  | replace the result of a parser with a fixed value.                                              | "as"              |
| `liftN(_, .., _)`   | `((A1, .., An) => B, Parsley[A1], .., Parsley[An]) => Parsley[B]`| use a function to combine the results of *n* parsers, sequencing them all together.             | "lift n" |
| `_ <\|> _`          | `(Parsley[A], Parsley[A]) => Parsley[A]`                         | try one parser, and if it fails *without consuming input* try the second                        | "or"              |
| `attempt(_)`        | `Parsley[A] => Parsley[A]`                                       | perform a parser, but roll-back any consumed input if it fails, use in conjunction with `<\|>`. | "attempt"         |
| `lookAhead(_)`      | `Parsley[A] => Parsley[A]`                                       | execute a parser, and roll-back any consumed input if it *succeeded*.                           | "look-ahead"      |
| `notFollowedBy(_)`  | `Parsley[A] => Parsley[Unit]`                                    | execute a parser, never consuming input: succeed only if the parser fails.                      | "not followed by" |
| `empty`             | `Parsley[Nothing]`                                               | fails when executed.                                                                            | "empty"           |

## Character Combinators

These combinators, found in `parsley.character` are useful for dealing with *actually* consuming input.

| Combinator   | Type                                 | Use                                                                                                               |
|--------------|--------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| `char(_)`    | `Char => Parsley[Char]`              | Reading a single specific character. That character is returned.                                                  |
| `string(_)`  | `String => Parsley[String]`          | Reading a single specific string. That string is returned.                                                        |
| `satisfy(_)` | `(Char => Boolean) => Parsley[Char]` | Read any single character for which the provided function returns `true`. The character returned is the one read. |
| `oneOf(_*)`  | `Char* => Parsley[Char]`             | Read any *one* of the provided characters (which are varargs). The character returned is the one read.            |
| `noneOf(_*)` | `Char* => Parsley[Char]`             | Read any single character that is *not* one of the provided characters. The character returned is the one read.   |

## Lifty Combinators
These combinators can all be implemented in terms of `lift2` (see `liftN` above), but are considered useful enough to have
their own syntax and name.

| Combinator          | Type                                                 | Use                                         | Pronounciation    |
|---------------------|------------------------------------------------------|---------------------------------------------|-------------------|
| `_ <~> _`           | `(Parsley[A], Parsley[B]) => Parsley[(A, B)]`        | combine the results using `(_, _)`          | "zip"             |
| `_ <*> _`           | `(Parsley[A => B], Parsley[A]) => Parsley[B]`        | combine the results using `(f, x) => f(x)`. | "ap"              |
| `_ <**> _`          | `(Parsley[A], Parsley[A => B]) => Parsley[B]`        | combine the results using `(x, f) => f(x)`. | "reverse ap"      |
| `_ <::> _`          | `(Parsley[A], Parsley[List[A]]) => Parsley[List[A]]` | combine the results using `_ :: _`.         | "cons"            |

## Composite Combinators

These combinators tackle more common complex tasks. In particular `many` and `some` are **very** important.
They are all found in `parsley.combinator`.

| Combinator        | Type                                           | Use                                                                                                                                       |
|-------------------|------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| `many(_)`         | `Parsley[A] => Parsley[List[A]]`               | run one parser many times until it fails, collecting all the results in a list.                                                           |
| `some(_)`         | `Parsley[A] => Parsley[List[A]]`               | as above, but the parser must succeed at least once.                                                                                      |
| `eof`             | `Parsley[Unit]`                                | check if there is any remaining input: it will succeed if there is none.                                                                  |
| `choice(_*)`      | `Parsley[A]* => Parsley[A]`                    | try each of the given parsers in turn until one succeeds: uses `<\|>`.                                                                    |
| `option(_)`       | `Parsley[A] => Parsley[Option[A]]`             | try a parser, if it succeeds wrap the result in `Some`, and if it fails *without consuming input* return `None`.                          |
| `optional(_)`     | `Parsley[A] => Parsley[Unit]`                  | optionally parse something (but if it fails, it must not consume input).                                                                  |
| `sepBy1(_, _)`    | `(Parsley[A], Parsley[_]) => Parsley[List[A]]` | parse one thing separated by another, collecting all the results. Something like comma-separated arguments in a function call.            |
| `endBy1(_, _)`    | `(Parsley[A], Parsley[_]) => Parsley[List[A]]` | same as above, but the sequence must be ended by the separator again. Something like semi-colon separated statements in C-like languages. |
| `sepEndBy1(_, _)` | `(Parsley[A], Parsley[_]) => Parsley[List[A]]` | same as above, but the terminal separator is optional. Something like semi-colon separated statements in Scala.                           |
