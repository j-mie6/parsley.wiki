**WARNING: This page hasn't been ported to Parsley 3.x yet!**


We've covered a lot of ground in the series so far! I think it's time to take a medium-length
break and implement a parser for a (somewhat) simplified Haskell from scratch. Haskell is a
deceptively simple looking language, but is actually a minefield of ambiguous parses and the
whitespace sensitivity in the language makes it even trickier. For now, I'm going to make a
couple of simplifications: firstly, I'm disallowing multi-line _anything_. We are going to make
a `\n` a significant character and not include it in the whitespace parsing (at least until
part 3!). Furthermore, I'm banning `where` clauses, more than one definition in a `let`, guards
on a new line, and `case` statements _must_ use `{}` (these are optional in Haskell, so long as
the code is well-indented). I'm also not going to deal with user defined operators, because the
introduction of these during the parser does create a context-sensitive grammar, which I'd
prefer to avoid for now. With that being said, here's the grammar. I wouldn't recommend spending
too much time looking at the grammar, and instead we'll get started with the fairly easy task of
lexing.

```ebnf
<program> ::= ((<data> | <declaration> | <clause>) NEWLINE)*

<data>         ::= 'data' <con-id> <var-id>* '=' <constructors>
<constructors> ::= <constructor> ['|' <constructors>]
<constructor>  ::= <con-id> <type-atom>*

<declaration> ::= <var-id> '::' <type>

<clause>     ::= <var-id> <pat-naked>* [<guard>] '=' <expr>
<pat-naked>  ::= <var-id> | <pat-con> | '()' | '[]' | <literal> | '_'
               | '(' <pat> ')'
               | '(' <pat> [',' <pat>]+ ')'
               | '[' <pat> [',' <pat>]* ']'
<pat>        ::= <pat-paren> [':' <pat>]
<pat-paren>  ::= <pat-app> | <pat-naked>
<pat-app>    ::= <pat-con> <apat>+
<pat-con>    ::= '(' ','+ ')' | <con-id> | '(' ':' ')'

<guard>     ::= '|' <expr>

<type>      ::= <type-app> ['->' <type>]
<type-app>  ::= <type-atom>+
<type-atom> ::= <type-con> | <var-id> | '()'  | '[' <type> ']' | '(' <type> (',' <type> ')')+ | '(' <type> ')'
<type-con>  ::= <con-id> | '[]' | '(->)' | '(' ','+ ')'

<expr>    ::= [<expr> '$'] <expr-1>
<expr-1>  ::= <expr-2> ['||' <expr-1>]
<expr-2>  ::= <expr-3> ['&&' <expr-2>]
<expr-3>  ::= <expr-4> [('<' | '<=' | '>' | '>=' | '==' | '/=') <expr-4>]
<expr-4>  ::= <expr-5> [(':' | '++') <expr-4>]
<expr-5>  ::= [<expr-5> ('+' | '-')] <expr-6>
<expr-6>  ::= '-' <expr-6> | <expr-7>
<expr-7>  ::= [<expr-7> ('*' | '/')] <expr-8>
<expr-8>  ::= <expr-9> ['^' <expr-8>]
<expr-9>  ::= <expr-10> ['.' <expr-9>]
<expr-10> ::= '\' <pat-naked>+ '->' <expr>
            | 'let' <clause> 'in' <expr>
            | 'if' <expr> 'then' <expr> 'else' <expr>
            | 'case' <expr> 'of' '{' <alt> [(';'|NEWLINE) <alt>]* '}'
            | <func-app>
<alt> ::= <pat> '->' <expr>
<func-app> ::= <term>+
<term> ::= <var-id> | <con-id> | '()' | '(' ','+ ')'
         | '(' <expr> ')'
         | '(' <expr> (',' <expr>)+) ')'
         | '[' [<expr> (',' <expr>)*] ']'
         | <literal>
<literal> ::= FLOAT | INTEGER | STRING | CHAR
<var-id> ::= VAR-ID
<con-id> ::= CON-ID
```

## Lexing
As it turns out, lexing Haskell in Parsley is particularly easy: the `Lexer` class is compliant
with the Haskell specification!

```scala
object lexer {
    import parsley.token.{Lexer, Predicate, LanguageDef}
    import parsley.character.{alphaNum, upper, lower, newline}
    import parsley.combinator.{many, option}
    import parsley.implicits.{stringLift, charLift, Map3}
    private val haskell = LanguageDef.plain.copy(
        commentStart = "/*",
        commentEnd = "*/",
        commentLine = "//",
        nestedComments = true,
        keywords = Set("if", "then", "else", "data", "where", "let", "in", "case", "of"),
        operators = Set("$", "||", "&&", "<", "<=", ">", ">=", "==",
                        "/=", ":", "++", "+", "-", "*", "/", "^", "."),
        identLetter = Predicate(c => c.isLetterOrDigit || c == '_' || c == '\''),
        space = Predicate(c => c == ' ' || c == '\t') // No newlines!
    )

    private val lexer = new Lexer(haskell)

    private val identifierTail = many(alphaNum <|> '_')
    private def idMaker(leading: Parsley[Char]) = (leading, identifierTail, many('\'')).map {
        case (first, middle, primes) => s"$first${middle.mkString}${primes.mkString}"
    }
    val CON_ID = idMaker(upper)
    val VAR_ID = idMaker(lower).filterOut {
        case k if haskell.keywords(k) => s"keyword $k cannot be used as an identifier"
    }
    val INTEGER = lexer.natural
    val FLOAT = lexer.float
    val INT_OR_FLOAT = lexer.naturalOrFloat
    val STRING = lexer.stringLiteral
    val CHAR = lexer.charLiteral

    val NEWLINE = void(lexer.lexeme(newline))

    object implicits {
        implicit def implicitLexeme(s: String): Parsley[Unit] = {
            if (haskell.keywords(s))       lexer.keyword(s)
            else if (haskell.operators(s)) lexer.maxOp(s)
            else                           void(lexer.symbol_(s))
        }
    }
}
```
The only tricky bit here is identifiers. Ideally, we can make a distinction between so-called
constructor ids and variable ids. Also, the `'` character is only available on the end of an
identifier. I've made a `idMaker` combinator to deal with this, which first builds an
identifier of the correct type and then, like usual, verifies it isn't a keyword (in the
lowercase case only, all Haskell keywords are lowercase). I've exposed `INT_OR_FLOAT` to our interface here, since it prevents any backtracking required by `INTEGER | FLOAT`. Also seen here, is the `NEWLINE` token, which we will use in the parser to deliberate delimit newlines, but still
ensure it consumes whitespace! The reason I have picked the shouty-case names is to mimic how tokens sometimes look in grammars. This is purely stylistic, but will help us distinguish between parts of our parser and the primitives of our lexer.

## The AST + Builder Pattern
Now it's time to build the AST for our Haskell Parser to return. Since we'll be using the
Builder pattern anyway, I get a choice about whether or not I want position tracking for each
node in the tree. Just to keep the AST looking simple, I'll not track anything. Of course, if I
did change my mind, I could do it here in each individual builder. More interesting will be
what builder shapes I pick for each of the AST nodes. Let's start by just outlining the
datatypes themselves and why they are how they are:

```scala
object ast {
    case class HaskellProgram(lines: List[ProgramUnit])
    sealed trait ProgramUnit
    case class Data(id: ConId, tys: List[VarId], cons: List[Con]) extends ProgramUnit
    case class Con(id: ConId, tys: List[Type])

    case class Decl(id: VarId, ty: Type) extends ProgramUnit

    case class Clause(id: VarId, pats: List[Pat], guard: Option[Expr], rhs: Expr) extends ProgramUnit
    sealed trait Pat
    case class PatCons(x: PatParen, xs: Pat) extends Pat
    sealed trait PatParen extends Pat
    case class PatApp(con: PatCon, args: List[PatNaked]) extends PatParen
    sealed trait PatNaked extends PatParen
    case object NilCon extends PatNaked
    case object Wild extends PatNaked
    case class NestedPat(pat: Pat) extends PatNaked
    case class PatTuple(xs: List[Pat]) extends PatNaked
    case class PatList(xs: List[Pat]) extends PatNaked
    sealed trait PatCon extends PatNaked
    case object ConsCon extends PatCon

    sealed trait Type
    case class FunTy(argTy: Type_, resTy: Type) extends Type
    sealed trait Type_
    case class TyApp(tyF: Type_, tyX: TyAtom) extends Type_
    sealed trait TyAtom extends Type_
    case object UnitTy extends TyAtom
    case class ListTy(ty: Type) extends TyAtom
    case class TupleTy(tys: List[Type]) extends TyAtom
    // This is needed if we want to maximise the well-typedness of the parser
    // For a parser as big as this one, it's definitely desirable: we can always
    // weaken the types later if we want to!
    case class ParenTy(ty: Type) extends TyAtom
    case object ListConTy extends TyAtom
    case object FunConTy extends TyAtom
    case class TupleConTy(arity: Int) extends TyAtom

    // We'll model this layer by layer, to maximise the flexiblity whilst maintaining
    // The type safety: by using subtyping, we can avoid useless wrapper constructors
    sealed trait Expr
    case class WeakApp(f: Expr, arg: Expr1) extends Expr
    sealed trait Expr1 extends Expr
    case class Or(x: Expr2, y: Expr1) extends Expr1
    sealed trait Expr2 extends Expr1
    case class And(x: Expr3, y: Expr2) extends Expr2
    sealed trait Expr3 extends Expr2
    // We could certainly compress this by factoring out the op!
    // Notice that these operators have Expr4 on both sides: this implies they are
    // not left _or_ right associative! x < y < z is not legal in Haskell
    // In fact, if we used GOps in the parser and removed subtyping,
    // this would prevent us from accidentally using the InfixL or InfixR abstractions
    // (but here, Expr4 <: Expr3)
    case class Less(x: Expr4, y: Expr4) extends Expr3
    case class LessEqual(x: Expr4, y: Expr4) extends Expr3
    case class Greater(x: Expr4, y: Expr4) extends Expr3
    case class GreaterEqual(x: Expr4, y: Expr4) extends Expr3
    case class Equal(x: Expr4, y: Expr4) extends Expr3
    case class NotEqual(x: Expr4, y: Expr4) extends Expr3
    sealed trait Expr4 extends Expr3
    case class Cons(x: Expr5, xs: Expr4) extends Expr4
    case class Append(xs: Expr5, ys: Expr4) extends Expr4
    sealed trait Expr5 extends Expr4
    case class Add(x: Expr5, y: Expr6) extends Expr5
    case class Sub(x: Expr5, y: Expr6) extends Expr5
    sealed trait Expr6 extends Expr5
    case class Negate(x: Expr6) extends Expr6
    sealed trait Expr7 extends Expr6
    case class Mul(x: Expr7, y: Expr8) extends Expr7
    case class Div(x: Expr7, y: Expr8) extends Expr7
    sealed trait Expr8 extends Expr7
    case class Exp(x: Expr9, y: Expr8) extends Expr8
    sealed trait Expr9 extends Expr8
    case class Comp(f: Expr10, g: Expr9) extends Expr9
    sealed trait Expr10 extends Expr9
    case class Lam(args: List[Pat], body: Expr) extends Expr10
    case class Let(binding: Clause, in: Expr) extends Expr10
    case class If(cond: Expr, thenExpr: Expr, elseExpr: Expr) extends Expr10
    case class Case(scrutinee: Expr, cases: List[Alt]) extends Expr10
    case class Alt(pat: Pat, body: Expr)
    sealed trait Expr10_ extends Expr10
    case class StrongApp(f: Expr10_, arg: Term) extends Expr10_

    sealed trait Term extends Expr10_
    case class ConId(v: String) extends Term with PatCon with TyAtom
    case class VarId(v: String) extends Term with PatNaked with TyAtom
    case object UnitCon extends Term with PatNaked
    case class TupleCon(arity: Int) extends Term with PatCon
    case class ParensVal(x: Expr) extends Term
    case class TupleLit(xs: List[Expr]) extends Term
    case class ListLit(xs: List[Expr]) extends Term

    trait Literal extends Term with PatNaked
    case class HsInt(x: Int) extends Literal
    case class HsString(s: String) extends Literal
    case class HsChar(c: Char) extends Literal
    case class HsDouble(x: Double) extends Literal
}
```

There is a lot of constructors here, but that's because the grammar is quite big. Notice that
the shape of the AST roughly follows the shape of the grammar (down to the naming). Subtyping
has been used where the same rule can appear in multiple places (`ConId` or `VarId` for
instance). This helps keep the parser simple whilst still providing a level of type safety. We
know, for instance, the associativity of the operators purely based on their types alone. By
generalising, we can see that left-associative types are shaped like `(B, A) => B`, right
associative ones as `(A, B) => B` and non-associative ones as `(A, A) => B`. This is a helpful
guide for us, and in fact it will also ensure that we can't get the precedence table "wrong". A
consequence, as we'll see later, is we will be forced to use `GOps` instead of `Ops` in the
precedence tables.

### The Builders
Next up, we can define the builders for each of these AST nodes, the only annoyance being that
because they are supposed to be _companion objects_ to the classes, they have to be defined in
the same file. We could get around this by creating a separate builders object and not
importing the AST in the parser object, but this will quickly fall apart as soon as we need to
be explicit with our type annotations for the parser (we'd need to start renaming imported
things from one of the objects to compensate). So I will define the builders in the same place
as the AST nodes. Note that, when an AST node is already a `case object`, we can't give it a
companion object, so this forms a good candidate to just extend `ParserBuilder`. Since Parsley
does not define `ParserBuilder` I'll again leave it here:

```scala
trait ParserBuilder[T] {
    val parser: Parsley[T]
    final def <#(p: Parsley[_]): Parsley[T] = parser <* p
}
```

Let's start with the builders that use the `ParserBuilder` abstraction. These are, excluding a couple of them, all of the operators, and the singletons.

```scala
object WeakApp extends ParserBuilder[(Expr, Expr1) => Expr] { val parser = pure(WeakApp(_, _)) }
object Or extends ParserBuilder[(Expr2, Expr1) => Expr1] { val parser = pure(Or(_, _)) }
object And extends ParserBuilder[(Expr3, Expr2) => Expr2] { val parser = pure(And(_, _)) }
object Cons extends ParserBuilder[(Expr5, Expr4) => Expr4] { val parser = pure(Cons(_, _)) }
object Append extends ParserBuilder[(Expr5, Expr4) => Expr4] { val parser = pure(Append(_, _)) }
object Add extends ParserBuilder[(Expr5, Expr6) => Expr5] { val parser = pure(Add(_, _)) }
object Sub extends ParserBuilder[(Expr5, Expr6) => Expr5] { val parser = pure(Sub(_, _)) }
object Negate extends ParserBuilder[Expr6 => Expr6] { val parser = pure(Negate(_)) }
object Mul extends ParserBuilder[(Expr7, Expr8) => Expr7] { val parser = pure(Mul(_, _)) }
object Div extends ParserBuilder[(Expr7, Expr8) => Expr7] { val parser = pure(Div(_, _)) }
object Exp extends ParserBuilder[(Expr9, Expr8) => Expr8] { val parser = pure(Exp(_, _)) }
object Comp extends ParserBuilder[(Expr10, Expr9) => Expr9] { val parser = pure(Comp(_, _)) }

object ConPat extends ParserBuilder[(ConId, List[Pat]) => ConPat] { val parser = pure(ConPat(_, _) }
object FunTy extends ParserBuilder[(Type_, Type) => FunTy] { val parser = pure(FunTy(_, _)) }

case object UnitTy extends TyAtom with ParserBuilder[TyAtom] { val parser = pure(UnitTy) }
case object ListConTy extends TyAtom with ParserBuilder[TyAtom] { val parser = pure(ListConTy) }
case object FunConTy extends TyAtom with ParserBuilder[TyAtom] { val parser = pure(FunConTy) }
case object UnitVal extends Term with ParserBuilder[Term] { val parser = pure(UnitVal) }
```

There's, again, nothing much to see here:

* The case objects at the end now also extend the `ParserBuilder` for their supertype
* Since none of these classes have position tracking, the parsers are just `pure`. This does
  not impact performance
* The operators have to be careful to down-cast to their super-type: otherwise the precedence table
  will complain that we can't produce, say, `Or`s from just an `Expr2` on its own. `Expr2 <: Expr1`, not a subtype of `Or`!

The next set are more interesting, because on first look you might have assumed they would be just
like the previous operators.

```scala
import parsley.implicits.Map2
object Less {
    def apply(x: =>Parsley[Expr4], y: =>Parsley[Expr4]): Parsley[Less] = (x, y).map(Less(_, _))
}
object LessEqual {
    def apply(x: =>Parsley[Expr4], y: =>Parsley[Expr4]): Parsley[LessEqual] = (x, y).map(LessEqual(_, _))
}
object Greater {
    def apply(x: =>Parsley[Expr4], y: =>Parsley[Expr4]): Parsley[Greater] = (x, y).map(Greater(_, _))
}
object GreaterEqual {
    def apply(x: =>Parsley[Expr4], y: =>Parsley[Expr4]): Parsley[GreaterEqual] = (x, y).map(GreaterEqual(_, _))
}
object Equal {
    def apply(x: =>Parsley[Expr4], y: =>Parsley[Expr4]): Parsley[Equal] = (x, y).map(Equal(_, _))
}
object NotEqual {
    def apply(x: =>Parsley[Expr4], y: =>Parsley[Expr4]): Parsley[NotEqual] = (x, y).map(NotEqual(_, _))
}
```

The reason we've chosen this style of builder is because the operators are not left or right
associative. As such, they are _not_ going to be part of the precedence table we'll build in the
main parser. The rest of the builders are straight forward, so I'll include them in a spoiler
below, since they are pretty mechanical, like those we've already seen. Again, we could omit the
builders in this parser, since we aren't interested in position information: but it would be a
pain to change later if we change our minds. Notably though, there are two AST nodes I'm _not_
going to give builders to: `StrongApp`, `TyApp`. If you look at the grammar, you'll see that the
two relevant rules are both just `many`-like. Another option for these datatypes would have been
to have taken a `List` of the sub-parses. But, morally, Haskell function applications are done one
at a time so I've not flattened the structure, and as we'll see, we'll use a `reduce` to handle
these cases. In reality, providing a position to either of these two nodes is quite difficult,
because they are actually both delimited by `' '`, so there really isn't a sensible position to
latch on to.

<details>
<summary>The remainder of the builders</summary>
<p>

```scala
object Lam {
    def apply(args: =>Parsley[List[Pat]], body: =>Parsley[Expr]): Parsley[Lam] = (args, body).map(Lam(_, _))
}
object Let {
    def apply(binding: =>Parsley[Clause], in: =>Parsley[Expr]): Parsley[Let] = (binding, in).map(Let(_, _))
}
object If {
    def apply(cond: =>Parsley[Expr], thenExpr: =>Parsley[Expr], elseExpr: =>Parsley[Expr]): Parsley[If] = (cond, thenExpr, elseExpr).map(If(_, _, _))
}
object Case {
    def apply(scrutinee: =>Parsley[Expr], cases: =>Parsley[List[Alt]]): Parsley[Case] = (scrutinee, cases).map(Case(_, _))
}
object Alt {
    def apply(pat: =>Parsley[Pat], body: =>Parsley[Expr]): Parsley[Alt] = (pat, body).map(Alt(_, _))
}
object ConId {
    def apply(v: =>Parsley[String]): Parsley[ConId] = v.map(ConId(_))
}
object VarId {
    def apply(v: =>Parsley[String]): Parsley[VarId] = v.map(VarId(_))
}
object TupleConVal {
    def apply(arity: =>Parsley[Int]): Parsley[TupleConVal] = arity.map(TupleConVal(_))
}
object ParensVal {
    def apply(x: =>Parsley[Expr]): Parsley[ParensVal] = x.map(ParensVal(_))
}
object TupleLit {
    def apply(xs: =>Parsley[List[Expr]]): Parsley[TupleLit] = xs.map(TupleLit(_))
}
object ListLit {
    def apply(xs: =>Parsley[List[Expr]]): Parsley[ListLit] = xs.map(ListLit(_))
}
object HsInt {
    def apply(x: =>Parsley[Int]): Parsley[HsInt] = x.map(HsInt(_))
}
object HsString {
    def apply(s: =>Parsley[String]): Parsley[HsString] = s.map(HsString(_))
}
object HsChar {
    def apply(c: =>Parsley[Char]): Parsley[HsChar] = c.map(HsChar(_))
}
object HsDouble {
    def apply(x: =>Parsley[Double]): Parsley[HsDouble] = x.map(HsDouble(_))
}
object Data {
    def apply(id: =>Parsley[ConId], tys: =>Parsley[List[VarId]], cons: =>Parsley[List[Con]]): Parsley[Data] = (id, tys, cons).map(Data(_, _, _))
}
object Con {
    def apply(id: =>Parsley[ConId], tys: =>Parsley[List[Type]]): Parsley[Con] = (id, tys).map(Con(_, _))
}
object Decl {
    def apply(id: =>Parsley[VarId], ty: =>Parsley[Type]): Parsley[Decl] = (id, ty).map(Decl(_, _))
}
object Clause {
    def apply(id: =>Parsley[VarId], pats: =>Parsley[List[Pat]], guard: =>Parsley[Option[Expr]], rhs: =>Parsley[Expr]): Parsley[Clause] =
        (id, pats, guard, rhs).map(Clause(_, _, _, _))
}
object TuplePat {
    def apply(elems: =>Parsley[List[Pat]]): Parsley[TuplePat] = elems.map(TuplePat(_))
}
object ConsPat {
    def apply(x: =>Parsley[Pat], xs: =>Parsley[ListPat]): Parsley[ConsPat] = (x, xs).map(ConsPat(_, _))
}
object ListLitPat {
    def apply(xs: =>Parsley[List[Pat]]): Parsley[ListLitPat] = xs.map(ListLitPat(_))
}
object TupleConTy {
    def apply(arity: =>Parsley[Int]): Parsley[TupleConTy] = arity.map(TupleConTy(_))
}
object ParenTy {
    def apply(ty: =>Parsley[Type]): Parsley[ParenTy] = ty.map(ParenTy(_))
}
object TupleTy {
    def apply(tys: =>Parsley[List[Type]]): Parsley[TupleTy] = tys.map(TupleTy(_))
}
object ListTy {
    def apply(ty: =>Parsley[Type]): Parsley[ListTy] = ty.map(ListTy(_))
}
```

</p>
</details>

## Parsing
Now it's finally time to tackle the parser itself. Remember, our lexer handles all whitespace
(except newlines) for us, and our builders would handle position information for us. The type of
the AST is going to help us make sure that the parsers are constructed in the right way. One
concern we need to be aware of is notice areas of the grammar where ambiguity lies, and make sure
we resolve it properly with `attempt` (and only when needed!). Let's start at the bottom and work
our way up: this means tackling, in order, atoms, expressions, patterns, clauses, types,
declarations, and then finally data.

### Atoms of the Expression
Let's make a start with `<term>`. There is nothing particular special about this, but we will need
to be careful to handle the difference between tupled expressions and parenthesised expressions.
There are a couple of ways we can try and tackle this: the first is to write both cases out and be
sure to `attempt` one of them, so we can back out if required. The second is to parse them as one
case together and then disambiguate which of the constructors should be used in a builder! I'm
going to take the first approach for now, and then we can revisit later. Now for the `<term>`
parser:

```scala
object parser {
    import lexer._
    import implicits.implicitLexeme
    import ast._
    import parsley.combinator.{sepBy, sepBy1}

    def count1(p: =>Parsley[_]): Parsley[Int] = p.foldLeft1(0)((n, _) => n + 1)

    private val `<expr>`: Parsley[Expr] = ???

    private val `<term>` = (`<var-id>` <|> `<con-id>` <|> (UnitVal <# "()")
                        <\> TupleConVal("(" *> count1(",") <* ")")
                        <\> ParensVal("(" *> `<expr>` <* ")")
                        <|> TupleLit("(" *> sepBy1(`<expr>`, ",") <* ")")
                        <|> ListLit("[" *> sepBy(`<expr>`, ",") <* "]")
                        <|> `<literal>`)
    private val `<literal>` = HsDouble(FLOAT) <\> HsInt(INTEGER) <|> HsString(STRING) <|> HsChar(CHAR)

    private val `<var-id>` = VarId(VAR_ID)
    private val `<con-id>` = ConId(CON_ID)
}

```

Here, I've followed the structure of the grammar quite closely. I'm making use of the `sepBy` and
`sepBy1` combinators to handle the comma separated values and parse them into a list. Notice that
there are three instances of backtracking _alone_ in this parser. Tuple constructions (like
`(,,,)`), parenthesised values, and tuple literals all share the `(` token. That being said, so
does `()`, but there it's been treated as a single atomic token by our `implicitLexeme`, so no
backtracking required at the branching level. As I said, this could get expensive, so we will
re-visit it later. The same crops up with `FLOAT` and `INTEGER`, which may also overlap with each
other: again, we will re-visit this later and use the `FLOAT_OR_INT` token instead. To deal with
the number of `,` representing the arity of a tuple constructor operator, I've also drafted up a
`count1` combinator, which will parse its given parser one or more times, counting the number of
successes. You'll also notice that, in Scala, anything goes between backticks! For this parser,
I'll go with this notation to make it match a little more closely with the grammar itself (and for
variety): it's up to you whether or not you like this notation. One thing that's nice about it is
that it clearly distinguishes between our combinators and the grammar rules themselves.

### Expressions
Next we'll tackle up to `<expr>`. By now, we should know that the correct tool to reach for is
`precedence`. But, as I alluded to in the builders, it isn't as simple as making one big precedence table (that is, until Parsley 3). We have to account for the fact that the grammar-rule
`<expr-3>` contains non-associative operators. This means that we'll have two precedence tables: one of them anchored at `<expr>` down to `<expr-3>`, and the second from `<expr-4>` down to `<expr-10>`. While `<expr-10>` can be considered to have operators in it, they too do not fit with any associativity in Haskell. Without further ado, let's get going:

```scala
object parser {
    import parsley.expr.{precedence, GOps, InfixL, InfixR, Prefix, Levels}
    ...

    // remember precedence works inside out! Tightest first
    private lazy val `<expr>`: Parsley[Expr] =
        precedence(`<expr-3>`,
                   GOps(InfixR)(And <# "&&") +:
                   GOps(InfixR)(Or <# "||") +:
                   GOps(InfixL)(WeakApp <# "$") +:
                   Levels.empty[Expr])
    private lazy val `<expr-3>` = (Less(`<expr-4>` <* "<", `<expr-4>`)
                               <\> LessEqual(`<expr-4>` <* "<=", `<expr-4>`)
                               <\> Greater(`<expr-4>` <* ">", `<expr-4>`)
                               <\> GreaterEqual(`<expr-4>` <* ">=", `<expr-4>`)
                               <\> Equal(`<expr-4>` <* "==", `<expr-4>`)
                               <\> NotEqual(`<expr-4>` <* "/=", `<expr-4>`)
                               <\> `<expr-4>`)
    private val `<expr-4>` =
        precedence(`<expr-10>`,
                   GOps(InfixR)(Comp <# ".") +:
                   GOps(InfixR)(Exp <# "^") +:
                   GOps(InfixL)(Mul <# "*", Div <# "/") +:
                   GOps[Expr7, Expr6](Prefix)(Negate <# "-") +:
                   GOps(InfixL)(Add <# "+", Sub <# "-") +:
                   GOps(InfixR)(Cons <# ":", Append <# "++") +:
                   Levels.empty[Expr4])
```

Here we can see a whole bunch of interesting things! Firstly, up to this point we've been used to
seeing `Ops` in our precedence, where here we are using `GOps` and the `Levels` list. This is
important, because our AST is far more strongly typed. If we made each layer of the tree the same
`(Expr, Expr) => Expr` shape, then we could use `Ops` as we've been used to in other pages.
However, sine I opted to make a more strongly typed tree using subtyping, we have to use the more
complex and general `GOps` precedence architecture. This has some really nice consequences:

1) if, say, I removed `GOps(InfixR)(Exp <# "^")` from the list, it would no longer compile
2) if, say, I accidentally said `GOps(InfixL)(Exp <# "^")`, then it would no longer compile
3) if, say, I reordered the lines in the list, then it would no longer compile
4) by using subtyping, we don't need to provide any explicit wrapper constructors, Scala will
   automatically deduce that _upcasting_ is all that needs to be done. In other words, Scala can
   find an answer for an implicit of type `A => B` whenever `A <: B`.

You'll no doubt notice that the `Negate` part of the precedence table has been given a specific
type ascription of `Expr7` to `Expr6`. This is because `Prefix.GOp[A, B] = B => B`, so the
compiler is unaware of what the `A` should be: in this case the next layer down `Expr7`. This is,
again, ok, because `Expr7 <: Expr6`, so Scala can convert any `Expr7`s into an `Expr6` so that it
fits in the `Negate` operator. Future versions of Parsley may introduce an `SOps[A, B >: A]` (for
`Subtyped-Ops`) that will remove the need for this, serving as a slightly more specific `GOps`
form.

One wart here is the _massive_ amount of backtracking needed to deal with `<expr-3>`. If there are
no operators at all, then it takes ***six*** passes over the `<expr-4>` before it finally returns.
This is completely unacceptable, and we will revisit it later: this is going to require a change
to the builders as well as the parser itself. Next up is the remaining three rules: `<expr-10>`,
`<alt>`, and `<func-app>`.

```scala
object parser {
    ...
    private val `<clause>`: Parsley[Clause] = ???
    private val `<pattern>`: Parsley[Pattern] = ???
    ...

    private val `<expr-10>` = (Lam("\\" *> some(`<pattern>`), "->" *> `<expr>`)
                           <|> Let("let" *> `<clause>`, "in" *> `<expr>`)
                           <|> If("if" *> `<expr>`, "then" *> `<expr>`, "else" *> `<expr>`)
                           <|> Case("case" *> `<expr>`, "of" *> "{" *> sepBy1(`<alt>`, ";" <|> NEWLINE) <* "}")
                           <|> `<func-app>`)
    private val `<alt>` = Alt(`<pattern>`, "->" *> `<expr>`)
    private val `<func-app>` = `<term>`.reduceLeft(StrongApp)

    ...
}
```

This section of the parser is much more straightforward: we are using the regular shape of the grammar in conjunction with our builders. Notice here we are explicitly making use of `NEWLINE`, so that we can make multi-line `case` statements. This is ok because we have explicit curly braces to delimit the start and end of the `case`. Note here that the `"\\"` is just parsing a `\`, but the backslash much be escaped to fit within the Scala string! The `<func-app>` rule is interesting, because it is the same as ```some(`<term>`).map(_.reduceLeft(StrongApp)```, but is more efficient, not having to have to construct an intermediate list. It's always a good idea to

 Now we have tackled everything from `<expr>` down, we are now in a position to deal with `<clause>` and its sub grammars.

### Clauses
These set of parsers are similar to what we saw with `<term>`. There are going to be elements of ambiguity in the grammar that need to be resolved with `attempt`, specifically those involving parentheses. But other than that there isn't anything really new here.

```scala
object parser {
    ...

    private val `<clause>`: Parsley[Nothing] = ???
    private val `<pattern>`: Parsley[Nothing] = ???
    private val `<pat-tuple>`: Parsley[Nothing] = ???
    private val `<pat-list>`: Parsley[Nothing] = ???
    private val `<guard>` =

    ...
}
```

### Types

```scala
object parser {
    ...

    private val `<type>`: Parsley[Nothing] = ???
    private val `<type-app>`: Parsley[Nothing] = ???
    private val `<type-atom>`: Parsley[Nothing] = ???
    private val `<type-con>`: Parsley[Nothing] = ???

    ...
}
```

### Declarations and Data

```scala
object parser {
    ...

    val `<program>`: Parsley[Nothing] = ???

    private val `<data>`: Parsley[Nothing] = ???
    private val `<constructors>`: Parsley[Nothing] = ???
    private val `<constructor>`: Parsley[Nothing] = ???

    private val `<declaration>`: Parsley[Nothing] = ???

    ...
}
```

## Optimising the Parser
### Fixing the Backtracking with Tuples
<!--

```scala
object ast {
    ...
    /*
    object ParensVal {
        def apply(x: =>Parsley[Expr]): Parsley[ParensVal] = x.map(ParensVal(_))
    }
    object TupleLit {
        def apply(xs: =>Parsley[List[Expr]]): Parsley[TupleLit] = xs.map(TupleLit(_))
    }*/
    object TupleOrParens {
        def apply(xs: =>Parsley[List[Expr]]): Parsley[Term] = xs.map {
            case List(x) => ParensVal(x)
            case xs => TupleLit(xs)
        }
    }
}
```

Now, using this new builder, we can handle both cases together and not have to worry about it.
This is another advantage of using the builders: the logic needed to chose between them here, or
indeed any logic that pertains to validating a structure post-parse, can be performed away from
the main parsing logic.

-->
### Fixing the Backtracking in `<expr-3>`

## Concluding Thoughts