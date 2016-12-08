[†]: Well, maybe not the _best_, but we’re moving in that direction.

A lot has been written about recursion schemes, but they haven’t gotten a lot of use in production code, and certainly not in Scala. This is intended to help users avoid pitfalls that we’ve discovered, and try to achieve some parity so when you look at someone else’s recursion scheme code, it’s not completely unfamiliar.

# code structure

There is, unfortnately, some boilerplate that goes along with this style. Hopefully it can be reduced with some helpful macros or other approaches, but here it is for now.

in “foo/Foo.scala”
```scala
package myproject.foo

import monocle.macros.Lenses

sealed abstract class Foo[A]
@Lenses final case class Bar[A](a: A)   extends Foo[A]
@Lenses final case class Baz[A](i: Int) extends Foo[A]

object Foo {
  implicit val traverse: Traverse[Foo] = ???
  implicit val equal: Delay[Equal, Foo] = ???
}
```

in “foo/package.scala”
```scala
package myproject

import monocle.Prism

package object foo {
  // these are optional. You can reference the constructors directly if you prefer, but
  // (especially for leaf nodes) inference can be problematic. These can also be defined
  // without relying on Monocle.
  def bar[A](a: A)   = Prism.partial[Foo[A], A]   { case Bar(a) => a } (Bar(_))
  def baz[A](a: Int) = Prism.partial[Foo[A], Int] { case Baz(i) => i } (Baz(_))

  // ... other operations that are parameterized on `T` or `T`-agnostic
}
```

in “foo/FooR.scala”
```scala
package myproject.foo

import matryoshka._
import matryoksha.implicits._

class FooR[T](implicit T: Corecursive.Aux[T, Foo]] {
  def barR(a: T) = bar(a).embed
  def bazR(i: Int)    = baz[T](i).embed

  // ... other operations that depend on `T` (possibly wrappers around the operations defined in “package.scala”)
}
```

in files that use these types
```scala
import myproject.foo._

// do stuff that is `T` agnostic

// if you need the `FooR` operations
val fooR = new FooR[T]
import fooR._ // optional, might be better to just use a short identifier?
```

# guidelines

## avoid referencing specific fixed-point types

While you can define your operations using `Fix[Foo]`, it’s preferable to (at some scope) declare a type class constraint, like `[T](implicit T: Recursive.Aux[T, Foo])` and use `T`, so that the specific type can be chosen at the “outermost” level. The `FooR` class can be instantiated with a particular `T` to avoid having to resolve `T` repeatedly, which can greatly help with compilation time.

