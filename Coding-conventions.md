Ekylibre projects are based on one idea at every level: **Simplicity ⇒ Reliability ⇒ Adherence**.
Ekylibre follows a simple set of coding style conventions:

* All programming code must be in English as possible
* Follow Rails conventions:
  * Two spaces, no tabs (for indentation).
  * No trailing whitespace. Blank lines should not have any spaces.
  * ~~Indent after private/protected.~~
  * Use Ruby ≥ 1.9 syntax for hashes. Prefer `{ a: :b }` over `{ :a => :b }`.
  * Prefer `&&`/`||` over `and`/`or`.
  * Prefer `class << self` over `self.method` for class methods.
  * Use `MyClass.my_method(my_arg)` not `my_method( my_arg )` or `my_method my_arg`.
  * Use `a = b` and not `a=b`.
  * Use `assert_not` methods instead of `refute`.
  * Prefer `method { do_stuff }` instead of `method{do_stuff}` for single-line blocks.
  * Follow the conventions in the source you see used already.
* No abbreviation
* No ambiguity
* Explain models methods in a comment in code
* Avoid some keywords everywhere (`alias`, `and`, `break`, `case`, `class`, `def`, `default`, `do`, `else`, `elsif`, `ensure`, `false`, `if`, `include`, `location`, `module`, `next`, `nil`, `not`, `or`, `redo`, `require`, `rescue`, `retry`, `return`, `self`, `super`, `then`, `true`, `type`, `undef`, `unless`, `until`, `when`, `while`, and `yield`). Consequences are:
  * _Type_ models are named as _Nature_ models. Example: If you need to manage foo types, use `FooNature` instead of `FooType`.
  * Use `by_default` expression in replacement of `default`
* Always add `stamps` columns in all tables you create.
* For GIS DB columns, use only Postgis columns: `st_point` in place of `point` and `st_polygon` in place of `polygon`
* Use meaningful names everywhere.
* Every decimal rate column must be `decimal(19,10)`
* All other decimal column must be `decimal(19,4)`
* Every boolean column must be mandatory and false by default (`null: false, default: false`)
* Write an help file for each `backend` controller with views
