JBurg3 generates [BURS](https://en.wikipedia.org/wiki/BURS) bottom-up parsers to parse and translate tree-structured data. These parsers' grammars share many characteristics with the LR family of bottom-up parsers.

## Example
A simple grammar that matches (arbitrarily nested) subtrees of the form `Int = Add(Int,Int)` and terminal `intLiteral` nodes:

    <Grammar reducerClass="Calculator" nodeClass="Node" nonterminalClass="Nonterminal">
        <Semantics>
            <Nonterminal nonterminal="Int" class="java.lang.Integer"/>
        </Semantics>

        <Pattern nonterminal="Int" nodeType="IntLiteral">
            <postCallback name="intLiteral"/>
        </Pattern>

        <Pattern nonterminal="Int" nodeType="Add">
            <child nonterminal="Int"/>
            <child nonterminal="Int"/>
            <postCallback name="add"/>
        </Pattern>
    </Grammar>

## `<Pattern>` Matching
Every node in the tree matches a `<Pattern>` element (or the parse fails).

### Pattern Element Syntax

    <Pattern nonterminal="PatternNonterminal" nodeType="NodeType" variadic="true|false">
        <!-- May be 0-many of these -->
        <child nonterminal="ChildNonterminal"/>
        <!-- Optional -->
        <postCallback name="callbackRoutineForPattern"/>
        <!-- Optional, and used in specialized circumstances -->
        <preCallback name="preCallbackRoutineForPattern"/>
    </Pattern>

* `nonterminal` attribute: required. Every pattern match produces a nonterminal; unlike LR parsers, nonterminals in BURS parsers are language elements in their own right, and map to host language types in the `<Semantics>` section.
* `nodeType` attribute: required. A pattern matches a node type (produced via the matched node's `getNodeType()` method.
* `variadic` attribute: optional (default `false`). When true, the final `<child>` element in the pattern may appear 1 or more times.
* `<child>` sub-element(s): If the node has children, each child is represented by a `<child>` sub-element. The pattern match succeeds if each child can produce its corresponding `nonterminal`.
* `<postCallback>` sub-element: optional. The specified visitor routine is called to translate the input node into the desired output.
** The signature of the routine to be called is: `ntPatternType postCallbackRoutineName(<node-ref> node, ntChildNType...)` where ntPatternType is the host language type the `<Pattern>` element's `nonterminal` attribute maps to, and `ntChildNType` is the host language type the pattern's _N_th child maps to. The `postCallback` routine is called after all the node's children have been translated, and the corresponding actual parameters to the routine hold the translated values. 
** If the pattern is variadic, the final formal parameter is the conventional host routine type to hold a sequence of values, e.g., `List<ntChildNType>` in Java or `std::vector<ntChildType>` in C++.
* `preCallback` sub-element: optional. The specified visitor routine is called before the node's children are translated. This allows a node to do some "setup," e.g., push a namespace.

### Pattern Example
This pattern comes from the self-test `jburg3/test/grammar_driven/grammars/Addition.xml`. It matches an `Add` node that has two `Int` children, and produces an `Int` result.

    <Pattern nonterminal="Int" nodeType="Add">
        <child nonterminal="Int"/>
        <child nonterminal="Int"/>
        <postCallback name="add"/>
    </Pattern>

The self-test visitor, `Calculator`, has a corresponding routine `Integer add(Integer x, Integer y)` that returns `x+y`.

## Closure Elements
A `<Closure>` element performs nonterminal-to-nonterminal translation.

### Closure Syntax

    <Closure nonterminal="resultNonterminal" sourceNonterminal="antecedentNonterminal">
    <!-- Optional and often omitted -->
    <postCallback name="closureCallbackName"/>
    </Closure>

* `nonterminal` attribute: required. The nonterminal produced by this `Closure`.
* `sourceNonterminal` attribute: required. A nonterminal that was produced by pattern-matching a node, or by another `Closure`.
* `postCallback` sub-element: optional. A translation routine to convert the value represented by `sourceNonterminal` into the result `nonterminal` type.

The formal description of the `sourceNonterminal` attribute implies that `Closure`s form chains back to a successful `Pattern` match. For this reason, closures are sometimes called _Chain Rules_.

### Closure Example

To convert an Integer to a String, using the visitor's `String objectToString(Node n, Object source)` method:

    <Closure nonterminal="String" sourceNonterminal="Int">
        <postCallback name="objectToString">
    </Closure>

A `Closure` with no postCallback must have its `nonterminal` and `sourceNonterminal` values mapped to host types that are assignment-compatible (or are simply the same type). For example,

    <Closure nonterminal="Object" sourceNonterminal="String"/>
    <Closure nonterminal="Object" sourceNonterminal="Int"

## `<Semantics>` Section

The `<Semantics>` section specifies the mappings from nonterminals to host language types. For example, 

    <Semantics>
        <Nonterminal nonterminal="Int" class="java.lang.Integer"/>
        <Nonterminal nonterminal="String" class="java.lang.String"/>
    </Semantics>

## `<Grammar>` Header

The grammar begins with a `<Grammar>` element, which specifies the host language type of the `nodeType` and `nonterminal` elements.
