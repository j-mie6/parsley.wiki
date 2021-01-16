In Parsley `v2.2.0`, the `new-style` API has been introduced, which will become
the _only_ API upon the release of Parsley `v3.0.0`. Until that time comes, the
documentation will reference both the `old-style` and the `new-style`, but
anything `old-style` is deprecated, and for the most part a direct equivalent
can be found (documented in the deprecation message).

## Breaking Changes (post `v3.0.0`)
The following direct renamings have been made:

* `parsley.Char` renamed to `parsley.char`
* `parsley.Implicits` renamed to `parsley.implicits`
* `parsley.Combinator` renamed to `parsley.combinator`

The functionality in `parsley.ExpressionParser` was redesigned (see the next section).

The following combinators were moved:

* In `parsley`:
    * `Reg` moved to `parsley.register.Reg`
    * `Impl` moved to `parsley.token.Impl`
    * `LanguageDef` moved to `parsley.token.LanguageDef`
    * `Parser` moved to `parsley.token.Parser`
    * `Predicate` moved to `parsley.token.Predicate`
    * `TokenParser` moved to `parsley.token.Lexer`
    * `BitGen` moved to `parsley.token.BitGen`
    * `CharSet` moved to `parsley.token.CharSet`
    * `NotRequired` moved to `parsley.token.NotRequired`
* In `parsley.Parsley`:
    * `many` moved to `parsley.combinator.many`
    * `skipMany` moved to `parsley.combinator.skipMany`
    * `lift1` moved to `parsley.lift.lift1`
    * `lift2` moved to `parsley.lift.lift2`
    * `lift3` moved to `parsley.lift.lift3`
    * `get` moved to `parsley.registers.get`
    * `put` moved to `parsley.registers.put`
    * `gets` moved to `parsley.registers.gets`
    * `modify` moved to `parsley.registers.modify`
    * `local` moved to `parsley.registers.local`
    * `rollback` moved to `parsley.registers.rollback`
* In `parsley.Combinator`:
    * `notFollowed by` moved to `parsley.Parsley.notFollowedBy`
    * `chainPre` moved to `parsley.expr.chain.prefix`
    * `chainPost` moved to `parsley.expr.chain.postfix`
    * `chainl` moved to `parsley.expr.chain.left`
    * `chainr` moved to `parsley.expr.chain.right`
    * `chainl1` moved to `parsley.expr.chain.left1`
    * `chainr1` moved to `parsley.expr.chain.right1`

### Changes to `parsley.ExpressionParser`
The expression parser machinery has been simplified. Basic changes are:

* `ExpressionParser` is now `parsley.expr.precedence`
* `ExpressionParser.Levels` moved to `parsley.expr.Levels`
* `ExpressionParser.Level` moved to `parsley.expr.Level`
* `ExpressionParser.MonoOps` has been removed
* `ExpressionParser.Assoc` and subclasses have been removed
* `ExpressionParser.Infixes` and subclasses have been removed
* `ExpressionParser.Unaries` has been removed
* `ExpressionParser.Lefts` has been removed
* `ExpressionParser.Rights` has been removed
* `ExpressionParser.Postfixes` has been removed
* `ExpressionParser.Prefixes` has been removed

The `new-style` expression parser is based around the trait `Ops[-A, B]`,
values of which can be constructed with the `Ops` and `GOps` (Generalised
Ops) objects. Since `GOps` now encapsulates the logic for all four of
`Lefts`, `Rights`, `Postfixes`, and `Prefixes`; and `Ops` encapsulates
both `Infixes` and `Unaries`; the new `Fixity` trait is used to provide
the correct type to any given `Ops`/`GOps`. This is achieved by using
_path-dependent typing_. In short:

```scala
trait Fixity {
    type GOp[-A, B]
    type Op[A] = GOp[A, A]
}

object Ops {
    def apply[A](fixity: Fixity)(ops: Parsley[fixity.Op[A]]*): Ops[A, A]
}
```
This is saying that the types of the parsers we pass to a call to `Ops.apply`
should depend on the type of the `Op` supported by the `fixity`. For instance
, let's take `InfixL` and `Prefix`:

```scala
case object InfixL extends Fixity {
    type GOp[-A, B] = (B, A) => B   //and so `InfixL.Op[A] = (A, A) => A`
}
case object Prefix extends Fixity {
    type GOp[-A, B] = B => B        //and so `Prefix.Op[A] = A => A`
}
```

Now observe the types of the partial applications of `Ops.apply` to the different
fixities:

```scala
def infixLefts[A](ops: Parsley[(A, A) => A]): Ops[A, A] =
  Ops(InfixL)(ops: _*)
def prefixes[A](ops: Parsley[A => A]): Ops[A, A] =
  Ops(Prefix)(ops: _*)
```

The path-dependent type of `fixity.Op[A]` allows the types of the parsers to change
accordingly. There is a similar story for the `GOps` object, except it allows the
parsers to consume and produce different types (which in turn requires the explicit
use of `Levels`).

Here is two full examples that show how the `new-style` and `old-style` expression
parsers are related to eachother:

```scala
// old-style
lazy val atom: Parsley[Int] = natural <|> ('(' *> expr <* ')')
val exprParser = ExpressionParser[Int](atom,
    Unaries[Int](Prefix, '-' #> (x => -x)),
    Infixes[Int](LeftAssoc, '/' #> (_/_)),
    Infixes[Int](LeftAssoc, '*' #> (_*_)),
    Infixes[Int](LeftAssoc, '+' #> (_+_), '-' #> (_-_)))
lazy val expr = exprParser.expr

// new-style
lazy val atom: Parsley[Int] = natural <|> ('(' *> expr <* ')')
lazy val expr = precedence[Int](atom,
    Ops(Prefix)('-' #> (x => -x)),
    Ops(InfixL)('/' #> (_/_)),
    Ops(InfixL)('*' #> (_*_)),
    Ops(InfixL)('+' #> (_+_), '-' #> (_-_)))
```

And also for `GOps` based precedence:

```scala
// Non-monolithic AST (with no subtyping: for subtyping you may use Ops)
sealed trait Expr
case class Add(x: Expr, y: Term) extends Expr
case class ExprOf(x: Term) extends Expr
sealed trait Term
case class Mul(x: Atom, y: Term) extends Term
case class TermOf(x: Atom) extends Term
sealed trait Atom
case class Parens(x: Expr) extends Atom
case class Num(x: Int) extends Atom

// old-style
lazy val expr: Parsley[Expr] = exprParser.expr
lazy val atom = natural.map(Num) <|> ('(' *> expr.map(Parens) <* ')')
lazy val exprParser = ExpressionParser[Atom, Expr](atom,
    Rights[Atom, Term]('*' #> Mul.apply)(TermOf) +:
    Lefts[Term, Expr]('+' #> Add.apply)(ExprOf) +:
    Levels.empty[Expr])

// new-style
lazy val expr: Parsley[Expr] = precedence[Atom, Expr](atom,
    GOps[Atom, Term](InfixR)('*' #> Mul.apply)(TermOf) +:
    GOps[Term, Expr](InfixL)('+' #> Add.apply)(ExprOf) +:
    Levels.empty[Expr])
lazy val atom = natural.map(Num) <|> ('(' *> expr.map(Parens) <* ')')
