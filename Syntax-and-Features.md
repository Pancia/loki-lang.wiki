Below you will find all of the commands Loki supports and how to call them.

* `(def x val)` gives _x_ the value, _val_
* `(fn [params] (body))` creates an anonymous function that takes _params_ and has the body, _body_
* `(defclass class [super] ([params] (constr)) (fns) (props))` creates a class, _class_, that has a super class, _super_. It's constructor, _constr_, takes the parameters, _params_, and contains the functions and properties in _fns_ and _props_
* `(. prop obj)` gets the value of _prop_ in the object, _obj_
* `(. fn obj params)` calls the function, _fn_, in the object, _obj_, with the parameters, _params_
* `#+ln (expr)` only calls _expr_ when the language name is _ln_
* `; Comment` is a comment
* `[elems]` is an array with _elems_
* `{"key" val}` is a map with they key, _key_, assigned to value, _val_. (Can have more than one key value pair and does not need to be separated by spaces)
* `^{x y}` is a tuple containing _x_ and _y_
* `(if (cond) (then) (else))` is an if statement that does _then_ if _cond_ is true and _else_ if _cond_ is false
* `(for [var (cond)] (body))` is a for loop that repeats while _var_ satisfies _cond_ and calls _body_.
* `(set x val)` sets _x_ to have the value, _val_
* `(setp obj prop val)` sets _obj.prop_ to have the value, _val_