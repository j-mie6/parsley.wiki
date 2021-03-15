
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
prefer to avoid for now. With that being said, here's the grammar. `<con-id>`, `<var-id>` and
`<literal>` are left out, but are pretty self explanatory. I wouldn't recommend spending too
much time looking at the grammar, and instead we'll get started with the fairly easy task of
lexing.

```ebnf
<program> ::= ((<data> | <declaration> | <clause>) NEWLINE)*

<data>         ::= 'data' <con-id> <var-id>* '=' <constructors>
<constructors> ::= <constructor> ['|' <constructors>]
<constructor>  ::= <con-id> <type>*

<declaration> ::= <var-id> '::' <type>

<clause>    ::= <var-id> <pattern>* [<guard>] '=' <expr>
<pattern>   ::= <var-id> | <con-id>
              | '(' <con-id> <arg>* ')'
              | <literal>
              | <pat-list>
              | <pat-tuple>
              | '_'
<pat-tuple> ::= '(' <pattern> [',' <pattern>]* ')'
<pat-list>  ::= '(' [<pattern> ':']+ (<pat-list> | <var-id>) ')'
              | '[' <pattern>* ']'
<guard>     ::= '|' <expr>

<type>      ::= <type-app> ['->' <type>]
<type-app>  ::= <type-atom>*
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
<expr-10> ::= '\' <pattern>+ '->' <expr>
            | 'let' <clause> 'in' <expr>
            | 'if' <expr> 'then' <expr> 'else' <expr>
            | 'case' <expr> 'of' '{' <alt> [(';'|NEWLINE) <alt>]* '}'
            | <func-app>
<alt> ::= <pattern> '->' <expr>
<func-app> ::= <term>+
<term> ::= <var-id> | <con-id> | '()' | '[]' | '(' ','+ ')'
         | '(' <expr> ')'
         | '(' <expr> (',' <expr>)+) ')'
         | '[' <expr> (',' <expr>)+) ']'
         | <literal>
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
    val `<con-id>` = idMaker(upper)
    val `<var-id>` = idMaker(lower).filterOut {
        case k if haskell.keywords(k) => s"keyword $k cannot be used as an identifier"
    }
    val `<integer>` = lexer.natural
    val `<float>` = lexer.float
    val `<int-or-float>` = lexer.naturalOrFloat
    val `<string>` = lexer.stringLiteral
    val `<char>` = lexer.charLiteral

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
lowercase case only, all Haskell keywords are lowercase). Notice that, in Scala, anything goes
between backticks! For this parser, I'll go with this notation to make it match a little more
closely with the grammar itself (and for variety): it's up to you whether or not you like this
notation. One thing that's nice about it is that it clearly distinguishes between our
combinators and the grammar rules themselves. I've exposed `<int-or-float>` to our interface here, since it prevents any backtracking required by `<integer> | <float>`. Also seen here, is the `NEWLINE` token, which we will use in the parser to deliberate delimit newlines, but still ensure it consumes whitespace!

## The AST + Builder Pattern
Now it's time to build the AST for our Haskell Parser to return. Since we'll be using the Builder pattern anyway, I get a choice about whether or not I want position tracking for each node in the tree. Just to keep the AST looking simple, I'll not track anything. Of course, if I did change my mind, I could do it here in each individual builder. More interesting will be what builder shapes I pick for each of the AST nodes.

## Parsing