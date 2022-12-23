### Creating Entities

To create an Entity called X the following can be written:

```java
X = Scene:CreateEntity()
```
### Deleting Entities

To delete an Entity called X the following can be written:

```java
X:Destroy()
```
### Adding Components

To add a Transform component to an Entity called X one may write the following:

```java
X:AddComponent(Component.TRANSFORM, {Position = Vec3:new(0.0, 2.0, 10.0)})
```

The Entity:AddComponent function takes two arguments:

 * The first argument is the type of component to be added.
 * The second argument is a table containing variables used to construct the new component. The table contents depend on the component type, and not all variables need to be specified.

### Getting Components

To retrieve the first Transform component of an Entity X one may write the following:

```java
Component = X:GetComponent(Component.TRANSFORM, 0)
```

The Entity:GetComponent function takes two arguments:

 * The first argument is the type of component to be retrieved.
 * The second argument is the index of the component to be retrieved. The second argument is optional.

### Removing Components

To remove the first Transform component of an Entity X one may write the following:

```java
X:RemoveComponent(Component.TRANSFORM, 0)
```

The Entity:RemoveComponent function takes two arguments:

 * The first argument is the type of component to be removed.
 * The second argument is the index of the component to be removed. The second argument is optional.
