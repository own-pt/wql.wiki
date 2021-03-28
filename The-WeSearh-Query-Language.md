Following [W3C's EBNF notation](https://www.w3.org/TR/xml/#sec-notation), our take on the grammar of the language is
```
Wql         := Space? PredExp Space? HconsList? Space?
PredExpr    := Predication 
               | PredExpr Space? "|" Space? PredExpr
               | PredExpr Space PredExpr
               | "(" Space? PredExpr Space? ")"
               | "!" Space? PredExpr
Predication := "^"? (Var ":")? PredMod? PredPat ArgList?
               | "^"? (Var ":")? ArgList
ArgList     := "[" Space? AListItens? Space? "]"
AListItens  := Argument | Argument Space? "," Space? AListItens
Argument    := RolePat (Space Var)?
HconsList   := "{" Space? HListItens? Space? "}"
HListItens  := Heq | Heq Space? "," Space? HList
Heq         := Var Space? HconsOp Space? Var
HconsOp     := "=q" 
PredPat     := "_"? [^\s_?\[\]{}|!&_()\^]+ ("_" [nvajrscpqxud])? ("_" [^\s_?\[\]{}|!&_()\^]+)? (_rel)?
RolePat     := [a-zA-Z0-9\*]+
Var         := [a-zA-Z] [a-zA-Z0-9]*
PredMod     := [+=/]
Space       := [\s]+
```

