---
title: "Musings on Typedefs"
date: 2016-01-26 04:15:57.867 +0000
description: "A blog you can safely forget faster than the time it will take you to read it."
tags: ["Programming", "Software Development", "Programming Languages"]
image: /blogs/img/musings-on-typedefs/01.png
medium_url: https://medium.com/@ajmmertens/musings-on-typedefs-6d39cdfeaf97
---
<figure>
<img src="/blogs/img/musings-on-typedefs/01.png" alt="" width="284" height="161" loading="lazy">
</figure>

*A blog you can safely forget faster than the time it will take you to read it.*

Today I had to create a mapping between two type systems and I stumbled on what seemed at first an inconspicuous issue, but ultimately made me question the reason (and madness) behind typedefs.

For those of you that haven’t worked with typedefs before, this code snippet creates an alias ‘Foo’ for type ‘Bar’:

```cpp
typedef Bar Foo;
```

After this, you can write:

```cpp
Foo myVar;
```

And it will behave exacly the same as if you would have written:

```cpp
Bar myVar;
```

Back to my mapping exercise.

Typesystem 1 was [OMG IDL](http://www.omg.org/gettingstarted/omg_idl.htm), a standard defined by the Object Management Group to define interfaces in a language independent way.

Typesystem 2 was [Corto](https://corto.io), an open source project for sharing strongly typed data seamlessly across different technologies.

IDL has typedefs. Corto doesn’t. Since typedefs are pretty straightforward to implement, this discrepancy made me wonder whether I should just add them to the Corto typesystem. However, since other strongly typed languages like Java and C# are doing just fine without typedefs, I decided to take a closer look at why people would use typedefs at all. Starting with C.

There is actually no denying the utility of typedefs in C. For starters, it’s a nice way to abstract away from platform dependent type sizes (int32\_t and the likes). The ability to add the const and pointer qualifiers to a typedef is useful as well ([though at times confusing](http://stackoverflow.com/questions/8504411/typedef-pointer-const-weirdness)).

In C++, typedefs can, in addition to the above, save some typing by hiding declarations behind a more wrist-friendly name:

```cpp
typedef std::map<std::string, std::pair<long, long>> myType;
```

So far so good. Sounds like somebody wasn’t messing around when they came up with typedefs for C and C++. What about IDL?

In IDL typedefs are not needed to abstract away from platform specific type sizes. A “long” in IDL is always a signed 32 bit integer, regardless of where you run your program. Pointers are non-existent in IDL, thus typedefs in IDL must serve a different purpose than in C.

A good use of typedefs in IDL is collections. Take the following IDL snippet:

```cpp
struct Temperatures {
    sequence<long> list;
};
```

Here, the “list” member is a sequence of signed integers. This type is *anonymous* since it has no name and can thus only be used for this particular member. In IDL, anonymous types are discouraged. This is better:

```cpp
typedef sequence<long> TemperatureList
struct Temperatures {
    TemperatureList list;
}
```

Turns out the only way to create a *named* type is with a typedef. This works just fine. Nothing wrong with it.

You must now be thinking about at least a dozen other usecases for typedefs. For example, you may find that this is a fine application:

```cpp
typedef long kilometers;
```

Though not exactly saving much on typing, this can increase consistency throughout a codebase by standardizing on a set of typedefs to (scalar) types for commonly used units.

Something a bit more controversial. What about the following typedef:

```cpp
struct Point {
    long x;
    long y;
};
typedef Point Vector;
```

It saves typing, yet I’ll argue that using typedefs like is invariably a bad idea. Why? Well, for one, “Point” and “Vector” express two semantically different concepts. Fine you say, they have different names right? While this is true, consider this code, using the above type definitions:

```cpp
Point p = {10, 20};
Vector v = p;
```

No compiler will complain about this (which is a bad thing!), whereas it would have if Vector would have had its own definition.

To make this point more explicit, let’s do a thought experiment. Imagine C would have an “instanceof” operator. Using this imaginary operator, the following statement would yield true:

```
v instanceof Point
```

Though no such operator exists in either C or C++, that just *feels* wrong. So don’t use typedefs like that.

You might by now point out that my reasoning is flawed. Didn’t I just argue that “typedef long kilometer” is fine? I did! But doesn’t it suffer from the same issue as “typedef Point Vector”? Well, yes. But since there is no other way to define a scalar with a different name in either C, C++ or IDL, in my opinion the “assignment problem” is the lesser evil. Blame the typesystem.

So far, we’ve seen the following good uses for typedefs:

- Platform abstraction
- Hide complex type declarations
- Increase consistency of scalar types usage

Let’s now take a look at how these points apply to Corto.

Since Corto is a platform independent typesystem (like IDL) which already provides an abstraction on top of low level types, the first point doesn’t apply. A Corto “int32” will always be, well, 32 bits in size. So we don’t really need typedefs for that.

What about the second point? Surely we don’t want to litter our code with long error prone type declarations. Turns out we don’t need typedefs for that either. In Corto, you can create anonymous *and* named collections types without aliasing. Here’s an array of anonymous arrays of integers:

```
array ArrayOfArrays: array{int32, 2}, 2
```

Finally, the third point. Providing custom names for scalar values can be useful indeed. However, in Corto a new integer type can be defined in much the same way that a new collection type is created:

```
int kilometers: width_32
```

Simple as that. The kilometers type can now be used like any other integer:

```
kilometers i: 10
```

Now here’s the fun part. Because in Corto you *don’t create an alias*, our imaginary instanceof operator would yield false here:

```
int32 a: 10
a instanceof kilometers // False
```

Which actually makes semantic sense. BTW, you can still assign normal integers to kilometers, but let me not digress on this (for now).

And typedefs to composite types? There is no way you can accomplish that in Corto without duplicating the type. And that is just fine. The extra typing more than makes up for the damage this (mis)use of typedefs can do.

On a more philosophical note one could ask, “*what is the purpose of a typesystem*”. If one were to ask me (one is not, so I’ll just answer rhetorically) I would answer with, “*to model the physical and virtual world, and protect us from stupidity*”.

Or, in other words, be as expressive as you can, while eliminating room for error as much as possible.

Typedefs in C, C++ and IDL address real *practical* problems and this is just fine. Yet they are rarely used to express *semantics* and when they do, they do so haphazardly. The expressiveness in these type systems, in my opinion, allows for too much stupidity.

Thus, as you might have guessed by now, I ultimately decided that the Corto typesystem will not support typedefs. Instead, the typesystem will eventually feature something much more powerful: units and automatic unit conversions.

I’ll write a blog about that too.

Next time.
