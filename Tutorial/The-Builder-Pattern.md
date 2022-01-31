By this point, we've seen how to effectively build expression parsers, lexers, and how to handle
whitespace in a clean way. However, something we've not touched on yet is how to encode the position
information into any data-types produced by our parsers. In fact, the way we can build our results
from our parsers can be greatly improved. We'll focus on expanding the same parser from the previous
 pages, since in its current form it has a variety of different types of constructors. What I will
 do, however it expand it with some basic `let`-binding expressions. We'll use the same `lexer`
 object as before, but I will add the keywords `let` and `in` to the keyword set. Previously, the
 grammar we were working with would have been:

```ebnf
<number>     ::= ...
<identifier> ::= ...
<atom>       ::= '(' <expr> ')' | <number> | <identifier>
<negated>    ::= 'negate' <negated> | <atom>
<term>       ::= <term> '*' <atom> | <atom>
<expr>       ::= <expr> ('+' | '-') <term> | <term>
```

We'll extend this to include a let syntax as follows:

```ebnf
<let-binding> ::= 'let' <bindings> 'in' <expr> | <expr>
<bindings>    ::= <binding> [';' [<bindings>]]
<binding>     ::= <identifier> '=' <let-binding>
```

This will allow us to write programs like:

```
let x = 10;
    y = let z = x + 4 in z * z;
in x * y
```

Now let's see how this changes the parser:

```scala
import parsley.Parsley, Parsley._

object ast {
    sealed trait LetExpr
    case class Let(bindings: List[Binding], x: Expr) extends LetExpr
    case class Binding(v: String, x: LetExpr)

    sealed trait Expr extends LetExpr
    case class Add(x: Expr, y: Expr) extends Expr
    case class Mul(x: Expr, y: Expr) extends Expr
    case class Sub(x: Expr, y: Expr) extends Expr
    case class Neg(x: Expr) extends Expr
    case class Num(x: Int) extends Expr
    case class Var(x: String) extends Expr
}

object expressions {
    import parsley.expr.{precedence, Ops, InfixL, Prefix}
    import parsley.combinator.sepEndBy1
    import parsley.implicits.lift.Lift2

    import lexer.implicits.implicitToken
    import lexer.{number, fully, identifier}
    import ast._

    private lazy val atom: Parsley[Expr] =
        "(" *> expr <* ")" <|> number.map(Num) <|> identifier.map(Var)
    private lazy val expr = precedence[Expr](atom)(
        Ops(Prefix)("negate" #> Neg),
        Ops(InfixL)("*" #> Mul),
        Ops(InfixL)("+" #> Add, "-" #> Sub))

    private lazy val binding = Binding.lift(identifier, "=" *> letExpr)
    private lazy val bindings = sepEndBy1(binding, ";")
    private lazy val letExpr: Parsley[LetExpr] =
      Let.lift("let" *> bindings, "in" *> expr) <|> expr

    val parser = fully(letExpr)
}
```

So far, so good. I've added a couple of now nodes to the ast, and three extra parser
definitions. The only new thing here is the helpful `sepEndBy1` combinator, which is
particularly good (along with its cousins, `sepBy1` and `endBy1`) at dealing with things like
commas and semi-colons. However, if I now said that we need to encode position information into
our language's AST then things are going to need to change.

Let's start by adding the information into the AST. There is a trick to this depending on
whether or not we want the information to be visible during pattern matches or not. Essentially,
in Scala, if a second (or third etc) set of arguments is added to a `case class`, these
arguments will not appear in the pattern match, but _are_ required to build an instance. So
we're going to add an extra argument to each constructor containing the position information
like so:

```scala
object ast {
    trait NodeWithPosition {
        val pos: (Int, Int)
    }

    sealed trait LetExpr extends NodeWithPosition
    case class Let(bindings: List[Binding], x: Expr)(val pos: (Int, Int)) extends LetExpr
    case class Binding(v: String, x: LetExpr)(val pos: (Int, Int)) extends NodeWithPosition

    sealed trait Expr extends LetExpr
    case class Add(x: Expr, y: Expr)(val pos: (Int, Int)) extends Expr
    case class Mul(x: Expr, y: Expr)(val pos: (Int, Int)) extends Expr
    case class Sub(x: Expr, y: Expr)(val pos: (Int, Int)) extends Expr
    case class Neg(x: Expr)(val pos: (Int, Int)) extends Expr
    case class Num(x: Int)(val pos: (Int, Int)) extends Expr
    case class Var(x: String)(val pos: (Int, Int)) extends Expr
}
```

Urgh. This isn't ideal, but realistically it's the best Scala has got. The real wart here is how
this affects our parsers. Let's just take a look at a single parser and see what damage this
will do:

```scala
val binding: Parsley[Binding] = Binding.lift(identifier, "=" *> letExpr)
```

This no longer compiles for _several_ reasons. The first is that `Binding.lift` doesn't work
anymore, because `Binding` does not have the shape `(A, B) => C`. Instead it has the shape
`(A, B) => C => D`, and Scala will be reluctant to make the translation. The second is that,
even if we suppose that wasn't a problem, the type is going to be
`Parsley[(Int, Int) => Binding]` instead of the desired `Parsley[Binding]`. And there is the
issue of having not dealt with the position anywhere: what a mess!

We'll keep pretending that the `Binding.lift` notation works for a second, and consider how to
get that position information in and get it "working" again. The combinators for extracting
position information are:

```scala
val line: Parsley[Int]
val col: Parsley[Int]
val pos: Parsley[(Int, Int)] = line <~> col
```

So in this case, `pos` is what we are after, our first instinct might be to just add it as an
extra parameter to the lift: `Binding.lift(identifier, "=" *> letExpr, pos)`, but `Binding` is
curried, and lift takes an uncurried function. Instead, we can use `<*>` to apply a parser
returning a function to its next argument:

```scala
val binding: Parsley[Binding] = Binding.lift(identifier, "=" *> letExpr) <*> pos
```

Again, assuming that `Binding.lift` compiles with this snippet, this would compile fine.
However, it's faulty, because the position of the binding will point _after_ the binding itself
is finished! Instead we need to swap it round so that the position is read _before_ we start
reading anything to do with the binding. This is a great reason why we always read trailing
whitespace and not leading whitespace, as it keeps the position as close to the token as
possible. To do the position first and binding second, we can use `<**>`:

```scala
val binding: Parsley[Binding] = pos <**> Binding.lift(identifier, "=" *> letExpr)
```

Now, to get it properly compiling again, we'll need to lean on the `zipped` notation instead, to
help Scala's type inference figure out what we want.

```scala
import parsley.implicits.zipped.Zipped2
val binding: Parsley[Binding] = pos <**> (identifier, "=" *> letExpr).zipped(Binding(_, _) _)
```

This _finally_ compiles and works as intended. The `Binding(_, _) _` is desugared as follows:
`Binding(_, _) _ -> ((x, y) => Binding(x, y)(_))) -> ((x, y) => z => Binding(x, y)(z))`. This
isn't particularly intuitive, but it might help to recognise that the similar `Binding(_, _)(_)`
is actually equivalent to `(x, y, z) => Binding(x, y)(z)`, which is not what we want. At this
point though, we can see what a pain this would be if we put this into the parser in all the
places, especially in a bigger parser, it's very noisy and the `.zipped` notation is (in my
opinion) slightly harder to read than the `.lift` notation: it is, however, required to get Scala
to correctly annotate the types of our anonymous function for us, which would otherwise make the
size of the code even _worse_.

## The Builder Pattern to the Rescue!
The work we've done is unavoidable, but that doesn't mean we can't move it somewhere more
sensible and, at the same time, get a nice new syntax to abstract the way that AST nodes are
constructed. I call it the parser Builder pattern, and it takes many shapes depending on how the
AST nodes are made. We'll start exploring it with the let binding, `Num` and `Var` cases to get
a feel for it, before figuring out how to adapt it for the operators.

The general idea behind the pattern is to leverage Scala's syntactic sugar for `apply` methods.
If you're unaware, `apply` methods get sugared into "function call" syntax. It is, in fact, how
`case class`es don't require you to write a `new` keyword to build them: instead, the compiler
has generated an `apply` method on each class' _companion object_. Basically, we are going to
follow suit, but tailor our `apply` method to work on parsers instead of values! Let's get
working within the `ast` object:

```scala
object ast {
    import parsley.Parsley.pos
    import parsley.implicits.zipped.LazyZipped2

    trait NodeWithPosition {
        val pos: (Int, Int)
    }

    sealed trait LetExpr extends NodeWithPosition
    case class Let(bindings: List[Binding], x: Expr)(val pos: (Int, Int)) extends LetExpr
    case class Binding(v: String, x: LetExpr)(val pos: (Int, Int)) extends NodeWithPosition

    // New code here!
    object Let {
        def apply(bindings: =>Parsley[List[Binding]], x: =>Parsley[Expr]): Parsley[Let] =
            pos <**> (bindings, x).lazyZipped(Let(_, _) _)
    }
    object Binding {
        def apply(v: =>Parsley[String], x: =>Parsley[LetExpr]): Parsley[Binding] =
            pos <**> (v, x).lazyZipped(Binding(_, _) _)
    }

    sealed trait Expr extends LetExpr
    case class Add(x: Expr, y: Expr)(val pos: (Int, Int)) extends Expr
    case class Mul(x: Expr, y: Expr)(val pos: (Int, Int)) extends Expr
    case class Sub(x: Expr, y: Expr)(val pos: (Int, Int)) extends Expr
    case class Neg(x: Expr)(val pos: (Int, Int)) extends Expr
    case class Num(x: Int)(val pos: (Int, Int)) extends Expr
    case class Var(x: String)(val pos: (Int, Int)) extends Expr

    // New code here!
    object Num {
        def apply(x: =>Parsley[Int]): Parsley[Num] = pos <**> x.map(Num(_) _)
    }
    object Var {
        def apply(x: =>Parsley[String]): Parsley[Var] = pos <**> x.map(Var(_) _)
    }
}
```

Notice how the structure of the new `apply` methods mirror the shape and type of the companion
class' constructor: where `Binding` requires a `String`, a `LetExpr` and a position, `Binding.apply`
requires a `Parsley[String]` and a `Parsley[LetExpr]`. Notice that the position is absent from the
builder: this is the entire point! If we need to remove the position (or add a position to an
existing node), we only need to make the change in the `apply` method:

```scala
pos <**> (v, x).lazyZipped(Binding(_, _) _) ===> (v, x).lazyZipped(Binding(_, _))
```

This makes it really easy to change!

Now we can just use the `apply` methods in the main parser, and leave the
work of building the data to the `apply` itself. The advantage, as I alluded to above, is that
whether or not a position is required for a given node is not _at all_ visible to the parser that
uses its builder: the builder is the only place where this needs to be handled. The main parser
itself now looks like this:

```scala
object expressions {
    import parsley.expr.{precedence, Ops, InfixL, Prefix}
    import parsley.combinator.sepEndBy1

    import lexer.implicits.implicitToken
    import lexer.{number, fully, identifier}
    import ast._

    private lazy val atom: Parsley[Expr] =
        "(" *> expr <* ")" <|> Num(number) <|> Var(identifier)
    private lazy val expr = precedence[Expr](atom)(
        Ops(Prefix)("negate" #> Neg),
        Ops(InfixL)("*" #> Mul),
        Ops(InfixL)("+" #> Add, "-" #> Sub))

    private lazy val binding = Binding(identifier, "=" *> letExpr)
    private lazy val bindings = sepEndBy1(binding, ";")
    private lazy val letExpr: Parsley[LetExpr] =
      Let("let" *> bindings, "in" *> expr) <|> expr

    val parser = fully(letExpr)
}
```

As you can see, _very_ little has changed. In fact, it's actually gotten slightly _nicer_. We no
longer need to worry about `map` or `lift` inside this parser, and can focus more on the
structure itself. Just to make it **very** clear: if we change our requirements for which nodes do
and do not require positions, this parser will **not change** in the slightest. The parser doesn't
quite yet compile though, because we still haven't tackled the operators in `precedence`.

### Builders for Precedence Ops
There are a couple of different ways we can implement a builder pattern for the operators:

1) Treat them just the same as `Num`, `Var`, `Let`, and `Binding` and create a builder that
   looks like `Neg("negate")`, `Mul("*")`, etc. This is the easiest, and they'll differ because
   of the type they return (they need to be parsers that return functions).
2) Build a special operator `<#` that can transform the builders for these operators into just
   looking like they do now. It would look like: `Neg <# "negate"`, `Mul <# "*"`, etc. This is
   slightly more effort to do, however I think it is more faithful to how these operators
   usually behave. The builder pattern treats arguments to the builder as arguments to the
   data-type, but the argument to `Neg` isn't the `()` returned by `"negate": Parsley[Unit]`, so
   _personally_ I think it's a bit jarring to use (1).

So that you can make the choice about which style you prefer, we'll go ahead and implement both,
with `Mul` using style (1) and the rest using style (2).

```scala
object Mul {
    def apply(op: =>Parsley[Unit]): Parsley[(Expr, Expr) => Mul] =
        pos.map[(Expr, Expr) => Mul](p => Mul(_, _)(p)) <* op
}
```

Firstly, we can see this is a bit more effort than the previous builders. This is because there is
nothing for scala's inference to "latch" onto, since we are returning a function and not providing
the arguments here. While this is annoying, there isn't much we can do about it for this style.
Let's see how style two compares. First I'm going to build some infrastructure for it:

```scala
trait ParserBuilder[T] {
    val parser: Parsley[T]
    final def <#(p: Parsley[_]): Parsley[T] = parser <* p
}
```

What you call these is up to you, as is the operator itself: I've gone for something at mirrors
the `#>` operator. I'll note that this functionality is not included in Parsley itself, because
I want to give you the opportunity to define this to fit your own style. Essentially, the
`ParserBuilder` trait says that whoever implements it can serve as a builder of parsers of a
type `T`. It basically enables the `<#` operator, which takes the defined `parser` for the class
and sequences it with a given parser `p`. Let's see some examples of how to define these
instances.

```scala
object Neg extends ParserBuilder[Expr => Neg] {
    val parser = pos.map(p => Neg(_)(p))
}

object Add extends ParserBuilder[(Expr, Expr) => Add] {
    val parser = pos.map(p => Add(_, _)(p))
}

object Sub extends ParserBuilder[(Expr, Expr) => Sub] {
    val parser = pos.map(p => Sub(_, _)(p))
}
```

Now, each of the companion objects for the AST nodes extend the `ParserBuilder` trait for the
specific parser "interface" they were trying to match. They then provide the appropriate parser
implementation. Notice how, this time, the explicit type annotation isn't needed (or rather, it's
seen in one place rather than two places for `Mul`). Now, using the `<#` operator, we can make use
of these object _themselves_ in the parser:

```scala
object expressions {
    import parsley.expr.{precedence, Ops, InfixL, Prefix}
    import parsley.combinator.sepEndBy1

    import lexer.implicits.implicitToken
    import lexer.{number, fully, identifier}
    import ast._

    private lazy val atom: Parsley[Expr] =
        "(" *> expr <* ")" <|> Num(number) <|> Var(identifier)
    private lazy val expr = precedence[Expr](atom)(
        Ops(Prefix)(Neg <# "negate"),
        Ops(InfixL)(Mul("*")),
        Ops(InfixL)(Add <# "+", Sub <# "-"))

    private lazy val binding = Binding(identifier, "=" *> letExpr)
    private lazy val bindings = sepEndBy1(binding, ";")
    private lazy val letExpr: Parsley[LetExpr] =
      Let("let" *> bindings, "in" *> expr) <|> expr

    val parser = fully(letExpr)
}
```

#### A Quick Shortcut
In the above definitions of the builders for `Add`, `Sub`, and `Neg` there is some redundant code
at play. This is a little annoying, so is there a way to improve it slightly? Yes! Essentially,
the `parser` for each of these objects is relying on the `apply` method of the object to map over
the position. If we rewrite them to use `apply` directly we'll see a common pattern:

```scala
object Neg extends ParserBuilder[Expr => Neg] {
    val parser = pos.map(p => apply(_)(p))
}

object Add extends ParserBuilder[(Expr, Expr) => Add] {
    val parser = pos.map(p => apply(_, _)(p))
}

object Sub extends ParserBuilder[(Expr, Expr) => Sub] {
    val parser = pos.map(p => apply(_, _)(p))
}
```

It should be clear that these common patterns could be abstracted:

```scala
trait ParserBuilderPos1[T1, R] extends ParserBuilder[T1 => R] {
    def apply(x: T1)(pos: (Int, Int)): R
    val parser = pos.map(p => apply(_)(p))
}
trait ParserBuilderPos2[T1, T2, R] extends ParserBuilder[(T1, T2) => R] {
    def apply(x: T1, y: T2)(pos: (Int, Int)): R
    val parser = pos.map(p => apply(_, _)(p))
}
```

Now, since we know that each of these companion object is guaranteed to have an `apply` generated
of the right type (because their companion classes are case classes), we can just extend these new
traits and not have any implemention work to do:

```scala
object Add extends ParserBuilderPos2[Expr, Expr, Add]
object Sub extends ParserBuilderPos2[Expr, Expr, Sub]
object Neg extends ParserBuilderPos1[Expr, Neg]
```

Neat! In the cases where we don't have position requirements, we can also write shortcuts that
don't involve `pos`, here is an example:

```scala
trait ParserBuilder2[T1, T2, R] extends ParserBuilder[(T1, T2) => R] {
    def apply(x: T1, y: T2): R
    val parser = pure(apply(_, _))
}
```

### The Final Parser

This is our final parser which compiles fine, and tracks positions correctly. As we can see, all of
the work we needed to handle the position tracking, AST node building, whitespace handling and
lexing has all been abstracted elsewhere, leaving a clean core. For completeness, here's the entire
file:

<details>
<summary>The full completed parser</summary>
<p>

```scala
import parsley.Parsley, Parsley._

object lexer {
    import parsley.token.{LanguageDef, Lexer, Predicate, Parser}
    import parsley.character.isWhitespace
    import parsley.combinator.eof
    val lang = LanguageDef.plain.copy(
        commentLine = "//",
        commentStart = "/*",
        commentEnd = "*/",
        keywords = Set("negate", "let", "in"),
        operators = Set("*", "+", "-"),
        identStart = Predicate(_.isLetterOrDigit),
        identLetter = Predicate(_.isLetterOrDigit),
        space = Predicate(isWhitespace)
    )
    val lexer = new Lexer(lang)

    def fully[A](p: =>Parsley[A]): Parsley[A] = lexer.whiteSpace *> p <* eof

    val number = lexer.decimal
    val identifier = lexer.identifier

    object implicits {
        implicit def implicitToken(s: String): Parsley[Unit] = {
            if (lang.keywords(s))       lexer.keyword(s)
            else if (lang.operators(s)) lexer.maxOp(s)
            else                        void(lexer.symbol_(s))
        }
    }
}

object ast {
    import parsley.implicits.zipped.Zipped2
    trait NodeWithPosition {
        val pos: (Int, Int)
    }

    sealed trait LetExpr extends NodeWithPosition
    case class Let(bindings: List[Binding], x: Expr)(val pos: (Int, Int)) extends LetExpr
    case class Binding(v: String, x: LetExpr)(val pos: (Int, Int)) extends NodeWithPosition

    sealed trait Expr extends LetExpr
    case class Add(x: Expr, y: Expr)(val pos: (Int, Int)) extends Expr
    case class Mul(x: Expr, y: Expr)(val pos: (Int, Int)) extends Expr
    case class Sub(x: Expr, y: Expr)(val pos: (Int, Int)) extends Expr
    case class Neg(x: Expr)(val pos: (Int, Int)) extends Expr
    case class Num(x: Int)(val pos: (Int, Int)) extends Expr
    case class Var(x: String)(val pos: (Int, Int)) extends Expr

    // Builders
    trait ParserBuilder[T] {
        val parser: Parsley[T]
        final def <#(p: Parsley[_]): Parsley[T] = parser <* p
    }
    trait ParserBuilderPos1[T1, R] extends ParserBuilder[T1 => R] {
        def apply(x: T1)(pos: (Int, Int)): R
        val parser = pos.map(p => apply(_)(p))
    }
    trait ParserBuilderPos2[T1, T2, R] extends ParserBuilder[(T1, T2) => R] {
        def apply(x: T1, y: T2)(pos: (Int, Int)): R
        val parser = pos.map(p => apply(_, _)(p))
    }

    object Let {
        def apply(bindings: =>Parsley[List[Binding]], x: =>Parsley[Expr]): Parsley[Let] =
            pos <**> (bindings, x).zipped(Let(_, _) _)
    }
    object Binding {
        def apply(v: =>Parsley[String], x: =>Parsley[LetExpr]): Parsley[Binding] =
            pos <**> (v, x).zipped(Binding(_, _) _)
    }

    object Add extends ParserBuilderPos2[Expr, Expr, Add]
    object Mul {
        def apply(op: =>Parsley[Unit]): Parsley[(Expr, Expr) => Mul] =
            pos.map[(Expr, Expr) => Mul](p => Mul(_, _)(p)) <* op
    }
    object Sub extends ParserBuilderPos2[Expr, Expr, Sub]
    object Neg extends ParserBuilderPos1[Expr, Neg]
    object Num {
        def apply(x: =>Parsley[Int]): Parsley[Num] = pos <**> x.map(Num(_) _)
    }
    object Var {
        def apply(x: =>Parsley[String]): Parsley[Var] = pos <**> x.map(Var(_) _)
    }
}

object expressions {
    import parsley.expr.{precedence, Ops, InfixL, Prefix}
    import parsley.combinator.sepEndBy1

    import lexer.implicits.implicitToken
    import lexer.{number, fully, identifier}
    import ast._

    private lazy val atom: Parsley[Expr] =
        "(" *> expr <* ")" <|> Num(number) <|> Var(identifier)
    private lazy val expr = precedence[Expr](atom)(
        Ops(Prefix)(Neg <# "negate"),
        Ops(InfixL)(Mul("*")),
        Ops(InfixL)(Add <# "+", Sub <# "-"))

    private lazy val binding = Binding(identifier, "=" *> letExpr)
    private lazy val bindings = sepEndBy1(binding, ";")
    private lazy val letExpr: Parsley[LetExpr] =
      Let("let" *> bindings, "in" *> expr) <|> expr

    val parser = fully(letExpr)
}
```
</p>
</details>

As a last thought, it's worth noting that the builder pattern is just a guideline: it's free to
take any shape you need it to, so experiment with what works well for your own structures. The
value in it really in how easy you can separate the concerns of building a structure from the
parser for the grammar. Of course, there is nothing to say you _have_ to use it either. If you
are fine with writing the builders inline in the parser, then do it! It might be that you find
the extra lines of code in the file that defines your AST to be too grating. Really this is just
another exercise in how leveraging Scala's functionality when we make our parsers can help us
abstract and manage our code, once again showcasing the limitless flexibility combinators
provide.