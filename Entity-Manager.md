# Overview

The Entity Manager is responsible for storing the [ECS](ECS) data. It allows you to manipulate entities and their components.

In practice you should not call the Entity Manager directly but rather use it through existing containers like a Scene or a World. In general, you have one set of entities per [Layer](Layers-Concept) but you could have more. These Entity Manager would be independent from each other. 



# API

## createEntity

```c++
auto entity = entityManager->createEntity();
```

Creates an empty [Entity](Entities). The returned object is essentially the Entity ID, but provides useful manipulation methods (see [Entities](Entities)).

## destroyEntity



## getEntity



## assign

```c++
entityManager->assign<TagComponent>(entity);
// or, if TagComponent constructor has an argument:
entityManager->assign<TagComponent>(entity, "My tag");
```

Creates and assign the given component to the entity.



## components

```c++
auto [tag, transform] = entityManager->components<TagComponent, TransformComponent>(entity);
tag->tag = "new tag";
tranform->setScale({2.f, 2.f});
```

Returns a tuple with all the [components](Components) you asked for.