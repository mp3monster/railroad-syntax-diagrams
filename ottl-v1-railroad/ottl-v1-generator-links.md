# OTTL v1 — Railroad diagram URLs and DSL

Baseline: Collector Contrib v0.164.0. Each production includes two links to the hosted railroad-diagrams generator: JavaScript mode and native indentation-based (Bikeshed) DSL mode. Copy any complete DSL block (including the Diagram: line) into the online generator with Bikeshed DSL selected. The nonterminal references are labels, not links to local SVG files.

[Open consolidated diagram (JavaScript) — all 38 productions](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Choice%280%2C%0A%20%20Group%28Sequence%28NonTerminal%28%22editor%22%29%2C%20Optional%28Sequence%28Terminal%28%22where%22%29%2C%20NonTerminal%28%22boolean-expression%22%29%29%2C%20%22skip%22%29%29%2C%20%22statement%22%29%2C%0A%20%20Group%28NonTerminal%28%22boolean-expression%22%29%2C%20%22condition%22%29%2C%0A%20%20Group%28Sequence%28NonTerminal%28%22editor-name%22%29%2C%20Terminal%28%22%28%22%29%2C%20Optional%28NonTerminal%28%22argument-list%22%29%2C%20%22skip%22%29%2C%20Terminal%28%22%29%22%29%29%2C%20%22editor%22%29%2C%0A%20%20Group%28Sequence%28NonTerminal%28%22converter-name%22%29%2C%20Terminal%28%22%28%22%29%2C%20Optional%28NonTerminal%28%22argument-list%22%29%2C%20%22skip%22%29%2C%20Terminal%28%22%29%22%29%2C%20ZeroOrMore%28NonTerminal%28%22index%22%29%2C%20null%2C%20%22skip%22%29%29%2C%20%22converter%22%29%2C%0A%20%20Group%28OneOrMore%28NonTerminal%28%22argument%22%29%2C%20Terminal%28%22%2C%22%29%29%2C%20%22argument-list%22%29%2C%0A%20%20Group%28Sequence%28Optional%28Sequence%28NonTerminal%28%22argument-name%22%29%2C%20Terminal%28%22%3D%22%29%29%2C%20%22skip%22%29%2C%20Choice%280%2C%20NonTerminal%28%22value%22%29%2C%20NonTerminal%28%22function-reference%22%29%29%29%2C%20%22argument%22%29%2C%0A%20%20Group%28NonTerminal%28%22converter-name%22%29%2C%20%22function-reference%22%29%2C%0A%20%20Group%28Choice%280%2C%20NonTerminal%28%22literal%22%29%2C%20NonTerminal%28%22path%22%29%2C%20NonTerminal%28%22converter%22%29%2C%20NonTerminal%28%22enum%22%29%2C%20NonTerminal%28%22list%22%29%2C%20NonTerminal%28%22map%22%29%2C%20NonTerminal%28%22math-expression%22%29%29%2C%20%22value%22%29%2C%0A%20%20Group%28OneOrMore%28NonTerminal%28%22field%22%29%2C%20Terminal%28%22.%22%29%29%2C%20%22path%22%29%2C%0A%20%20Group%28Sequence%28NonTerminal%28%22lowercase-identifier%22%29%2C%20ZeroOrMore%28NonTerminal%28%22index%22%29%2C%20null%2C%20%22skip%22%29%29%2C%20%22field%22%29%2C%0A%20%20Group%28Sequence%28Terminal%28%22%5B%22%29%2C%20Choice%280%2C%20NonTerminal%28%22string%22%29%2C%20NonTerminal%28%22math-expression%22%29%29%2C%20Terminal%28%22%5D%22%29%29%2C%20%22index%22%29%2C%0A%20%20Group%28Sequence%28Terminal%28%22%5B%22%29%2C%20Optional%28OneOrMore%28NonTerminal%28%22value%22%29%2C%20Terminal%28%22%2C%22%29%29%2C%20%22skip%22%29%2C%20Terminal%28%22%5D%22%29%29%2C%20%22list%22%29%2C%0A%20%20Group%28Sequence%28Terminal%28%22%7B%22%29%2C%20ZeroOrMore%28Sequence%28NonTerminal%28%22map-entry%22%29%2C%20Optional%28Terminal%28%22%2C%22%29%2C%20%22skip%22%29%29%2C%20null%2C%20%22skip%22%29%2C%20Terminal%28%22%7D%22%29%29%2C%20%22map%22%29%2C%0A%20%20Group%28Sequence%28NonTerminal%28%22string%22%29%2C%20Terminal%28%22%3A%22%29%2C%20NonTerminal%28%22value%22%29%29%2C%20%22map-entry%22%29%2C%0A%20%20Group%28Choice%280%2C%20NonTerminal%28%22string%22%29%2C%20NonTerminal%28%22number%22%29%2C%20NonTerminal%28%22boolean-literal%22%29%2C%20Terminal%28%22nil%22%29%2C%20NonTerminal%28%22bytes%22%29%29%2C%20%22literal%22%29%2C%0A%20%20Group%28OneOrMore%28NonTerminal%28%22and-term%22%29%2C%20Terminal%28%22or%22%29%29%2C%20%22boolean-expression%22%29%2C%0A%20%20Group%28OneOrMore%28NonTerminal%28%22boolean-value%22%29%2C%20Terminal%28%22and%22%29%29%2C%20%22and-term%22%29%2C%0A%20%20Group%28Sequence%28Optional%28Terminal%28%22not%22%29%2C%20%22skip%22%29%2C%20Choice%280%2C%20NonTerminal%28%22comparison%22%29%2C%20NonTerminal%28%22boolean-literal%22%29%2C%20NonTerminal%28%22converter%22%29%2C%20Sequence%28Terminal%28%22%28%22%29%2C%20NonTerminal%28%22boolean-expression%22%29%2C%20Terminal%28%22%29%22%29%29%29%29%2C%20%22boolean-value%22%29%2C%0A%20%20Group%28Sequence%28NonTerminal%28%22value%22%29%2C%20NonTerminal%28%22comparison-operator%22%29%2C%20NonTerminal%28%22value%22%29%29%2C%20%22comparison%22%29%2C%0A%20%20Group%28Choice%280%2C%20Terminal%28%22%3D%3D%22%29%2C%20Terminal%28%22%21%3D%22%29%2C%20Terminal%28%22%3C%22%29%2C%20Terminal%28%22%3C%3D%22%29%2C%20Terminal%28%22%3E%22%29%2C%20Terminal%28%22%3E%3D%22%29%29%2C%20%22comparison-operator%22%29%2C%0A%20%20Group%28OneOrMore%28NonTerminal%28%22multiplicative-term%22%29%2C%20NonTerminal%28%22add-sub-operator%22%29%29%2C%20%22math-expression%22%29%2C%0A%20%20Group%28OneOrMore%28NonTerminal%28%22math-value%22%29%2C%20NonTerminal%28%22mul-div-operator%22%29%29%2C%20%22multiplicative-term%22%29%2C%0A%20%20Group%28Sequence%28Optional%28NonTerminal%28%22add-sub-operator%22%29%2C%20%22skip%22%29%2C%20Choice%280%2C%20NonTerminal%28%22math-atom%22%29%2C%20Sequence%28Terminal%28%22%28%22%29%2C%20NonTerminal%28%22math-expression%22%29%2C%20Terminal%28%22%29%22%29%29%29%29%2C%20%22math-value%22%29%2C%0A%20%20Group%28Choice%280%2C%20NonTerminal%28%22unsigned-number%22%29%2C%20NonTerminal%28%22path%22%29%2C%20NonTerminal%28%22converter%22%29%29%2C%20%22math-atom%22%29%2C%0A%20%20Group%28Choice%280%2C%20Terminal%28%22%2B%22%29%2C%20Terminal%28%22-%22%29%29%2C%20%22add-sub-operator%22%29%2C%0A%20%20Group%28Choice%280%2C%20Terminal%28%22%2A%22%29%2C%20Terminal%28%22%2F%22%29%29%2C%20%22mul-div-operator%22%29%2C%0A%20%20Group%28Sequence%28Optional%28NonTerminal%28%22add-sub-operator%22%29%2C%20%22skip%22%29%2C%20NonTerminal%28%22unsigned-number%22%29%29%2C%20%22number%22%29%2C%0A%20%20Group%28Choice%280%2C%20NonTerminal%28%22integer%22%29%2C%20NonTerminal%28%22float%22%29%29%2C%20%22unsigned-number%22%29%2C%0A%20%20Group%28Choice%280%2C%20Terminal%28%22true%22%29%2C%20Terminal%28%22false%22%29%29%2C%20%22boolean-literal%22%29%2C%0A%20%20Group%28NonTerminal%28%22%5Ba-z%5D%5Ba-zA-Z0-9_%5D%2A%22%29%2C%20%22editor-name%22%29%2C%0A%20%20Group%28NonTerminal%28%22%5BA-Z%5D%5Ba-zA-Z0-9_%5D%2A%22%29%2C%20%22converter-name%22%29%2C%0A%20%20Group%28NonTerminal%28%22%5Ba-z%5D%5Ba-zA-Z0-9_%5D%2A%22%29%2C%20%22argument-name%22%29%2C%0A%20%20Group%28NonTerminal%28%22%5Ba-z%5D%5Ba-z0-9_%5D%2A%22%29%2C%20%22lowercase-identifier%22%29%2C%0A%20%20Group%28NonTerminal%28%22%5BA-Z%5D%5BA-Z0-9_%5D%2A%22%29%2C%20%22enum%22%29%2C%0A%20%20Group%28NonTerminal%28%22%5B0-9%5D%2B%22%29%2C%20%22integer%22%29%2C%0A%20%20Group%28NonTerminal%28%22%28%5B0-9%5D%2B%5C%5C.%5B0-9%5D%2A%7C%5C%5C.%5B0-9%5D%2B%29%28%5BeE%5D%5B%2B-%5D%3F%5B0-9%5D%2B%29%3F%22%29%2C%20%22float%22%29%2C%0A%20%20Group%28NonTerminal%28%22%5C%22%28%5C%5C%5C%5C.%7C%5B%5E%5C%5C%5C%5C%5C%22%5D%29%2A%5C%22%22%29%2C%20%22string%22%29%2C%0A%20%20Group%28NonTerminal%28%220x%28%5Ba-fA-F0-9%5D%7B2%7D%29%2B%22%29%2C%20%22bytes%22%29%0A%29%29)

[Open consolidated diagram (DSL)](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Or%3A%200%0A%20%20%20%20Group%3A%20statement%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20N%3A%20editor%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20where%0A%20%20%20%20%20%20%20%20%20%20%20%20N%3A%20boolean-expression%0A%20%20%20%20Group%3A%20condition%0A%20%20%20%20%20%20N%3A%20boolean-expression%0A%20%20%20%20Group%3A%20editor%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20N%3A%20editor-name%0A%20%20%20%20%20%20%20%20T%3A%20%28%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20N%3A%20argument-list%0A%20%20%20%20%20%20%20%20T%3A%20%29%0A%20%20%20%20Group%3A%20converter%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20N%3A%20converter-name%0A%20%20%20%20%20%20%20%20T%3A%20%28%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20N%3A%20argument-list%0A%20%20%20%20%20%20%20%20T%3A%20%29%0A%20%20%20%20%20%20%20%20Star%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20N%3A%20index%0A%20%20%20%20Group%3A%20argument-list%0A%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20N%3A%20argument%0A%20%20%20%20%20%20%20%20T%3A%20%2C%0A%20%20%20%20Group%3A%20argument%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20N%3A%20argument-name%0A%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20%3D%0A%20%20%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20%20%20N%3A%20value%0A%20%20%20%20%20%20%20%20%20%20N%3A%20function-reference%0A%20%20%20%20Group%3A%20function-reference%0A%20%20%20%20%20%20N%3A%20converter-name%0A%20%20%20%20Group%3A%20value%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20N%3A%20literal%0A%20%20%20%20%20%20%20%20N%3A%20path%0A%20%20%20%20%20%20%20%20N%3A%20converter%0A%20%20%20%20%20%20%20%20N%3A%20enum%0A%20%20%20%20%20%20%20%20N%3A%20list%0A%20%20%20%20%20%20%20%20N%3A%20map%0A%20%20%20%20%20%20%20%20N%3A%20math-expression%0A%20%20%20%20Group%3A%20path%0A%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20N%3A%20field%0A%20%20%20%20%20%20%20%20T%3A%20.%0A%20%20%20%20Group%3A%20field%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20N%3A%20lowercase-identifier%0A%20%20%20%20%20%20%20%20Star%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20N%3A%20index%0A%20%20%20%20Group%3A%20index%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20T%3A%20%5B%0A%20%20%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20%20%20N%3A%20string%0A%20%20%20%20%20%20%20%20%20%20N%3A%20math-expression%0A%20%20%20%20%20%20%20%20T%3A%20%5D%0A%20%20%20%20Group%3A%20list%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20T%3A%20%5B%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20N%3A%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20%2C%0A%20%20%20%20%20%20%20%20T%3A%20%5D%0A%20%20%20%20Group%3A%20map%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20T%3A%20%7B%0A%20%20%20%20%20%20%20%20Star%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20N%3A%20map-entry%0A%20%20%20%20%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20%2C%0A%20%20%20%20%20%20%20%20T%3A%20%7D%0A%20%20%20%20Group%3A%20map-entry%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20N%3A%20string%0A%20%20%20%20%20%20%20%20T%3A%20%3A%0A%20%20%20%20%20%20%20%20N%3A%20value%0A%20%20%20%20Group%3A%20literal%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20N%3A%20string%0A%20%20%20%20%20%20%20%20N%3A%20number%0A%20%20%20%20%20%20%20%20N%3A%20boolean-literal%0A%20%20%20%20%20%20%20%20T%3A%20nil%0A%20%20%20%20%20%20%20%20N%3A%20bytes%0A%20%20%20%20Group%3A%20boolean-expression%0A%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20N%3A%20and-term%0A%20%20%20%20%20%20%20%20T%3A%20or%0A%20%20%20%20Group%3A%20and-term%0A%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20N%3A%20boolean-value%0A%20%20%20%20%20%20%20%20T%3A%20and%0A%20%20%20%20Group%3A%20boolean-value%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20T%3A%20not%0A%20%20%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20%20%20N%3A%20comparison%0A%20%20%20%20%20%20%20%20%20%20N%3A%20boolean-literal%0A%20%20%20%20%20%20%20%20%20%20N%3A%20converter%0A%20%20%20%20%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20%28%0A%20%20%20%20%20%20%20%20%20%20%20%20N%3A%20boolean-expression%0A%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20%29%0A%20%20%20%20Group%3A%20comparison%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20N%3A%20value%0A%20%20%20%20%20%20%20%20N%3A%20comparison-operator%0A%20%20%20%20%20%20%20%20N%3A%20value%0A%20%20%20%20Group%3A%20comparison-operator%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20T%3A%20%3D%3D%0A%20%20%20%20%20%20%20%20T%3A%20%21%3D%0A%20%20%20%20%20%20%20%20T%3A%20%3C%0A%20%20%20%20%20%20%20%20T%3A%20%3C%3D%0A%20%20%20%20%20%20%20%20T%3A%20%3E%0A%20%20%20%20%20%20%20%20T%3A%20%3E%3D%0A%20%20%20%20Group%3A%20math-expression%0A%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20N%3A%20multiplicative-term%0A%20%20%20%20%20%20%20%20N%3A%20add-sub-operator%0A%20%20%20%20Group%3A%20multiplicative-term%0A%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20N%3A%20math-value%0A%20%20%20%20%20%20%20%20N%3A%20mul-div-operator%0A%20%20%20%20Group%3A%20math-value%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20N%3A%20add-sub-operator%0A%20%20%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20%20%20N%3A%20math-atom%0A%20%20%20%20%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20%28%0A%20%20%20%20%20%20%20%20%20%20%20%20N%3A%20math-expression%0A%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20%29%0A%20%20%20%20Group%3A%20math-atom%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20N%3A%20unsigned-number%0A%20%20%20%20%20%20%20%20N%3A%20path%0A%20%20%20%20%20%20%20%20N%3A%20converter%0A%20%20%20%20Group%3A%20add-sub-operator%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20T%3A%20%2B%0A%20%20%20%20%20%20%20%20T%3A%20-%0A%20%20%20%20Group%3A%20mul-div-operator%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20T%3A%20%2A%0A%20%20%20%20%20%20%20%20T%3A%20%2F%0A%20%20%20%20Group%3A%20number%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20N%3A%20add-sub-operator%0A%20%20%20%20%20%20%20%20N%3A%20unsigned-number%0A%20%20%20%20Group%3A%20unsigned-number%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20N%3A%20integer%0A%20%20%20%20%20%20%20%20N%3A%20float%0A%20%20%20%20Group%3A%20boolean-literal%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20T%3A%20true%0A%20%20%20%20%20%20%20%20T%3A%20false%0A%20%20%20%20Group%3A%20editor-name%0A%20%20%20%20%20%20N%3A%20%5Ba-z%5D%5Ba-zA-Z0-9_%5D%2A%0A%20%20%20%20Group%3A%20converter-name%0A%20%20%20%20%20%20N%3A%20%5BA-Z%5D%5Ba-zA-Z0-9_%5D%2A%0A%20%20%20%20Group%3A%20argument-name%0A%20%20%20%20%20%20N%3A%20%5Ba-z%5D%5Ba-zA-Z0-9_%5D%2A%0A%20%20%20%20Group%3A%20lowercase-identifier%0A%20%20%20%20%20%20N%3A%20%5Ba-z%5D%5Ba-z0-9_%5D%2A%0A%20%20%20%20Group%3A%20enum%0A%20%20%20%20%20%20N%3A%20%5BA-Z%5D%5BA-Z0-9_%5D%2A%0A%20%20%20%20Group%3A%20integer%0A%20%20%20%20%20%20N%3A%20%5B0-9%5D%2B%0A%20%20%20%20Group%3A%20float%0A%20%20%20%20%20%20N%3A%20%28%5B0-9%5D%2B%5C.%5B0-9%5D%2A%7C%5C.%5B0-9%5D%2B%29%28%5BeE%5D%5B%2B-%5D%3F%5B0-9%5D%2B%29%3F%0A%20%20%20%20Group%3A%20string%0A%20%20%20%20%20%20N%3A%20%22%28%5C%5C.%7C%5B%5E%5C%5C%22%5D%29%2A%22%0A%20%20%20%20Group%3A%20bytes%0A%20%20%20%20%20%20N%3A%200x%28%5Ba-fA-F0-9%5D%7B2%7D%29%2B)

The consolidated diagram is a catalogue of independent named productions, not an additional OTTL start rule. Start with statement or condition. Recursive references remain nonterminal boxes, and only stable baseline syntax is covered.

## Statements and functions

### statement

One editor; the optional condition guards its execution. A converter alone is not a statement.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Sequence%28NonTerminal%28%22editor%22%29%2C%20Optional%28Sequence%28Terminal%28%22where%22%29%2C%20NonTerminal%28%22boolean-expression%22%29%29%2C%20%22skip%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Seq%3A%0A%20%20%20%20N%3A%20editor%0A%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20T%3A%20where%0A%20%20%20%20%20%20%20%20N%3A%20boolean-expression)

```text
Diagram:
  Seq:
    N: editor
    Opt: skip
      Seq:
        T: where
        N: boolean-expression
```

### condition

A standalone boolean expression, without the where keyword.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28NonTerminal%28%22boolean-expression%22%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20N%3A%20boolean-expression)

```text
Diagram:
  N: boolean-expression
```

### editor

Names begin lowercase. Function-specific signatures constrain arguments. Editors cannot be indexed.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Sequence%28NonTerminal%28%22editor-name%22%29%2C%20Terminal%28%22%28%22%29%2C%20Optional%28NonTerminal%28%22argument-list%22%29%2C%20%22skip%22%29%2C%20Terminal%28%22%29%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Seq%3A%0A%20%20%20%20N%3A%20editor-name%0A%20%20%20%20T%3A%20%28%0A%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20N%3A%20argument-list%0A%20%20%20%20T%3A%20%29)

```text
Diagram:
  Seq:
    N: editor-name
    T: (
    Opt: skip
      N: argument-list
    T: )
```

### converter

Names begin uppercase. Optional result indices must match the actual return type.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Sequence%28NonTerminal%28%22converter-name%22%29%2C%20Terminal%28%22%28%22%29%2C%20Optional%28NonTerminal%28%22argument-list%22%29%2C%20%22skip%22%29%2C%20Terminal%28%22%29%22%29%2C%20ZeroOrMore%28NonTerminal%28%22index%22%29%2C%20null%2C%20%22skip%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Seq%3A%0A%20%20%20%20N%3A%20converter-name%0A%20%20%20%20T%3A%20%28%0A%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20N%3A%20argument-list%0A%20%20%20%20T%3A%20%29%0A%20%20%20%20Star%3A%20skip%0A%20%20%20%20%20%20N%3A%20index)

```text
Diagram:
  Seq:
    N: converter-name
    T: (
    Opt: skip
      N: argument-list
    T: )
    Star: skip
      N: index
```

### argument-list

Positional arguments must precede named arguments. Required arguments, names, and types depend on the registered function.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28OneOrMore%28NonTerminal%28%22argument%22%29%2C%20Terminal%28%22%2C%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Plus%3A%0A%20%20%20%20N%3A%20argument%0A%20%20%20%20T%3A%20%2C)

```text
Diagram:
  Plus:
    N: argument
    T: ,
```

### argument

Argument names are normally snake_case. A bare converter name may be a function reference when the parameter type permits it.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Sequence%28Optional%28Sequence%28NonTerminal%28%22argument-name%22%29%2C%20Terminal%28%22%3D%22%29%29%2C%20%22skip%22%29%2C%20Choice%280%2C%20NonTerminal%28%22value%22%29%2C%20NonTerminal%28%22function-reference%22%29%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Seq%3A%0A%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20N%3A%20argument-name%0A%20%20%20%20%20%20%20%20T%3A%20%3D%0A%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20N%3A%20value%0A%20%20%20%20%20%20N%3A%20function-reference)

```text
Diagram:
  Seq:
    Opt: skip
      Seq:
        N: argument-name
        T: =
    Or: 0
      N: value
      N: function-reference
```

### function-reference

Bare uppercase-initial name, accepted for compatible function parameters. All-uppercase names overlap enum tokens.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28NonTerminal%28%22converter-name%22%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20N%3A%20converter-name)

```text
Diagram:
  N: converter-name
```


## Values, paths and collections

### value

Alternatives intentionally overlap: arithmetic can contain a single atom, and a path, converter or number is also a value.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Choice%280%2C%20NonTerminal%28%22literal%22%29%2C%20NonTerminal%28%22path%22%29%2C%20NonTerminal%28%22converter%22%29%2C%20NonTerminal%28%22enum%22%29%2C%20NonTerminal%28%22list%22%29%2C%20NonTerminal%28%22map%22%29%2C%20NonTerminal%28%22math-expression%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Or%3A%200%0A%20%20%20%20N%3A%20literal%0A%20%20%20%20N%3A%20path%0A%20%20%20%20N%3A%20converter%0A%20%20%20%20N%3A%20enum%0A%20%20%20%20N%3A%20list%0A%20%20%20%20N%3A%20map%0A%20%20%20%20N%3A%20math-expression)

```text
Diagram:
  Or: 0
    N: literal
    N: path
    N: converter
    N: enum
    N: list
    N: map
    N: math-expression
```

### path

The first segment may select the telemetry context. The context implementation determines valid fields and traversal.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28OneOrMore%28NonTerminal%28%22field%22%29%2C%20Terminal%28%22.%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Plus%3A%0A%20%20%20%20N%3A%20field%0A%20%20%20%20T%3A%20.)

```text
Diagram:
  Plus:
    N: field
    T: .
```

### field

Zero or more indexes follow a lowercase field name.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Sequence%28NonTerminal%28%22lowercase-identifier%22%29%2C%20ZeroOrMore%28NonTerminal%28%22index%22%29%2C%20null%2C%20%22skip%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Seq%3A%0A%20%20%20%20N%3A%20lowercase-identifier%0A%20%20%20%20Star%3A%20skip%0A%20%20%20%20%20%20N%3A%20index)

```text
Diagram:
  Seq:
    N: lowercase-identifier
    Star: skip
      N: index
```

### index

A string key or a numeric/dynamic expression. Index expressions must resolve to an appropriate string or integer.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Sequence%28Terminal%28%22%5B%22%29%2C%20Choice%280%2C%20NonTerminal%28%22string%22%29%2C%20NonTerminal%28%22math-expression%22%29%29%2C%20Terminal%28%22%5D%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Seq%3A%0A%20%20%20%20T%3A%20%5B%0A%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20N%3A%20string%0A%20%20%20%20%20%20N%3A%20math-expression%0A%20%20%20%20T%3A%20%5D)

```text
Diagram:
  Seq:
    T: [
    Or: 0
      N: string
      N: math-expression
    T: ]
```

### list

Empty lists are allowed; no trailing comma. A literal list cannot be indexed directly.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Sequence%28Terminal%28%22%5B%22%29%2C%20Optional%28OneOrMore%28NonTerminal%28%22value%22%29%2C%20Terminal%28%22%2C%22%29%29%2C%20%22skip%22%29%2C%20Terminal%28%22%5D%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Seq%3A%0A%20%20%20%20T%3A%20%5B%0A%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20N%3A%20value%0A%20%20%20%20%20%20%20%20T%3A%20%2C%0A%20%20%20%20T%3A%20%5D)

```text
Diagram:
  Seq:
    T: [
    Opt: skip
      Plus:
        N: value
        T: ,
    T: ]
```

### map

String keys only at this release. The parser permits optional separators and a trailing comma; use commas between entries in authored configurations.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Sequence%28Terminal%28%22%7B%22%29%2C%20ZeroOrMore%28Sequence%28NonTerminal%28%22map-entry%22%29%2C%20Optional%28Terminal%28%22%2C%22%29%2C%20%22skip%22%29%29%2C%20null%2C%20%22skip%22%29%2C%20Terminal%28%22%7D%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Seq%3A%0A%20%20%20%20T%3A%20%7B%0A%20%20%20%20Star%3A%20skip%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20N%3A%20map-entry%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20T%3A%20%2C%0A%20%20%20%20T%3A%20%7D)

```text
Diagram:
  Seq:
    T: {
    Star: skip
      Seq:
        N: map-entry
        Opt: skip
          T: ,
    T: }
```

### map-entry

When writing an OTTL map inside YAML, quote the surrounding statement to avoid YAML interpreting the colon.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Sequence%28NonTerminal%28%22string%22%29%2C%20Terminal%28%22%3A%22%29%2C%20NonTerminal%28%22value%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Seq%3A%0A%20%20%20%20N%3A%20string%0A%20%20%20%20T%3A%20%3A%0A%20%20%20%20N%3A%20value)

```text
Diagram:
  Seq:
    N: string
    T: :
    N: value
```

### literal

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Choice%280%2C%20NonTerminal%28%22string%22%29%2C%20NonTerminal%28%22number%22%29%2C%20NonTerminal%28%22boolean-literal%22%29%2C%20Terminal%28%22nil%22%29%2C%20NonTerminal%28%22bytes%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Or%3A%200%0A%20%20%20%20N%3A%20string%0A%20%20%20%20N%3A%20number%0A%20%20%20%20N%3A%20boolean-literal%0A%20%20%20%20T%3A%20nil%0A%20%20%20%20N%3A%20bytes)

```text
Diagram:
  Or: 0
    N: string
    N: number
    N: boolean-literal
    T: nil
    N: bytes
```


## Boolean expressions

### boolean-expression

OR has lower precedence than AND.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28OneOrMore%28NonTerminal%28%22and-term%22%29%2C%20Terminal%28%22or%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Plus%3A%0A%20%20%20%20N%3A%20and-term%0A%20%20%20%20T%3A%20or)

```text
Diagram:
  Plus:
    N: and-term
    T: or
```

### and-term

AND binds more tightly than OR.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28OneOrMore%28NonTerminal%28%22boolean-value%22%29%2C%20Terminal%28%22and%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Plus%3A%0A%20%20%20%20N%3A%20boolean-value%0A%20%20%20%20T%3A%20and)

```text
Diagram:
  Plus:
    N: boolean-value
    T: and
```

### boolean-value

NOT binds most tightly. Parentheses override precedence. A standalone converter must return a boolean.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Sequence%28Optional%28Terminal%28%22not%22%29%2C%20%22skip%22%29%2C%20Choice%280%2C%20NonTerminal%28%22comparison%22%29%2C%20NonTerminal%28%22boolean-literal%22%29%2C%20NonTerminal%28%22converter%22%29%2C%20Sequence%28Terminal%28%22%28%22%29%2C%20NonTerminal%28%22boolean-expression%22%29%2C%20Terminal%28%22%29%22%29%29%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Seq%3A%0A%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20T%3A%20not%0A%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20N%3A%20comparison%0A%20%20%20%20%20%20N%3A%20boolean-literal%0A%20%20%20%20%20%20N%3A%20converter%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20T%3A%20%28%0A%20%20%20%20%20%20%20%20N%3A%20boolean-expression%0A%20%20%20%20%20%20%20%20T%3A%20%29)

```text
Diagram:
  Seq:
    Opt: skip
      T: not
    Or: 0
      N: comparison
      N: boolean-literal
      N: converter
      Seq:
        T: (
        N: boolean-expression
        T: )
```

### comparison

Operands must be comparable under OTTL's runtime type rules.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Sequence%28NonTerminal%28%22value%22%29%2C%20NonTerminal%28%22comparison-operator%22%29%2C%20NonTerminal%28%22value%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Seq%3A%0A%20%20%20%20N%3A%20value%0A%20%20%20%20N%3A%20comparison-operator%0A%20%20%20%20N%3A%20value)

```text
Diagram:
  Seq:
    N: value
    N: comparison-operator
    N: value
```

### comparison-operator

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Choice%280%2C%20Terminal%28%22%3D%3D%22%29%2C%20Terminal%28%22%21%3D%22%29%2C%20Terminal%28%22%3C%22%29%2C%20Terminal%28%22%3C%3D%22%29%2C%20Terminal%28%22%3E%22%29%2C%20Terminal%28%22%3E%3D%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Or%3A%200%0A%20%20%20%20T%3A%20%3D%3D%0A%20%20%20%20T%3A%20%21%3D%0A%20%20%20%20T%3A%20%3C%0A%20%20%20%20T%3A%20%3C%3D%0A%20%20%20%20T%3A%20%3E%0A%20%20%20%20T%3A%20%3E%3D)

```text
Diagram:
  Or: 0
    T: ==
    T: !=
    T: <
    T: <=
    T: >
    T: >=
```


## Mathematical expressions

### math-expression

Addition and subtraction have lower precedence than multiplication and division. Same-precedence operations associate left to right.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28OneOrMore%28NonTerminal%28%22multiplicative-term%22%29%2C%20NonTerminal%28%22add-sub-operator%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Plus%3A%0A%20%20%20%20N%3A%20multiplicative-term%0A%20%20%20%20N%3A%20add-sub-operator)

```text
Diagram:
  Plus:
    N: multiplicative-term
    N: add-sub-operator
```

### multiplicative-term

Multiplication and division bind more tightly than addition and subtraction.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28OneOrMore%28NonTerminal%28%22math-value%22%29%2C%20NonTerminal%28%22mul-div-operator%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Plus%3A%0A%20%20%20%20N%3A%20math-value%0A%20%20%20%20N%3A%20mul-div-operator)

```text
Diagram:
  Plus:
    N: math-value
    N: mul-div-operator
```

### math-value

Unary plus/minus may appear before an atom or a parenthesized arithmetic expression.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Sequence%28Optional%28NonTerminal%28%22add-sub-operator%22%29%2C%20%22skip%22%29%2C%20Choice%280%2C%20NonTerminal%28%22math-atom%22%29%2C%20Sequence%28Terminal%28%22%28%22%29%2C%20NonTerminal%28%22math-expression%22%29%2C%20Terminal%28%22%29%22%29%29%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Seq%3A%0A%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20N%3A%20add-sub-operator%0A%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20N%3A%20math-atom%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20T%3A%20%28%0A%20%20%20%20%20%20%20%20N%3A%20math-expression%0A%20%20%20%20%20%20%20%20T%3A%20%29)

```text
Diagram:
  Seq:
    Opt: skip
      N: add-sub-operator
    Or: 0
      N: math-atom
      Seq:
        T: (
        N: math-expression
        T: )
```

### math-atom

A path or converter used in arithmetic must resolve to a supported numeric, time or duration type.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Choice%280%2C%20NonTerminal%28%22unsigned-number%22%29%2C%20NonTerminal%28%22path%22%29%2C%20NonTerminal%28%22converter%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Or%3A%200%0A%20%20%20%20N%3A%20unsigned-number%0A%20%20%20%20N%3A%20path%0A%20%20%20%20N%3A%20converter)

```text
Diagram:
  Or: 0
    N: unsigned-number
    N: path
    N: converter
```

### add-sub-operator

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Choice%280%2C%20Terminal%28%22%2B%22%29%2C%20Terminal%28%22-%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Or%3A%200%0A%20%20%20%20T%3A%20%2B%0A%20%20%20%20T%3A%20-)

```text
Diagram:
  Or: 0
    T: +
    T: -
```

### mul-div-operator

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Choice%280%2C%20Terminal%28%22%2A%22%29%2C%20Terminal%28%22%2F%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Or%3A%200%0A%20%20%20%20T%3A%20%2A%0A%20%20%20%20T%3A%20%2F)

```text
Diagram:
  Or: 0
    T: *
    T: /
```


## Numbers, identifiers and lexical patterns

### number

The sign is a separate operator token, not part of the integer/float lexer token.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Sequence%28Optional%28NonTerminal%28%22add-sub-operator%22%29%2C%20%22skip%22%29%2C%20NonTerminal%28%22unsigned-number%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Seq%3A%0A%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20N%3A%20add-sub-operator%0A%20%20%20%20N%3A%20unsigned-number)

```text
Diagram:
  Seq:
    Opt: skip
      N: add-sub-operator
    N: unsigned-number
```

### unsigned-number

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Choice%280%2C%20NonTerminal%28%22integer%22%29%2C%20NonTerminal%28%22float%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Or%3A%200%0A%20%20%20%20N%3A%20integer%0A%20%20%20%20N%3A%20float)

```text
Diagram:
  Or: 0
    N: integer
    N: float
```

### boolean-literal

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Choice%280%2C%20Terminal%28%22true%22%29%2C%20Terminal%28%22false%22%29%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Or%3A%200%0A%20%20%20%20T%3A%20true%0A%20%20%20%20T%3A%20false)

```text
Diagram:
  Or: 0
    T: true
    T: false
```

### editor-name

Normal contiguous identifier spelling; reserved words and registered function names impose additional constraints.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28NonTerminal%28%22%5Ba-z%5D%5Ba-zA-Z0-9_%5D%2A%22%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20N%3A%20%5Ba-z%5D%5Ba-zA-Z0-9_%5D%2A)

```text
Diagram:
  N: [a-z][a-zA-Z0-9_]*
```

### converter-name

Normal contiguous identifier spelling; the function must be registered.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28NonTerminal%28%22%5BA-Z%5D%5Ba-zA-Z0-9_%5D%2A%22%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20N%3A%20%5BA-Z%5D%5Ba-zA-Z0-9_%5D%2A)

```text
Diagram:
  N: [A-Z][a-zA-Z0-9_]*
```

### argument-name

Lexer-level spelling; registered argument names use snake_case.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28NonTerminal%28%22%5Ba-z%5D%5Ba-zA-Z0-9_%5D%2A%22%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20N%3A%20%5Ba-z%5D%5Ba-zA-Z0-9_%5D%2A)

```text
Diagram:
  N: [a-z][a-zA-Z0-9_]*
```

### lowercase-identifier

Reserved keywords are excluded by lexer priority; a context decides which names are accepted.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28NonTerminal%28%22%5Ba-z%5D%5Ba-z0-9_%5D%2A%22%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20N%3A%20%5Ba-z%5D%5Ba-z0-9_%5D%2A)

```text
Diagram:
  N: [a-z][a-z0-9_]*
```

### enum

An uppercase symbol is resolved by the context's enum parser; not all spelled symbols exist.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28NonTerminal%28%22%5BA-Z%5D%5BA-Z0-9_%5D%2A%22%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20N%3A%20%5BA-Z%5D%5BA-Z0-9_%5D%2A)

```text
Diagram:
  N: [A-Z][A-Z0-9_]*
```

### integer

Unsigned decimal token; int64 range is a separate constraint.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28NonTerminal%28%22%5B0-9%5D%2B%22%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20N%3A%20%5B0-9%5D%2B)

```text
Diagram:
  N: [0-9]+
```

### float

Decimal-point token with an optional exponent; a bare integer with exponent is not this token.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28NonTerminal%28%22%28%5B0-9%5D%2B%5C%5C.%5B0-9%5D%2A%7C%5C%5C.%5B0-9%5D%2B%29%28%5BeE%5D%5B%2B-%5D%3F%5B0-9%5D%2B%29%3F%22%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20N%3A%20%28%5B0-9%5D%2B%5C.%5B0-9%5D%2A%7C%5C.%5B0-9%5D%2B%29%28%5BeE%5D%5B%2B-%5D%3F%5B0-9%5D%2B%29%3F)

```text
Diagram:
  N: ([0-9]+\.[0-9]*|\.[0-9]+)([eE][+-]?[0-9]+)?
```

### string

Double-quoted token with backslash escapes. The parser additionally interprets and validates escapes.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28NonTerminal%28%22%5C%22%28%5C%5C%5C%5C.%7C%5B%5E%5C%5C%5C%5C%5C%22%5D%29%2A%5C%22%22%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20N%3A%20%22%28%5C%5C.%7C%5B%5E%5C%5C%22%5D%29%2A%22)

```text
Diagram:
  N: "(\\.|[^\\"])*"
```

### bytes

Lowercase 0x prefix followed by a nonempty, even-length hexadecimal sequence. Even length is enforced by the parser's capture step.

[Open JavaScript](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28NonTerminal%28%220x%28%5Ba-fA-F0-9%5D%7B2%7D%29%2B%22%29%29) · [Open DSL](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20N%3A%200x%28%5Ba-fA-F0-9%5D%7B2%7D%29%2B)

```text
Diagram:
  N: 0x([a-fA-F0-9]{2})+
```


## Consolidated diagram — native DSL

The 38 named groups are alternatives in a grammar catalogue, not an additional executable start rule.

[Open consolidated diagram (JavaScript)](https://tabatkins.github.io/railroad-diagrams/generator.html#Diagram%28Choice%280%2C%0A%20%20Group%28Sequence%28NonTerminal%28%22editor%22%29%2C%20Optional%28Sequence%28Terminal%28%22where%22%29%2C%20NonTerminal%28%22boolean-expression%22%29%29%2C%20%22skip%22%29%29%2C%20%22statement%22%29%2C%0A%20%20Group%28NonTerminal%28%22boolean-expression%22%29%2C%20%22condition%22%29%2C%0A%20%20Group%28Sequence%28NonTerminal%28%22editor-name%22%29%2C%20Terminal%28%22%28%22%29%2C%20Optional%28NonTerminal%28%22argument-list%22%29%2C%20%22skip%22%29%2C%20Terminal%28%22%29%22%29%29%2C%20%22editor%22%29%2C%0A%20%20Group%28Sequence%28NonTerminal%28%22converter-name%22%29%2C%20Terminal%28%22%28%22%29%2C%20Optional%28NonTerminal%28%22argument-list%22%29%2C%20%22skip%22%29%2C%20Terminal%28%22%29%22%29%2C%20ZeroOrMore%28NonTerminal%28%22index%22%29%2C%20null%2C%20%22skip%22%29%29%2C%20%22converter%22%29%2C%0A%20%20Group%28OneOrMore%28NonTerminal%28%22argument%22%29%2C%20Terminal%28%22%2C%22%29%29%2C%20%22argument-list%22%29%2C%0A%20%20Group%28Sequence%28Optional%28Sequence%28NonTerminal%28%22argument-name%22%29%2C%20Terminal%28%22%3D%22%29%29%2C%20%22skip%22%29%2C%20Choice%280%2C%20NonTerminal%28%22value%22%29%2C%20NonTerminal%28%22function-reference%22%29%29%29%2C%20%22argument%22%29%2C%0A%20%20Group%28NonTerminal%28%22converter-name%22%29%2C%20%22function-reference%22%29%2C%0A%20%20Group%28Choice%280%2C%20NonTerminal%28%22literal%22%29%2C%20NonTerminal%28%22path%22%29%2C%20NonTerminal%28%22converter%22%29%2C%20NonTerminal%28%22enum%22%29%2C%20NonTerminal%28%22list%22%29%2C%20NonTerminal%28%22map%22%29%2C%20NonTerminal%28%22math-expression%22%29%29%2C%20%22value%22%29%2C%0A%20%20Group%28OneOrMore%28NonTerminal%28%22field%22%29%2C%20Terminal%28%22.%22%29%29%2C%20%22path%22%29%2C%0A%20%20Group%28Sequence%28NonTerminal%28%22lowercase-identifier%22%29%2C%20ZeroOrMore%28NonTerminal%28%22index%22%29%2C%20null%2C%20%22skip%22%29%29%2C%20%22field%22%29%2C%0A%20%20Group%28Sequence%28Terminal%28%22%5B%22%29%2C%20Choice%280%2C%20NonTerminal%28%22string%22%29%2C%20NonTerminal%28%22math-expression%22%29%29%2C%20Terminal%28%22%5D%22%29%29%2C%20%22index%22%29%2C%0A%20%20Group%28Sequence%28Terminal%28%22%5B%22%29%2C%20Optional%28OneOrMore%28NonTerminal%28%22value%22%29%2C%20Terminal%28%22%2C%22%29%29%2C%20%22skip%22%29%2C%20Terminal%28%22%5D%22%29%29%2C%20%22list%22%29%2C%0A%20%20Group%28Sequence%28Terminal%28%22%7B%22%29%2C%20ZeroOrMore%28Sequence%28NonTerminal%28%22map-entry%22%29%2C%20Optional%28Terminal%28%22%2C%22%29%2C%20%22skip%22%29%29%2C%20null%2C%20%22skip%22%29%2C%20Terminal%28%22%7D%22%29%29%2C%20%22map%22%29%2C%0A%20%20Group%28Sequence%28NonTerminal%28%22string%22%29%2C%20Terminal%28%22%3A%22%29%2C%20NonTerminal%28%22value%22%29%29%2C%20%22map-entry%22%29%2C%0A%20%20Group%28Choice%280%2C%20NonTerminal%28%22string%22%29%2C%20NonTerminal%28%22number%22%29%2C%20NonTerminal%28%22boolean-literal%22%29%2C%20Terminal%28%22nil%22%29%2C%20NonTerminal%28%22bytes%22%29%29%2C%20%22literal%22%29%2C%0A%20%20Group%28OneOrMore%28NonTerminal%28%22and-term%22%29%2C%20Terminal%28%22or%22%29%29%2C%20%22boolean-expression%22%29%2C%0A%20%20Group%28OneOrMore%28NonTerminal%28%22boolean-value%22%29%2C%20Terminal%28%22and%22%29%29%2C%20%22and-term%22%29%2C%0A%20%20Group%28Sequence%28Optional%28Terminal%28%22not%22%29%2C%20%22skip%22%29%2C%20Choice%280%2C%20NonTerminal%28%22comparison%22%29%2C%20NonTerminal%28%22boolean-literal%22%29%2C%20NonTerminal%28%22converter%22%29%2C%20Sequence%28Terminal%28%22%28%22%29%2C%20NonTerminal%28%22boolean-expression%22%29%2C%20Terminal%28%22%29%22%29%29%29%29%2C%20%22boolean-value%22%29%2C%0A%20%20Group%28Sequence%28NonTerminal%28%22value%22%29%2C%20NonTerminal%28%22comparison-operator%22%29%2C%20NonTerminal%28%22value%22%29%29%2C%20%22comparison%22%29%2C%0A%20%20Group%28Choice%280%2C%20Terminal%28%22%3D%3D%22%29%2C%20Terminal%28%22%21%3D%22%29%2C%20Terminal%28%22%3C%22%29%2C%20Terminal%28%22%3C%3D%22%29%2C%20Terminal%28%22%3E%22%29%2C%20Terminal%28%22%3E%3D%22%29%29%2C%20%22comparison-operator%22%29%2C%0A%20%20Group%28OneOrMore%28NonTerminal%28%22multiplicative-term%22%29%2C%20NonTerminal%28%22add-sub-operator%22%29%29%2C%20%22math-expression%22%29%2C%0A%20%20Group%28OneOrMore%28NonTerminal%28%22math-value%22%29%2C%20NonTerminal%28%22mul-div-operator%22%29%29%2C%20%22multiplicative-term%22%29%2C%0A%20%20Group%28Sequence%28Optional%28NonTerminal%28%22add-sub-operator%22%29%2C%20%22skip%22%29%2C%20Choice%280%2C%20NonTerminal%28%22math-atom%22%29%2C%20Sequence%28Terminal%28%22%28%22%29%2C%20NonTerminal%28%22math-expression%22%29%2C%20Terminal%28%22%29%22%29%29%29%29%2C%20%22math-value%22%29%2C%0A%20%20Group%28Choice%280%2C%20NonTerminal%28%22unsigned-number%22%29%2C%20NonTerminal%28%22path%22%29%2C%20NonTerminal%28%22converter%22%29%29%2C%20%22math-atom%22%29%2C%0A%20%20Group%28Choice%280%2C%20Terminal%28%22%2B%22%29%2C%20Terminal%28%22-%22%29%29%2C%20%22add-sub-operator%22%29%2C%0A%20%20Group%28Choice%280%2C%20Terminal%28%22%2A%22%29%2C%20Terminal%28%22%2F%22%29%29%2C%20%22mul-div-operator%22%29%2C%0A%20%20Group%28Sequence%28Optional%28NonTerminal%28%22add-sub-operator%22%29%2C%20%22skip%22%29%2C%20NonTerminal%28%22unsigned-number%22%29%29%2C%20%22number%22%29%2C%0A%20%20Group%28Choice%280%2C%20NonTerminal%28%22integer%22%29%2C%20NonTerminal%28%22float%22%29%29%2C%20%22unsigned-number%22%29%2C%0A%20%20Group%28Choice%280%2C%20Terminal%28%22true%22%29%2C%20Terminal%28%22false%22%29%29%2C%20%22boolean-literal%22%29%2C%0A%20%20Group%28NonTerminal%28%22%5Ba-z%5D%5Ba-zA-Z0-9_%5D%2A%22%29%2C%20%22editor-name%22%29%2C%0A%20%20Group%28NonTerminal%28%22%5BA-Z%5D%5Ba-zA-Z0-9_%5D%2A%22%29%2C%20%22converter-name%22%29%2C%0A%20%20Group%28NonTerminal%28%22%5Ba-z%5D%5Ba-zA-Z0-9_%5D%2A%22%29%2C%20%22argument-name%22%29%2C%0A%20%20Group%28NonTerminal%28%22%5Ba-z%5D%5Ba-z0-9_%5D%2A%22%29%2C%20%22lowercase-identifier%22%29%2C%0A%20%20Group%28NonTerminal%28%22%5BA-Z%5D%5BA-Z0-9_%5D%2A%22%29%2C%20%22enum%22%29%2C%0A%20%20Group%28NonTerminal%28%22%5B0-9%5D%2B%22%29%2C%20%22integer%22%29%2C%0A%20%20Group%28NonTerminal%28%22%28%5B0-9%5D%2B%5C%5C.%5B0-9%5D%2A%7C%5C%5C.%5B0-9%5D%2B%29%28%5BeE%5D%5B%2B-%5D%3F%5B0-9%5D%2B%29%3F%22%29%2C%20%22float%22%29%2C%0A%20%20Group%28NonTerminal%28%22%5C%22%28%5C%5C%5C%5C.%7C%5B%5E%5C%5C%5C%5C%5C%22%5D%29%2A%5C%22%22%29%2C%20%22string%22%29%2C%0A%20%20Group%28NonTerminal%28%220x%28%5Ba-fA-F0-9%5D%7B2%7D%29%2B%22%29%2C%20%22bytes%22%29%0A%29%29) · [Open consolidated diagram (DSL)](https://tabatkins.github.io/railroad-diagrams/generator.html#dsl:Diagram%3A%0A%20%20Or%3A%200%0A%20%20%20%20Group%3A%20statement%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20N%3A%20editor%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20where%0A%20%20%20%20%20%20%20%20%20%20%20%20N%3A%20boolean-expression%0A%20%20%20%20Group%3A%20condition%0A%20%20%20%20%20%20N%3A%20boolean-expression%0A%20%20%20%20Group%3A%20editor%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20N%3A%20editor-name%0A%20%20%20%20%20%20%20%20T%3A%20%28%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20N%3A%20argument-list%0A%20%20%20%20%20%20%20%20T%3A%20%29%0A%20%20%20%20Group%3A%20converter%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20N%3A%20converter-name%0A%20%20%20%20%20%20%20%20T%3A%20%28%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20N%3A%20argument-list%0A%20%20%20%20%20%20%20%20T%3A%20%29%0A%20%20%20%20%20%20%20%20Star%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20N%3A%20index%0A%20%20%20%20Group%3A%20argument-list%0A%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20N%3A%20argument%0A%20%20%20%20%20%20%20%20T%3A%20%2C%0A%20%20%20%20Group%3A%20argument%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20N%3A%20argument-name%0A%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20%3D%0A%20%20%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20%20%20N%3A%20value%0A%20%20%20%20%20%20%20%20%20%20N%3A%20function-reference%0A%20%20%20%20Group%3A%20function-reference%0A%20%20%20%20%20%20N%3A%20converter-name%0A%20%20%20%20Group%3A%20value%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20N%3A%20literal%0A%20%20%20%20%20%20%20%20N%3A%20path%0A%20%20%20%20%20%20%20%20N%3A%20converter%0A%20%20%20%20%20%20%20%20N%3A%20enum%0A%20%20%20%20%20%20%20%20N%3A%20list%0A%20%20%20%20%20%20%20%20N%3A%20map%0A%20%20%20%20%20%20%20%20N%3A%20math-expression%0A%20%20%20%20Group%3A%20path%0A%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20N%3A%20field%0A%20%20%20%20%20%20%20%20T%3A%20.%0A%20%20%20%20Group%3A%20field%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20N%3A%20lowercase-identifier%0A%20%20%20%20%20%20%20%20Star%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20N%3A%20index%0A%20%20%20%20Group%3A%20index%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20T%3A%20%5B%0A%20%20%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20%20%20N%3A%20string%0A%20%20%20%20%20%20%20%20%20%20N%3A%20math-expression%0A%20%20%20%20%20%20%20%20T%3A%20%5D%0A%20%20%20%20Group%3A%20list%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20T%3A%20%5B%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20N%3A%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20%2C%0A%20%20%20%20%20%20%20%20T%3A%20%5D%0A%20%20%20%20Group%3A%20map%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20T%3A%20%7B%0A%20%20%20%20%20%20%20%20Star%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20N%3A%20map-entry%0A%20%20%20%20%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20%2C%0A%20%20%20%20%20%20%20%20T%3A%20%7D%0A%20%20%20%20Group%3A%20map-entry%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20N%3A%20string%0A%20%20%20%20%20%20%20%20T%3A%20%3A%0A%20%20%20%20%20%20%20%20N%3A%20value%0A%20%20%20%20Group%3A%20literal%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20N%3A%20string%0A%20%20%20%20%20%20%20%20N%3A%20number%0A%20%20%20%20%20%20%20%20N%3A%20boolean-literal%0A%20%20%20%20%20%20%20%20T%3A%20nil%0A%20%20%20%20%20%20%20%20N%3A%20bytes%0A%20%20%20%20Group%3A%20boolean-expression%0A%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20N%3A%20and-term%0A%20%20%20%20%20%20%20%20T%3A%20or%0A%20%20%20%20Group%3A%20and-term%0A%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20N%3A%20boolean-value%0A%20%20%20%20%20%20%20%20T%3A%20and%0A%20%20%20%20Group%3A%20boolean-value%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20T%3A%20not%0A%20%20%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20%20%20N%3A%20comparison%0A%20%20%20%20%20%20%20%20%20%20N%3A%20boolean-literal%0A%20%20%20%20%20%20%20%20%20%20N%3A%20converter%0A%20%20%20%20%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20%28%0A%20%20%20%20%20%20%20%20%20%20%20%20N%3A%20boolean-expression%0A%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20%29%0A%20%20%20%20Group%3A%20comparison%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20N%3A%20value%0A%20%20%20%20%20%20%20%20N%3A%20comparison-operator%0A%20%20%20%20%20%20%20%20N%3A%20value%0A%20%20%20%20Group%3A%20comparison-operator%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20T%3A%20%3D%3D%0A%20%20%20%20%20%20%20%20T%3A%20%21%3D%0A%20%20%20%20%20%20%20%20T%3A%20%3C%0A%20%20%20%20%20%20%20%20T%3A%20%3C%3D%0A%20%20%20%20%20%20%20%20T%3A%20%3E%0A%20%20%20%20%20%20%20%20T%3A%20%3E%3D%0A%20%20%20%20Group%3A%20math-expression%0A%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20N%3A%20multiplicative-term%0A%20%20%20%20%20%20%20%20N%3A%20add-sub-operator%0A%20%20%20%20Group%3A%20multiplicative-term%0A%20%20%20%20%20%20Plus%3A%0A%20%20%20%20%20%20%20%20N%3A%20math-value%0A%20%20%20%20%20%20%20%20N%3A%20mul-div-operator%0A%20%20%20%20Group%3A%20math-value%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20N%3A%20add-sub-operator%0A%20%20%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20%20%20N%3A%20math-atom%0A%20%20%20%20%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20%28%0A%20%20%20%20%20%20%20%20%20%20%20%20N%3A%20math-expression%0A%20%20%20%20%20%20%20%20%20%20%20%20T%3A%20%29%0A%20%20%20%20Group%3A%20math-atom%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20N%3A%20unsigned-number%0A%20%20%20%20%20%20%20%20N%3A%20path%0A%20%20%20%20%20%20%20%20N%3A%20converter%0A%20%20%20%20Group%3A%20add-sub-operator%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20T%3A%20%2B%0A%20%20%20%20%20%20%20%20T%3A%20-%0A%20%20%20%20Group%3A%20mul-div-operator%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20T%3A%20%2A%0A%20%20%20%20%20%20%20%20T%3A%20%2F%0A%20%20%20%20Group%3A%20number%0A%20%20%20%20%20%20Seq%3A%0A%20%20%20%20%20%20%20%20Opt%3A%20skip%0A%20%20%20%20%20%20%20%20%20%20N%3A%20add-sub-operator%0A%20%20%20%20%20%20%20%20N%3A%20unsigned-number%0A%20%20%20%20Group%3A%20unsigned-number%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20N%3A%20integer%0A%20%20%20%20%20%20%20%20N%3A%20float%0A%20%20%20%20Group%3A%20boolean-literal%0A%20%20%20%20%20%20Or%3A%200%0A%20%20%20%20%20%20%20%20T%3A%20true%0A%20%20%20%20%20%20%20%20T%3A%20false%0A%20%20%20%20Group%3A%20editor-name%0A%20%20%20%20%20%20N%3A%20%5Ba-z%5D%5Ba-zA-Z0-9_%5D%2A%0A%20%20%20%20Group%3A%20converter-name%0A%20%20%20%20%20%20N%3A%20%5BA-Z%5D%5Ba-zA-Z0-9_%5D%2A%0A%20%20%20%20Group%3A%20argument-name%0A%20%20%20%20%20%20N%3A%20%5Ba-z%5D%5Ba-zA-Z0-9_%5D%2A%0A%20%20%20%20Group%3A%20lowercase-identifier%0A%20%20%20%20%20%20N%3A%20%5Ba-z%5D%5Ba-z0-9_%5D%2A%0A%20%20%20%20Group%3A%20enum%0A%20%20%20%20%20%20N%3A%20%5BA-Z%5D%5BA-Z0-9_%5D%2A%0A%20%20%20%20Group%3A%20integer%0A%20%20%20%20%20%20N%3A%20%5B0-9%5D%2B%0A%20%20%20%20Group%3A%20float%0A%20%20%20%20%20%20N%3A%20%28%5B0-9%5D%2B%5C.%5B0-9%5D%2A%7C%5C.%5B0-9%5D%2B%29%28%5BeE%5D%5B%2B-%5D%3F%5B0-9%5D%2B%29%3F%0A%20%20%20%20Group%3A%20string%0A%20%20%20%20%20%20N%3A%20%22%28%5C%5C.%7C%5B%5E%5C%5C%22%5D%29%2A%22%0A%20%20%20%20Group%3A%20bytes%0A%20%20%20%20%20%20N%3A%200x%28%5Ba-fA-F0-9%5D%7B2%7D%29%2B)

```text
Diagram:
  Or: 0
    Group: statement
      Seq:
        N: editor
        Opt: skip
          Seq:
            T: where
            N: boolean-expression
    Group: condition
      N: boolean-expression
    Group: editor
      Seq:
        N: editor-name
        T: (
        Opt: skip
          N: argument-list
        T: )
    Group: converter
      Seq:
        N: converter-name
        T: (
        Opt: skip
          N: argument-list
        T: )
        Star: skip
          N: index
    Group: argument-list
      Plus:
        N: argument
        T: ,
    Group: argument
      Seq:
        Opt: skip
          Seq:
            N: argument-name
            T: =
        Or: 0
          N: value
          N: function-reference
    Group: function-reference
      N: converter-name
    Group: value
      Or: 0
        N: literal
        N: path
        N: converter
        N: enum
        N: list
        N: map
        N: math-expression
    Group: path
      Plus:
        N: field
        T: .
    Group: field
      Seq:
        N: lowercase-identifier
        Star: skip
          N: index
    Group: index
      Seq:
        T: [
        Or: 0
          N: string
          N: math-expression
        T: ]
    Group: list
      Seq:
        T: [
        Opt: skip
          Plus:
            N: value
            T: ,
        T: ]
    Group: map
      Seq:
        T: {
        Star: skip
          Seq:
            N: map-entry
            Opt: skip
              T: ,
        T: }
    Group: map-entry
      Seq:
        N: string
        T: :
        N: value
    Group: literal
      Or: 0
        N: string
        N: number
        N: boolean-literal
        T: nil
        N: bytes
    Group: boolean-expression
      Plus:
        N: and-term
        T: or
    Group: and-term
      Plus:
        N: boolean-value
        T: and
    Group: boolean-value
      Seq:
        Opt: skip
          T: not
        Or: 0
          N: comparison
          N: boolean-literal
          N: converter
          Seq:
            T: (
            N: boolean-expression
            T: )
    Group: comparison
      Seq:
        N: value
        N: comparison-operator
        N: value
    Group: comparison-operator
      Or: 0
        T: ==
        T: !=
        T: <
        T: <=
        T: >
        T: >=
    Group: math-expression
      Plus:
        N: multiplicative-term
        N: add-sub-operator
    Group: multiplicative-term
      Plus:
        N: math-value
        N: mul-div-operator
    Group: math-value
      Seq:
        Opt: skip
          N: add-sub-operator
        Or: 0
          N: math-atom
          Seq:
            T: (
            N: math-expression
            T: )
    Group: math-atom
      Or: 0
        N: unsigned-number
        N: path
        N: converter
    Group: add-sub-operator
      Or: 0
        T: +
        T: -
    Group: mul-div-operator
      Or: 0
        T: *
        T: /
    Group: number
      Seq:
        Opt: skip
          N: add-sub-operator
        N: unsigned-number
    Group: unsigned-number
      Or: 0
        N: integer
        N: float
    Group: boolean-literal
      Or: 0
        T: true
        T: false
    Group: editor-name
      N: [a-z][a-zA-Z0-9_]*
    Group: converter-name
      N: [A-Z][a-zA-Z0-9_]*
    Group: argument-name
      N: [a-z][a-zA-Z0-9_]*
    Group: lowercase-identifier
      N: [a-z][a-z0-9_]*
    Group: enum
      N: [A-Z][A-Z0-9_]*
    Group: integer
      N: [0-9]+
    Group: float
      N: ([0-9]+\.[0-9]*|\.[0-9]+)([eE][+-]?[0-9]+)?
    Group: string
      N: "(\\.|[^\\"])*"
    Group: bytes
      N: 0x([a-fA-F0-9]{2})+
```

## Sources

- [OTTL v1 announcement](https://opentelemetry.io/blog/2026/ottl-v1/)
- [Tagged parser](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.164.0/pkg/ottl/grammar.go)
- [Tagged language reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.164.0/pkg/ottl/LANGUAGE.md)
- [Generator implementation](https://github.com/tabatkins/railroad-diagrams/blob/main/docs/generator.html)
