Ekylibre projects are based on one idea at every level: **Simplicity ⇒ Reliability ⇒ Adherence**.

# Rules

* All programming code must be in English as possible
* Follow Rails conventions
* No abbreviation
* No ambiguity
* Explain models methods in a comment in code
* Avoid some keywords everywhere (`alias`, `and`, `break`, `case`, `class`, `def`, `default`, `do`, `else`, `elsif`, `ensure`, `false`, `if`, `include`, `location`, `module`, `next`, `nil`, `not`, `or`, `redo`, `require`, `rescue`, `retry`, `return`, `self`, `super`, `then`, `true`, `type`, `undef`, `unless`, `until`, `when`, `while`, and `yield`). Consequences are:
  * _Type_ models are named as _Nature_ models. Example: If you need to manage foo types, use `FooNature` instead of `FooType`.
  * Use `by_default` expression in replacement of `default`
* Always add `stamps` columns in all tables you create.
* Use meaningful names everywhere.
* Every decimal rate column must be `decimal(19,10)`
* All other decimal column must be `decimal(19,4)`
* Every boolean column must be mandatory and false by default (`null: false, default: false`)
* Write an help file for each `backend` controller with views