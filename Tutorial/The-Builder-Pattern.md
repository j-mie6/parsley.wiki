<!--
This page takes a huge leap forward in terms of how parsers are designed and integrated with
the Abstract Syntax Trees they so often produce. An important (and often overlooked) aspect of
parsing with combinators is how position information in the parser is preserved in the
generated structure. In my experience, I've found this is often done as an afterthought, when
the programmer realises that the information is important: for instance, when performing
Semantic Analysis in a compiler... And, usually, its introduction makes a complete mess of an otherwise nice looking parser.

The joy of the Builder pattern, which this page introduces, is that it separates the building
of the AST during parsing from whether or not that AST node needs position information, or
indeed the mechanics of putting together the components in the right way. This separation
creates a pleasant cleanliness in the main body of the grammar, which by this point now retains
the simple elegance we might expect to see with a plain old BNF representation. If you've been
unconvinced so far that parser combinators look very similar to the grammar they represent,
this may change your perspective.
-->

By this point, we've seen how to effectively build expression parsers, lexers, and how to handle whitespace in a clean way. However, something we've not touched on yet is how to encode the position information into any data-types produced by our parsers. In fact, the way we can build our results from our parsers can be greatly improved. We'll focus on expanding the same parser from the previous pages, since in its current form it has a variety of different types of constructors. What I will do, however it expand it with some basic `let`-binding expressions. We'll use the same `lexer` object as before, but I will add the keywords `let` and `in` to the keyword set. Previously, the grammar we were working with would have been:

```bnf
<number>     ::= ...
<identifier> ::= ...
<atom>       ::= '(' <expr> ')' | <number> | <identifier>
<negated>    ::= 'negate' <negated> | <atom>
<term>       ::= <term> '*' <atom> | <atom>
<expr>       ::= <expr> ('+' | '-') <term> | <term>
```

We'll extend this to include a let syntax as follows:

```bnf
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
import parsley.combinator.sepEndBy1
import parsley.implicits.Lift2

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
    import lexer.implicits.implicitLexeme
    import lexer.{number, topLevel, identifier}
    import ast._

    private lazy val atom: Parsley[Expr] =
        "(" *> expr <* ")" <|> number.map(Num) <|> identifier.map(Var)
    private lazy val expr = precedence[Expr](
        atom,
        Ops(Prefix)("negate" #> Neg),
        Ops(InfixL)("*" #> Mul),
        Ops(InfixL)("+" #> Add, "-" #> Sub))

    private lazy val binding = Binding.lift(identifier, "=" *> letExpr)
    private lazy val bindings = sepEndBy1(binding, ";")
    private lazy val letExpr: Parsley[LetExpr] =
      Let.lift("let" *> bindings, "in" *> expr) <|> expr

    val parser = topLevel(letExpr)
}
```

So far, so good. However, if I now said that we need to encode position information into our language's AST then things are going to need to change.