Expression parsing is a ubiquitous problem in parsing. It concerns the correct reading of
operators and values, which are usually organised into precedence and fixities. For the
purposes of this page a fixity will represent both the fixity _and_ the associativity: infix-left,
infix-right, prefix, and postfix. For example, this is a grammar for reading simple expressions
consisting of numbers, brackets, addition, subtraction and multiplication with the standard
precedences and left associativity.

```bnf
<number> ::= <digit>*
<expr> ::= <expr> '+' <term> | <expr> '-' <term> | <term>
<term> ::= <term> '*' <atom> | <atom>
<atom> ::= '(' <expr> ')' | <number>
```

Here, the precedence is encoded by the fact that `<expr>` contains `<term>`, but `<term>`
only contains `<atom>`. The `<expr>` on the left of the `'+'` denotes that addition binds
more tightly to the left, which is what we expect.

## The Problem with Left-Recursion
For a first attempt, let's directly translate this grammar into Parsley (for now, we'll
parse into an `Int`: behold, the magic of combinators!):

```scala
import parsley.Parsley, Parsley._
import parsley.character.digit
import parsley.implicits.{charLift, Lift2}

// Standard number parser
val number = digit.foldLeft1[Int](0)((n, d) => n * 10 + d.asDigit)

val add = (x: Int, y: Int) => x + y
val mul = (x: Int, y: Int) => x * y
val sub = (x: Int, y: Int) => x - y

lazy val expr: Parsley[Int] =
  add.lift(expr <* '+', term) <\>
  sub.lift(expr <* '-', term) <\>
  term
lazy val term: Parsley[Int] =
  mul.lift(term <* '*', atom) <|> atom
lazy val atom = '(' *> expr <* ')' <|> number
```

This parser has a few glaring issues: for a start, the `<\>` is causing excessive backtracking!
While there are ways to improve this, that's out of scope for this page. The real problem here is
the _left-recursion_. Imagine you are evaluating this parser, first you look at `expr`, and then
your first task is to evaluate `expr`! Even though this example _compiles_, it won't _run_ without
an infinite loop. The solution is to turn to the `chain` combinators...

## Using `expr.chain`
The left-recursion problem is not a new one, the parser combinator community has known about it
for a long time. There are even some libraries that fix this problem, but they are largely research
libraries and, as such, aren't particularly usable. For parser generators, this problem is much
easier to solve, as they rely on different parsing strategies (like `LR(k)`, for instance) that
evaluate the parser in different ways. For parser combinator libraries, however, it is necessary to
_left-factor_ the grammar. Thankfully, the left-factoring algorithm can be itself encoded nicely
as a combinator: this is embodied by the `chain`-family. Here is the same example as before, but
fixed using `chain.left1`:

```scala
import parsley.Parsley, Parsley._
import parsley.character.digit
import parsley.implicits.charLift
import parsley.expr.chain

// Standard number parser
val number = digit.foldLeft1[Int](0)((n, d) => n * 10 + d.asDigit)

val add = (x: Int, y: Int) => x + y
val sub = (x: Int, y: Int) => x - y

// chain.left1(p: Parsley[A], op: Parsley[(A, A) => A]): Parsley[A]
// (_ #> _): (p: Parsley[A], x: B): Parsley[B] - Think of it like `p ~> pure(x)`!
lazy val expr: Parsley[Int] = chain.left1(term, '+' #> add <|> '-' #> sub)
val term                    = chain.left1[Int, Int](atom, '*' #> (_ * _))
val atom                    = '(' *> expr <* ')' <|> number
```

The structure of the parser is roughly the same, however now you'll notice that `expr` and `term`
are no longer self-recursive, and neither `term` nor `atom` need to be lazy (or have explicit types).
For illustration, the `mul` function from before has been replaced by the `_ * _` function, and this
is to show that to resolve the type, the explicit _two_ type arguments need to be given to `chain.left1`.
The first represents the type of the `atom`s, and the second is the type of the `term` itself: unlike
mainstream parser combinator libraries in Haskell, Parsley allows these types to vary (see the very
end of this page).

In this parser, the nesting of the chains dictates the precedence order (again, terms are found _inside_
expressions and atoms _inside_ terms). Since the addition and subtraction are on the same level, they
belong in the same chain. The `left1` indicates that the operator/s are left-associative and that there
should be at least _one_ of the next layer down. There are also `chain.right1`, `chain.prefix`, and
`chain.postfix` combinators. The building of these parsers, however, is fairly mechanical, and it is
tiresome to keep finding new names for new layers of the precedence table. This is where `expr.precedence`
comes in handy.

## Using `expr.precedence`
The final form of this parser uses a expression parser builder, called `precedence`. Since Parsley parsers
are implemented in pure Scala, there is nothing to stop you from developing tools like this yourself: the
ability to work with parsers as values and develop combinators with them is the biggest advantage of
the approach. That being said, most combinator libraries provide this sort of functionality out of the box
and Parsley is no exception. Let's see the same parser one last time and see what's changed:

```scala
import parsley.Parsley, Parsley._
import parsley.character.digit
import parsley.implicits.charLift
import parsley.expr.{precedence, Ops, InfixL}

val number = digit.foldLeft1[Int](0)((n, d) => n * 10 + d.asDigit)

lazy val atom: Parsley[Int] = '(' *> expr <* ')' <|> number
val expr = precedence[Int](
  atom,
  Ops(InfixL)('*' #> (_ * _)),
  Ops(InfixL)('+' #> (_ + _), '-' #> (_ - _)))
```

This is a _lot_ smaller! The way `precedence` works is that it is first provided with the
`atom` of the expression, and then each precedence level in turn (as many as needed),
starting with the tightest binding operators. These levels are provided in the `Ops`, which
take a fixity, and then any number of parsers which return functions matching the fixity given.
Under the hood it will form the same nested chains that were used in the previous section.
In essence, there is no practical difference between the two implementations.

As mentioned before, the fixity given to `Ops` influences what type the operators need to have.
This works by a Scala feature called _path-dependent_ typing, which is extraordinarily useful.
If you want to know more about this, see the next sub-section. But, for most practical uses,
this is all you'll need to know.

### Path-Dependent Typing and `Ops`/`GOps`
To support the advertised behaviour that the type of an operator depends on the fixity it has,
the `Fixity` trait has an _abstract type_ called `GOp` - which you will have seen in the
documentation for `GOps` - as well as a simpler `Op` type used by `Ops`. Let's take the machinery
behind the simpler `Ops` as an example.

```scala
sealed trait Fixity {
    type GOp[A, B]
    type Op[A] = GOp[A, A]
}

object Ops {
    def apply[A](fixity: Fixity)(ops: Parsley[fixity.Op[A]]*): Ops[A, A] = ???
}
```

This is saying that the types of the parsers we pass to a call to `Ops.apply`
should depend on the type of the `Op` supported by the `fixity`. For instance
, let's take `InfixL` and `Prefix`:

```scala
case object InfixL extends Fixity {
    override type GOp[A, B] = (B, A) => B   //and so `InfixL.Op[A] = (A, A) => A`
}
case object Prefix extends Fixity {
    override type GOp[A, B] = B => B        //and so `Prefix.Op[A] = A => A`
}
```

Why `GOp` works with `A`s and `B`s is explained in the very last subsection, so just
focus on the corresponding `Op[A]` types instead. Now observe the types of the
partial applications of `Ops.apply` to the different fixities:

```scala
def infixLefts[A](ops: Parsley[(A, A) => A]*): Ops[A, A] =
  Ops(InfixL)(ops: _*)
def prefixes[A](ops: Parsley[A => A]*): Ops[A, A] =
  Ops(Prefix)(ops: _*)
```

The path-dependent type of `fixity.Op[A]` allows the types of the parsers to change
accordingly. There is a similar story for the `GOps` object, except it allows the
parsers to consume and produce different types (which in turn requires the explicit
use of `Levels`).

### What is `GOps` anyway?
In some circumstances, it might be desirable to change the type of the parsers at
each layer of the precedence table. This allows for a more strongly-typed AST, for
example. Compared to Haskell, this can be easily achieved in Scala using sub-typing.

For example, we can make an AST for our expressions like so:

```scala
sealed trait Expr
case class Add(x: Expr, y: Term) extends Expr
case class Sub(x: Expr, y: Term) extends Expr

sealed trait Term extends Expr
case class Mul(x: Term, y: Atom) extends Term

sealed trait Atom extends Term
case class Number(x: Int) extends Atom
case class Parens(x: Expr) extends Atom
```

The magic of sub-typing means that `Number(10)` is a valid value of type `Expr`. That
being said, we have a guarantee that an `Expr` can only be found inside a `Mul`
if it is wrapped in `Parens`: since `Expr` is not a subtype of `Term` or `Atom`,
`Mul(Add(Number(6), Number(7)), Number(8))` does _not_ type-check! In this form, `precedence`
works just as it did before, as when `A <: B`, `(B, A) => B <: (B, B) => B` and this matches the
types of chains fine. Indeed, this is the recommended way of doing this!

However, there may be cases where the sub-typing is undesirable,
or otherwise not possible (for example, in Haskell) but we still want these strongly
typed guarantees about the shape of the tree. In this case we would change
the data-type as follows:

```scala
sealed trait Expr
case class Add(x: Expr, y: Term) extends Expr
case class Sub(x: Expr, y: Term) extends Expr
case class OfTerm(t: Term) extends Expr

sealed trait Term
case class Mul(x: Term, y: Atom) extends Term
case class OfAtom(x: Atom) extends Term

sealed trait Atom
case class Number(x: Int) extends Atom
case class Parens(x: Expr) extends Atom
```

Now the question is, how do we use the `precedence` parser now? The types of each of
these constructors no longer match `(A, A) => A`! This is where `GOps` comes in. Where
before we wrote `Ops(InfixL)('*' #> (_ * _))` now we need to write
`GOps[Atom, Term](InfixL)('*' #> Mul)(OfAtom)`. This is saying that the operators on
this level take `Atom`s as their arguments, and produce `Term`s. The `OfAtom` constructor
is provided to handle lone atoms in the expression.

This isn't everything, however. Now that the input and the output varies, we can't just
use varargs to provide each level to the `precedence` function. Instead we must use `Levels[A, B]`.
This, in essence, is a list where each element's input type is the output type of the last.
Instead of `::` and `Nil`, we have these:

```scala
def Levels.empty[A]: Levels[A, A]
// and
case class Level[A, B, C](
    ops: Ops[A, B],
    nextLevels: Levels[B, C])
  extends Levels[A, C]
```

The `Levels` we pass to precedence start, like before, with the tightest binding operators, and the
type of the atom is the input type to the first level. Each level takes the operators on that level
and then the `Levels` that come after it, which in turn consume the output of our operators and
produce a third type `C`. To make this easier, `Levels` has an implicit class exposing an `+:`
operator to combine levels with. Lets see how the expression parser changes:

```scala
import parsley.Parsley, Parsley._
import parsley.character.digit
import parsley.implicits.charLift
import parsley.expr.{precedence, Ops, InfixL}

val number = digit.foldLeft1[Int](0)((n, d) => n * 10 + d.asDigit)

lazy val atom: Parsley[Atom] = '(' *> expr.map(Parens) <* ')' <|> number.map(Number)
val expr = precedence[Atom, Expr](
  atom,
  GOps[Atom, Term](InfixL)('*' #> Mul)(OfAtom) +:
  GOps[Term, Expr](InfixL)('+' #> Add, '-' #> Sub)(OfTerm) +:
  Levels.empty[Expr])
```

Not so different from the original, but if you can allow sub-typing in your AST, you can use the
simpler, recommended, `Ops` + varargs style!

### Afternote: Why `(B, A) => B` and `B => B`?
The types given to each fixity are as follows:

* `InfixL` is `(B, A) => B`
* `InfixR` is `(A, B) => B`
* `Prefix` and `Postfix` are both `B => B`

This might seem confusing at first: why, for instance, do the unary operators not mention `A` at all?
Well, let's first understand why `(B, A) => B` is appropriate for left-associative things but not
right ones.

```scala
sealed trait Expr
case class LOp(x: Expr, y: Int) extends Expr
case class ROp(x: Int, y: Expr) extends Expr
case class Number(x: Int) extends Expr
```

Notice that `LOp(LOp(Number(6), 5), 4)` is ok, because the right hand argument to `LOp` is always an
`Int` and the left-hand argument is always an expression. In the case of `6`, `Int` is not an `Expr`,
so we wrap it up in the `Number` constructor. So, for `LOp`, if we take `A = Int` and `B = Expr`,
it has the shape `(B, A) => B`. On the other hand, `ROp(ROp(Number(6), 5), 4)` is not ok, because
`ROp(...)` is not an `Int`! This justifies the `(A, B) => B` type: like-expressions can appear on the
right, but not the left. The level for this would be `GOp[Int, Expr](InfixL)('@' #> LOp)(Number)` or
`GOp[Int, Expr](InfixR)('@' #> ROp)(Number)` (notice that switching them round wouldn't type-check!)

For `Prefix` and `Postfix` it's a similar story:

```scala
sealed trait BoolExpr
case class Not(x: BoolExpr) extends BoolExpr
case class Literal(b: Boolean) extends BoolExpr
```

We would like to be able to write `Not(Not(Literal(False)))`, which means that `Not` needs to accept
the same type as itself. This explains `B => B`, and in this case, the booleans themselves need to be
wrapped up with `Literal` of shape `A => B`. This is the same role of `Number` before, which also has
shape `A => B`. The level for this would be `GOp[Boolean, BoolExpr]("not" #> Not)(Literal)`.