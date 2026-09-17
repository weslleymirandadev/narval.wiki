# Classes and methods

## A class

A class declares its fields and its methods; [Types](05-Types) covers the declaration itself and
what `public` and `mut` mean on a field. `public` on a method makes it callable from outside, and a
method reaches its own fields through `self`:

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

## Inheritance

`extends` puts one class on top of another: the subclass starts with the parent's fields and methods,
and it can write a method again to override it.

```narval
class Base {
    public greet(): str {
        return "base";
    }
}

class Child extends Base {
    public greet(): str {
        return "child";
    }
}

write(new Child().greet());
```

```console
$ narval inherit.nv
child
```

Overriding a method of an ordinary parent needs no marker. The `override` keyword is required only
when the parent is `abstract`, below.

## Interfaces

An interface is a list of method signatures, and a class that says `implements` has to provide every
one of them:

```narval
interface Shape {
    area(): float;
    name(): str;
}

class Square implements Shape {
    side: int;

    public new(side: int): None {
        self.side = side;
    }

    public area(): float {
        return float(self.side * self.side);
    }

    public name(): str {
        return "square";
    }
}

s = new Square(3);
write(s.name());
write(s.area());
```

```console
$ narval shape.nv
square
9.000000
```

Several interfaces follow one `implements`, separated by commas (`class Box implements Named, Sized`),
and an interface can extend others (`interface Shape extends Named`), in which case the class has to
satisfy the inherited ones as well. A method left out is a compile-time error: `Class 'Square' does
not implement method 'name' required by interface 'Shape'`. An interface method is a signature and
nothing else — writing a body inside the interface is a parse error, so there is no default
implementation to fall back on.

What the interface checks is the **names**: a method with different parameter or return types
satisfies it just as well, which makes the signature part documentation for the reader. An interface
is not a type either — `new I()` is refused (`'I' is not a class`), an interface cannot be the type of
a variable or of a parameter, and a class that happens to have the same methods without saying
`implements` does not become the interface (`cannot unify 'Loose' with 'Named'`) (Checked 2026-09-16).

## Abstract classes

`abstract class` is a class that cannot be instantiated, and its subclasses mark the methods they
override with `override`:

```narval
abstract class Animal {
    public sound(): str {
        return "...";
    }
}

class Dog extends Animal {
    override public sound(): str {
        return "woof";
    }
}

d = new Dog();
write(d.sound());
```

```console
$ narval animal.nv
woof
```

`new` on the abstract class itself stops with `Cannot instantiate abstract class 'Animal'`, and
leaving the `override` out stops with `Method 'sound' overrides abstract parent method; add
'override'`. A subclass that leaves an inherited method untouched passes the checker and then fails
where the method is called — `method 'sound' of class 'Cat' has no body to call` — so a subclass of
an abstract class overrides everything it inherits from it. An abstract class is not a type for a
parameter either: `def describe(a: Animal)` is refused when a `Dog` is handed to it (`expected
'Animal', got 'Dog'`), which makes it a way to share a body between related classes rather than a
polymorphic base (Checked 2026-09-16).
