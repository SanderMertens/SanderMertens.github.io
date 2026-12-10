---
title: "Building Games in ECS with Entity Relationships"
date: 2022-04-07 19:59:56.910 +0000
description: "A brief introduction to what ECS relationships are, and how they make it easier to build complex games."
tags: ["Game Development", "Software Development", "Entity Framework", "Entity Component System", "Design Patterns"]
image: /blogs/img/building-games-in-ecs-with-entity-relationships/01.png
medium_url: https://medium.com/@ajmmertens/building-games-in-ecs-with-entity-relationships-657275ba2c6c
---
<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/01.png" alt="" width="1602" height="1200" loading="lazy">
</figure>

Behavior in games is in many ways defined by the interaction between entities. A turret fires at an enemy, a player trades with another player, a hero goes on a quest that in turn belongs to a faction, a spaceship docks to a space station orbiting a planet in a star system and so on.

However common it is, these relationships between entities are rarely supported as first class citizens by a game engine or framework. Sure, you can store a reference to an Actor or GameObject, but what happens if that entity is deleted? What if my game needs to find all players that I’m trading with, and are allied with one or more of my enemies?

Code that lets you do these things is not fun to write and has a high risk of being thrown out as game mechanics are scrapped or new ones are introduced. This is where ECS relationships come in (if you don’t know yet what an Entity Component System is, check out the [ECS FAQ](https://github.com/SanderMertens/ecs-faq)).

Entity relationships are a fast, deeply integrated mechanism for creating entity graphs and graph queries, so applications don’t need to write bespoke data structures. While they may look complex to implement at first glance, they mostly reuse and tweak features that already exist in an ECS.

Sounds too good to be true? Let’s find out!

(*Disclaimer: This blog is about entity relationships as they are implemented in* [*Flecs*](https://github.com/SanderMertens/flecs)*. I’m the author of Flecs*).

I split up the blog into two sections:

- What are Entity Relationships
- Querying for Relationships

Make sure to check the “live demo” links under the images, as they take you to an interactive editor that lets you try out the example.

### So what are Entity Relationships?

If you are familiar with ECS basics, you’ll probably know that you can add and remove components, like in this example:

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/02.png" alt="entity.add&lt;MeleeUnit&gt;()" width="1800" height="118" loading="lazy">
<figcaption><strong>entity.add&lt;MeleeUnit&gt;()</strong> [<a href="https://www.flecs.dev/explorer/?code=MeleeUnit%20%7B%7D%0A%0Aentity%20%7B%0A%20%20MeleeUnit%0A%7D">live demo</a>]</figcaption>
</figure>

or this, where we add a component with a value:

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/03.png" alt="entity.set&lt;Position&gt;({10, 20})" width="1800" height="118" loading="lazy">
<figcaption><strong>entity.set&lt;Position&gt;({10, 20})</strong> [<a href="https://www.flecs.dev/explorer/?code=struct%20Position%20%7B%0A%20%20x%20%3D%20f32%0A%20%20y%20%3D%20f32%0A%7D%0A%0Aentity%20%7B%0A%20%20Position%3A%20%7B10%2C%2020%7D%0A%7D">live demo</a>]</figcaption>
</figure>

Both examples add *one thing* (the component) to *one other* *thing* (the entity). Some components store a value (like Position) whereas other components like MeleeUnit don’t (we usually refer to these components as “tags”).

So what do relationships add? Well, instead of adding *one thing* to an entity…

1. **Relationships let you add a pair of *two things* to an entity**

If that doesn’t sound groundbreaking right away, bear with me. For now this is what a relationship looks like in practice:

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/04.png" alt="entity.add&lt;Likes, Dogs&gt;()" width="1800" height="120" loading="lazy">
<figcaption><strong>entity.add&lt;Likes, Dogs&gt;()</strong> [<a href="https://www.flecs.dev/explorer/?code=Likes%20%7B%7D%0ADogs%20%7B%7D%0A%0Aentity%20%7B%0A%20%20%28Likes%2C%20Dogs%29%0A%7D">live demo</a>]</figcaption>
</figure>

We didn’t add the component `Likes` or `Dogs`. We also didn’t add component `Likes` with value `Dogs`. We added a component `(Likes, Dogs)` , which is combined out of *two* components.

You could now be saying “but that’s something I can do in any ECS” and you would be right. If you happen to be coding in C++ or Rust, you’re just one template or generic away from doing exactly this:

```cpp
entity.add< relation<Likes, Dogs> >();
```

So let’s consider something a little bit more novel (and useful):

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/05.png" alt="player_1.add&lt;Attacks&gt;(player_2)" width="1800" height="120" loading="lazy">
<figcaption><strong>player_1.add&lt;Attacks&gt;(player_2) </strong>[<a href="https://www.flecs.dev/explorer/?code=Attacks%20%7B%7D%0A%0Aplayer_2%20%7B%7D%0Aplayer_1%20%7B%0A%20%20%28Attacks%2C%20player_2%29%0A%7D%0A">live demo</a>]</figcaption>
</figure>

In this example `player_2` is a regular entity, which means we can’t know its identifier before running the game. This is different from a regular component, which (in most ECS frameworks) has to be known at compile time. This brings us to the second defining feature of relationships:

**2. Relationship pairs can contain regular entities**

We can use this to implement things like entity hierarchies:

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/06.png" alt="Earth.add(ChildOf, Sun); Moon.add(ChildOf, Earth)" width="1800" height="226" loading="lazy">
<figcaption><strong>Earth.add(ChildOf, Sun); Moon.add(ChildOf, Earth)</strong> [<a href="https://www.flecs.dev/explorer/?code=Sun%20%7B%0A%20%20Earth%20%7B%0A%20%20%20%20Moon%20%7B%7D%0A%20%20%7D%0A%7D">live demo</a>]</figcaption>
</figure>

Adding relationships for the most part looks pretty similar to adding regular components. They can even have values:

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/07.png" alt="entity.set&lt;Eats&gt;(Apples, {2})" width="1800" height="122" loading="lazy">
<figcaption><strong>entity.set&lt;Eats&gt;(Apples, {2}) </strong>[<a href="https://www.flecs.dev/explorer/?code=struct%20Eats%20%7B%0A%20%20amount%20%3D%20i32%0A%7D%0A%0AApples%20%7B%7D%0A%0Aentity%20%7B%0A%20%20%28Eats%2C%20Apples%29%3A%20%7Bamount%3A%202%7D%0A%7D">live demo</a>]</figcaption>
</figure>

These similarities don’t stop at the API. The data structures for storing relationships are exactly the same as for regular tags and components! This is a good thing™ ️as it means that all the performance benefits we’ve come to expect from using ECS components still apply to relationships.

To understand how this works let’s take a closer look at what happens when we add a component to an entity twice (we’ll get to why this is relevant in a second):

```cpp
entity.add<MeleeUnit>();
entity.add<MeleeUnit>(); // already present, do nothing
```

In this example the second statement does nothing, as each entity can only have a single instance of a component. This is good: you wouldn’t want your entity to have, say, two positions.

The reason for this is that an ECS assigns a unique id to each component, and makes sure that *each id can only be added once to an entity*.

How does this apply to relationships? Well, this mechanism also works in reverse. We can keep adding components to an entity *as long they all have unique ids*. This is what relationships exploit in their third defining feature:

**3. Each relationship pair corresponds with a unique component id**

The details on how two elements of a relationship pair can be packed into a single identifier are explained in more detail in this article: [Making the most of Entity Identifiers](/blogs/doing-a-lot-with-a-little-ecs-identifiers/).

Wait, if each pair has a unique id, does that mean that…

**4. Relationships make it possible to add a component multiple times**

Indeed they do! Because `(Likes, Dogs)` and `(Likes, Cats)` correspond with different ids, we can add `Likes` twice to the same entity. This ends up being useful for all sorts of things, like an ECS-based animation system:

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/08.png" alt="animation.set&lt;Start, Position&gt;({0, 0}); animation.set&lt;Stop, Position&gt;({10, 20})" width="1800" height="222" loading="lazy">
<figcaption><strong>animation.set&lt;Start, Position&gt;({0, 0}); animation.set&lt;Stop, Position&gt;({10, 20})</strong> [<a href="https://www.flecs.dev/explorer/?code=struct%20Position%20%7B%0A%20%20x%20%3D%20f32%0A%20%20y%20%3D%20f32%0A%7D%0A%0AStart%20%7B%7D%0AStop%20%7B%7D%0A%0Aentity%20%7B%0A%20%20%28Start%2C%20Position%29%3A%20%7B0%2C%200%7D%0A%20%20%28Stop%2C%20Position%29%3A%20%7B10%2C%2020%7D%0A%7D">live demo</a>]</figcaption>
</figure>

Or for keeping track of the number of items in an inventory:

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/09.png" alt="inventory.set&lt;Item&gt;(Coins, {30}); inventory.set&lt;Item&gt;(WoodenSword, {2})" width="1800" height="222" loading="lazy">
<figcaption><strong>inventory.set&lt;Item&gt;(Coins, {30}); inventory.set&lt;Item&gt;(WoodenSword, {2}) </strong>[<a href="https://www.flecs.dev/explorer/?code=struct%20Item%20%7B%0A%20%20count%20%3D%20i32%0A%7D%0A%0ACoins%20%7B%7D%0AWoodenSword%20%7B%7D%0A%0Aentity%20%7B%0A%20%20%28Item%2C%20Coins%29%3A%20%7B30%7D%0A%20%20%28Item%2C%20WoodenSword%29%3A%20%7B2%7D%0A%7D">live demo</a>]</figcaption>
</figure>

In some cases though we may want to enforce that an entity only has a single instance of a relationship. A traditional (literally) example of this would be a `MarriedTo` relationship, for which we could want to enforce that an entity can only have one at a time. This brings us to the next defining feature:

**5.** [**Exclusive relationships**](https://flecs.docsforge.com/master/relations-manual/#exclusive-property) **swap out old instances with new instances**

This comes in handy when using relationships to create hierarchies, as we typically want to enforce that each entity only has a single parent:

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/10.png" alt="child.add(ChildOf, parent_a); child.add(ChildOf, parent_b)" width="1800" height="300" loading="lazy">
<figcaption><strong>child.add(ChildOf, parent_a); child.add(ChildOf, parent_b)</strong> [<a href="https://www.flecs.dev/explorer/?code=parent_a%20%7B%7D%0Aparent_b%20%7B%7D%0A%0Achild%20%7B%0A%20%20%28ChildOf%2C%20parent_a%29%0A%20%20%28ChildOf%2C%20parent_b%29%0A%7D%0A">live demo</a>]</figcaption>
</figure>

Another way in which exclusive relations are useful is [in combination with enumeration types](https://github.com/SanderMertens/flecs/blob/master/examples/cpp/relations/enum_relations/src/main.cpp). Enumerations are automatically treated as exclusive relations when they are added to entities as the next example shows:

```cpp
enum Color {
  Red, Green, Blue
};
// Add (Color, Red)
entity.add(Color::Red); 
// Replace (Color, Red) with (Color, Green)
entity.add(Color::Green);
```

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/11.png" alt="entity.add(Color::Red); entity.add(Color::Green)" width="1800" height="300" loading="lazy">
<figcaption><strong>entity.add(Color::Red); entity.add(Color::Green)</strong> [<a href="https://www.flecs.dev/explorer/?code=enum%20Color%20%7B%0A%20%20Red%2C%0A%20%20Green%0A%7D%0A%0Achild%20%7B%0A%20%20%28Color%2C%20Red%29%0A%20%20%28Color%2C%20Green%29%0A%7D">live demo</a>]</figcaption>
</figure>

What makes exclusive relations particularly useful is that you get two operations for the cost of one: removing the old instance and adding the new instance all happens in a single atomic operation.

This covers the basics of relationships. In summary:

1. Relationships lets you add a pair of *two things* to an entity
2. Relationship pairs can contain regular entities
3. Each relationship pair corresponds with a unique component id
4. Relationships make it possible to add a component multiple times
5. [Exclusive relationships](https://www.flecs.dev/flecs/md_docs_2ComponentTraits.html#exclusive-trait) swap out old instances with new instances

In the next section we’ll look at how queries can benefit from relationships.

### ECS Queries

One of the things that makes ECS a good fit for data intensive games is its ability to query entities in realtime. An ECS query in its most basic form finds all entities with a set of components, for example:

```
Position, Velocity
```

To understand how querying for relationships works lets first take a look at how Flecs evaluates queries in the following diagram:

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/12.png" alt="Evaluation of query “Position, Velocity”" width="1748" height="326" loading="lazy">
<figcaption>Evaluation of query “Position, Velocity” [<a href="https://www.flecs.dev/explorer/?page=queries&amp;queries.expr=Position%2C%0AVelocity%0A&amp;code=struct%20Position%20%7B%0A%20%20x%20%3D%20f32%0A%20%20y%20%3D%20f32%0A%7D%0A%0Astruct%20Velocity%20%7B%0A%20%20x%20%3D%20f32%0A%20%20y%20%3D%20f32%0A%7D%0A%0Afor%20i%20in%200..10%20%7B%0A%20%20%7B%0A%20%20%20%20Position%3A%20%7Bi%20*%2010%2C%20i%20*%2020%7D%0A%20%20%20%20Velocity%3A%20%7Bi%2C%20i%20*%202%7D%0A%20%20%7D%0A%7D%0A">live demo</a>]</figcaption>
</figure>

Queries are treated as a list of nodes. Each node implements a function that can return either true or false. When a node returns true, the query moves on to the next node. When a node returns false, it goes back one node. These kinds of functions are called [*predicates*](https://en.wikipedia.org/wiki/Predicate_%28mathematical_logic%29), and this evaluation process is called [*backtracking*](https://en.wikipedia.org/wiki/Backtracking).

The diagram shows two predicates, “select” and “with”. Select is a function that finds all *tables* with a certain component (in this case `Position`) and returns true as long as it keeps finding tables. With returns true if the input table has a component (`Velocity`).

What is a table? [Tables](/blogs/building-an-ecs-2-archetypes-and-vectorization/) group entities with the same components. This is useful for queries, as it lets us eliminate many entities with a single operation. By contrast a sparse set ECS uses the same query algorithm but needs to run predicates for each individual entity.

Another advantage of tables is that while entities move between tables all the time, tables themselves are pretty stable. This means queries can (and do) cache matching tables, which [eliminates almost all search overhead](https://twitter.com/ajmmertens/status/1509473999205507080) from the main loop.

---

### Relationship queries

Ok, now that we got that out of the way we can circle back to relationships. Say we want to find all spaceships that are docked to Earth and their positions. Our query looks like this:

```
SpaceShip, Position, (DockedTo, Earth)
```

The first two terms (“SpaceShip”, “Position”) are regular components. The third term is where the relationship shows up. How do we evaluate this? Here’s the diagram for it (edge labels omitted for brevity):

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/13.png" alt="Evaluation of query “SpaceShip, Position, (DockedTo, Earth)”" width="1628" height="290" loading="lazy">
<figcaption>Evaluation of query “SpaceShip, Position, (DockedTo, Earth)” [<a href="https://www.flecs.dev/explorer/?page=queries&amp;queries.expr=SpaceShip%2C%0APosition%2C%0A%28DockedTo%2C%20Earth%29%0A&amp;code=struct%20Position%20%7B%0A%20%20x%20%3D%20f32%0A%20%20y%20%3D%20f32%0A%7D%0A%0ASpaceShip%20%7B%7D%0APlanet%20%7B%7D%0ADockedTo%20%7B%7D%0AEarth%20%7B%0A%20%20Planet%0A%7D%0AMars%20%7B%0A%20%20Planet%0A%7D%0AMoon%20%7B%7D%0A%0Aenterprise%20%7B%0A%20%20SpaceShip%0A%20%20Position%3A%20%7B10%2C%2020%7D%0A%20%20%28DockedTo%2C%20Earth%29%0A%7D%0A%0Avoyager%20%7B%0A%20%20SpaceShip%0A%20%20Position%3A%20%7B30%2C%2040%7D%0A%20%20%28DockedTo%2C%20Mars%29%0A%7D%0A%0Arazorback%20%7B%0A%20%20SpaceShip%0A%20%20Position%3A%20%7B30%2C%2040%7D%0A%20%20%28DockedTo%2C%20Moon%29%0A%7D%0A">live demo</a>]</figcaption>
</figure>

Note how similar this diagram looks. The relationship shows up just like a regular component! Like we saw earlier, relationships are encoded as component ids, which means this is business as usual for queries.

This by itself is not groundbreaking. We could just as easily have created a component called “DockedToEarth” and not use relationships at all.

### Wildcard Queries

But that’s not all we can do. Often we don’t know in advance what the relationship target (“Earth”) is going to be. Our query will in this case have to use *wildcards*. This query looks for spaceships docked to anything:

```
SpaceShip, Position, (DockedTo, *)
```

Its diagram:

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/14.png" alt="Evaluation of query “SpaceShip, Position, (DockedTo, *)”" width="1628" height="290" loading="lazy">
<figcaption>Evaluation of query “SpaceShip, Position, (DockedTo, *)” [<a href="https://www.flecs.dev/explorer/?page=queries&amp;queries.expr=SpaceShip%2C%0APosition%2C%0A%28DockedTo%2C%20*%29%0A&amp;code=struct%20Position%20%7B%0A%20%20x%20%3D%20f32%0A%20%20y%20%3D%20f32%0A%7D%0A%0ASpaceShip%20%7B%7D%0APlanet%20%7B%7D%0ADockedTo%20%7B%7D%0AEarth%20%7B%0A%20%20Planet%0A%7D%0AMars%20%7B%0A%20%20Planet%0A%7D%0AMoon%20%7B%7D%0A%0Aenterprise%20%7B%0A%20%20SpaceShip%0A%20%20Position%3A%20%7B10%2C%2020%7D%0A%20%20%28DockedTo%2C%20Earth%29%0A%7D%0A%0Avoyager%20%7B%0A%20%20SpaceShip%0A%20%20Position%3A%20%7B30%2C%2040%7D%0A%20%20%28DockedTo%2C%20Mars%29%0A%7D%0A%0Arazorback%20%7B%0A%20%20SpaceShip%0A%20%20Position%3A%20%7B30%2C%2040%7D%0A%20%20%28DockedTo%2C%20Moon%29%0A%7D%0A">live demo</a>]</figcaption>
</figure>

Here is where things get a bit more interesting. `(DockedTo, *)` is not a component id in the way that `(DockedTo, Earth)` is. You would never add `(DockedTo, *)` to an entity. So why does this diagram still look the same?

To understand this we first need to know how the query was able to find all tables with “SpaceShip” or “Position” in the first place. It can do this because Flecs indexes tables for each component. Table `[SpaceShip, Position, (DockedTo, Earth)]` gets added to the indices for `SpaceShip`, `Position` and `(DockedTo, Earth)`.

Without getting too specific, this index roughly looks like this:

```
map<component_id, set<table_id>> id_index
```

If I want to get all tables with `SpaceShip` (`select`) I do:

```
tables = id_index[ SpaceShip ]
```

If I want to know whether a table has `Position` (`with`) I do:

```
id_index[ Position ].has(table.id)
```

Both are fast O(1) operations, which is why queries evaluate as quickly as they do. To get all tables with `(DockedTo, Earth)` you’d do:

```
tables = id_index[ pair(DockedTo, Earth) ]
```

The trick to evaluating wildcards is that we *pretend* that `(DockedTo, *)` is a component by creating an index for it. To get all tables with `(DockedTo, *)`, we do the same as we do for any other component:

```
tables = id_index[ pair(DockedTo, Wildcard) ]
```

This is convenient, as it means that all relationship queries we’ve seen so far actually don’t need to know anything about relationships at all!

### Querying the Graph

So far our relationship queries have been shallow, that is they don’t actually traverse the graph of entity relationships. We can query for all spaceships docked to `Earth` or docked to *anything*, but what if we want to query for all spaceships that are docked to a *Planet*?

This would require us to match the `Planet` component, but not on the spaceship itself. We need to match it on the *target* of the `DockedTo` relationship. To do this we need two things:

1. Allow the nodes in a query to match on different entities
2. Allow the entity matched by a node to be determined at evaluation time

Let’s unpack this for a moment. The first ability is easy to understand with an example. Consider the following query:

```
Position, Velocity, TimeScale(Game)
```

The interesting bit here is the`TimeScale(Game)` notation. What we do here is specify the *source* for the `TimeScale` component. Instead of matching `TimeScale` on the same entity that has `Position` and `Velocity`, we explicitly instruct the query to match it on the `Game` entity.

We call this a *fixed* source, as it is determined when the query is created. We will never match `TimeScale` on any other entity than `Game`. The opposite of a fixed source is a *variable* source. `Position` and `Velocity` have a variable source as we can’t tell in advance on which entities they will be matched.

This brings us to the second ability, which is to figure out the entity we want to use for matching while we are evaluating the query. To specify a variable source in Flecs we use something called a *query variable*.

When no source is specified, a query implicitly uses a builtin variable called “This”. We can see what this looks like (no pun intended) by rewriting the query and specifying the source for each term explicitly:

```
Position($This), Velocity($This), TimeScale(Game)
```

In this query, `$This` is populated by the `select(Position)` predicate, and read by the `with(Velocity)` predicate. This is why `Position` and `Velocity` are matched on the same entity: the nodes operate on the same source.

Armed with query variables, we can now find all spaceships docked to a planet. Consider the following example:

```
SpaceShip, (DockedTo, $Planet), Planet($Planet)
```

By replacing the wildcard with the `$Planet` variable, we can use its value as source for the next node, in which we test if it is a planet. Here is what that looks like in a diagram, with annotations added for reading/writing the query variables:

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/15.png" alt="Evaluation of query “SpaceShip, (DockedTo, $Planet), Planet($Planet)”" width="1542" height="438" loading="lazy">
<figcaption>Evaluation of query “SpaceShip, (DockedTo, $Planet), Planet($Planet)” [<a href="https://www.flecs.dev/explorer/?page=queries&amp;queries.expr=SpaceShip%2C%0A%28DockedTo%2C%20%24planet%29%2C%0APlanet%28%24planet%29%0A&amp;code=SpaceShip%20%7B%7D%0APlanet%20%7B%7D%0ADockedTo%20%7B%7D%0AEarth%20%7B%0A%20%20Planet%0A%7D%0AMars%20%7B%0A%20%20Planet%0A%7D%0AMoon%20%7B%7D%0A%0Aenterprise%20%7B%0A%20%20SpaceShip%0A%20%20%28DockedTo%2C%20Earth%29%0A%7D%0A%0Avoyager%20%7B%0A%20%20SpaceShip%0A%20%20%28DockedTo%2C%20Mars%29%0A%7D%0A%0Arazorback%20%7B%0A%20%20SpaceShip%0A%20%20%28DockedTo%2C%20Moon%29%0A%7D%0A">live demo</a>]</figcaption>
</figure>

Variables let us create queries that match entity graphs of any depth. What if we wanted to find spaceships docked to planets that are ruled by a faction that is allied with the faction of the spaceship? We’d do:

```
SpaceShip($spaceship), 
Faction($spaceship, $spaceship_faction),
DockedTo($spaceship, $planet),
Planet($planet),
RuledBy($planet, $planet_faction),
AlliedWith($spaceship_faction, $planet_faction)
```

We can visualize the graph that is traversed by this query:

<figure>
<img src="/blogs/img/building-games-in-ecs-with-entity-relationships/16.png" alt="Query evaluation graph" width="1542" height="438" loading="lazy">
<figcaption>Query evaluation graph [<a href="https://www.flecs.dev/explorer/?page=queries&amp;queries.expr=SpaceShip%28%24spaceship%29%2C%20%0AFaction%28%24spaceship%2C%20%24spaceship_faction%29%2C%0ADockedTo%28%24spaceship%2C%20%24planet%29%2C%0APlanet%28%24planet%29%2C%0ARuledBy%28%24planet%2C%20%24planet_faction%29%2C%0AAlliedWith%28%24spaceship_faction%2C%20%24planet_faction%29&amp;code=Faction%20%7B%7D%0APlanet%20%7B%7D%0ASpaceStation%20%7B%7D%0ASpaceShip%20%7B%7D%0ADockedTo%20%7B%7D%0ARuledBy%20%7B%7D%0AAlliedWith%20%7B%0A%20%20Symmetric%0A%7D%0A%0AMiningCorp%20%7B%7D%0AMarsColonists%20%7B%7D%0AEarthFederation%20%7B%0A%20%20%28AlliedWith%2C%20MarsColonists%29%0A%7D%0A%0AEarth%20%7B%0A%20%20Planet%0A%20%20%28RuledBy%2C%20EarthFederation%29%0A%7D%0A%0AMars%20%7B%0A%20%20Planet%0A%20%20%28RuledBy%2C%20MarsColonists%29%0A%7D%0A%0AISS%20%7B%0A%20%20SpaceStation%0A%20%20%28RuledBy%2C%20EarthFederation%29%0A%7D%0A%0Ae1%20%7B%0A%20%20SpaceShip%0A%20%20%28DockedTo%2C%20Earth%29%0A%20%20%28Faction%2C%20MarsColonists%29%0A%7D%0A%0Ae2%20%7B%0A%20%20SpaceShip%0A%20%20%28DockedTo%2C%20Earth%29%0A%20%20%28Faction%2C%20MiningCorp%29%0A%7D%0A%0Ae3%20%7B%0A%20%20SpaceShip%0A%20%20%28DockedTo%2C%20Mars%29%0A%20%20%28Faction%2C%20EarthFederation%29%0A%7D%0A%0Ae4%20%7B%0A%20%20SpaceShip%0A%20%20%28DockedTo%2C%20ISS%29%0A%20%20%28Faction%2C%20EarthFederation%29%0A%7D%0A">live demo</a>]</figcaption>
</figure>

The ability to run queries like these directly on the ECS and to do so efficiently can be a big advantage when developing games. Without queries a game would either have to do a slow brute force search or write bespoke data structures for each set of entities that is required by game systems. ECS queries on the other hand already use fast data structures for finding entities, and with the few tweaks we discussed here they can be extended to general-purpose query engines for graphs.

Perhaps an even more tangible benefit is that queries don’t have to be baked into the game code. They can be used during testing and development to verify that the state of the game is valid, or to inspect a running instance of the game. They can be created by modders after shipping to extend a game with new features or in multiplayer games to request a specific selection of entities from a game server. And so on.

### Conclusion

Thanks for making it all the way down! I hope this gave you a good overview of what ECS relationships are, how they work, and how they can benefit game development. It’s a cliche to say that this only covers the top of the iceberg, but it is nonetheless true.

There are lots of interesting aspects that we haven’t gone over yet like transitivity, constraints, best practices, reflection, cleanup policies and hierarchies. If you’d like to dig deeper, check out the [Flecs relations manual](https://www.flecs.dev/flecs/#/docs/Relationships) and examples [in C](https://github.com/SanderMertens/flecs/tree/master/examples/c/relations) and [in C++!](https://github.com/SanderMertens/flecs/tree/master/examples/cpp/relations)

You can find the Flecs repository here: [https://github.com/SanderMertens/flecs](https://github.com/SanderMertens/flecs)

To find out how gamedevs are using relationships, check the Flecs discord: [https://discord.gg/DxsRBkmJ](https://discord.gg/DxsRBkmJ)
