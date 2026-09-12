# Classes and methods

## A class

A class declares its fields and its methods. `mut` marks a field that can be assigned after
construction, `public` marks a method callable from outside, and a method reaches its own fields
through `self`:

```narval
class User {
    mut name: str;
    mut age: int;

    public greet(): str {
        return "hi " + self.name;
    }

    public describe(): str {
        return self.name + "@" + str(self.age);
    }
}

u = new User();
u.name = "bob";
u.age = 42;

write(u.name);
write(u.greet());
write(u.describe());
```

```console
$ narval user.nv
bob
hi bob
bob@42
```

`new` makes a fresh instance, and fields are filled by assigning to them. `str` converts a value
to its string form, which is how `describe` folds an integer into a string.

## Methods are called on the value

A method is called with the receiver on the left, and it can return anything a function can. The
`__str__` and `__eq__` methods that `@[derive(...)]` writes are the same mechanism with names the
compiler gives special meaning — see [Attributes and derive](07-Attributes-and-derive).
