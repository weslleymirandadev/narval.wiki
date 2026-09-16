# Classes and methods

## A class

A class declares its fields and its methods. A field is private to its class until it says
`public`, and it can only be assigned after construction when it says `mut`; `public` on a method
makes it callable from outside. A method reaches its own fields through `self`:

```narval
class User {
    public mut name: str;
    public mut age: int;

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

`new` makes a fresh instance, and fields are filled by assigning to them — or by the class'
constructor, below. `str` converts a value to its string form, which is how `describe` folds an
integer into a string.

## Constructors

A method named `new` inside the class body is the constructor. Its parameters are the arguments
of `new Class(...)`, and it fills the fields through `self`:

```narval
class User {
    public mut name: str;
    public mut age: int;

    new(name: str, age: int) {
        self.name = name;
        self.age = age;
    }

    public describe(): str {
        return self.name + "@" + str(self.age);
    }
}

u = new User("Ada", 36);
write(u.describe());
```

```console
$ narval user.nv
Ada@36
```

Two things are optional on `new`: it is public whatever modifier it carries, and a signature with
no `: Type` after the parentheses returns `None`. The body is an ordinary block, so a constructor
can validate or compute what it stores:

```narval
class Temperature {
    public mut celsius: float;

    public new(celsius: float): None {
        if celsius < -273.15 {
            self.celsius = -273.15;
        } else {
            self.celsius = celsius;
        }
    }

    public fahrenheit(): float {
        return self.celsius * 9.0 / 5.0 + 32.0;
    }
}

write(new Temperature(100.0).fahrenheit());
write(new Temperature(-300.0).celsius);
```

```console
$ narval temperature.nv
212.000000
-273.150000
```

The `new` keyword belongs to the call, not to the class. `Class(args)` without it is not a
constructor call, and the constructor cannot be reached as a method either — `u.new(...)` is a
parse error. A class that declares no `new` takes no arguments: `new C()` is the only call it
accepts, and passing one is reported as `Constructor call argument count mismatch: expected 0,
got 1`.

## Methods are called on the value

A method is called with the receiver on the left, and it can return anything a function can. The
`__str__` and `__eq__` methods that `@[derive(...)]` writes are the same mechanism with names the
compiler gives special meaning — see [Attributes and derive](18-Attributes).
