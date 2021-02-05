## Basic Registration

By default, all registrations result in a new instance being created every time the type is resolved. See [Lifecycle Management](#Lifecycle-Management) for more on this.

All registrations below result in the same behaviour. Resolving `container.Resolve<FrenchPress>` will create a new instance of `FrenchPress`.

```c#
//Register FrenchPress as FrenchPress
container.Register<FrenchPress>();

container.RegisterType(typeof(FrenchPress));

//Register an expression that executes to create a FrenchPress
container.RegisterExplicit<FrenchPress, FrenchPress>(c => new FrenchPress());
```

To expose a type's interface, register as follows. Resolving `container.Resolve<IBrewEquipment>` will create a new instance of `FrenchPress`.

```c#
//Register a FrenchPress as IBrewEquipment
container.Register<IBrewEquipment, FrenchPress>();

container.RegisterType(typeof(FrenchPress), typeof(IBrewEquipment));

//Register an expression that executes to create a FrenchPress
//as IBrewEquipment
container.RegisterExplicit<IBrewEquipment, FrenchPress>(c => new FrenchPress());
```

### Registering an Instance

There may be times where you want to pass an object instance to the container. This will be resolved as a Singleton.

```c#
var glassPlunger = new FrenchPress();

//Register glassPlunger object as FrenchPress
container.RegisterInstance(glassPlunger);

//Register glassPlunger object as IBrewEquipment
container.RegisterInstance<IBrewEquipment>(glassPlunger);
```



## Lifecycle Management

> :memo: By **default** all registrations are **transient**, resulting in a new instance being created every time the type is resolved.

To register as a Single Instance / Singleton, append `.SingleInstance()`.

```c#
container
  .Register<FrenchPress>()
  .SingleInstance();

container
  .Register<IBrewEquipment, FrenchPress>()
  .SingleInstance();
```



## Named Registrations

>:memo: By **default** only one registration is allowed per container

 The following would result in a `ZenIoc.RegisterException` with the message 'FrenchPress is already registered.'

```c#
container.Register<FrenchPress>();
container.Register<FrenchPress>();
```

To get around this we use **named registrations**

```c#
container.Register<FrenchPress>("SixCup");
container.Register<FrenchPress>("ThreeCup");
```
A named registration overload is available for all the register methods.

See [Resolving Named Registrations](https://github.com/zenmvvm/ZenIoc/wiki/Resolution#conditional--named-resolve)



## Linq Expressions

Linq expressions are a powerful registration tool because they offer alot of flexability and control. The container itself is passed as the input variable, allowing the user to access all the methods in the container. This can be useful to:

*  Register a type with a [named dependency](https://github.com/zenmvvm/ZenIoc/wiki/Registration#named-registrations)
* Selecting [constructors](https://github.com/zenmvvm/ZenIoc/wiki/Registration#constructor-selection)
* Property Injection
* Specify that a dependency lives in a [parent container](https://github.com/zenmvvm/ZenIoc/wiki#child-containers) (if `ResolveShouldBubbleUpContainers` is set to `false` in the `ContainerOptions`)

The linq expression does not affect lifecycle, and the [default rules](https://github.com/zenmvvm/ZenIoc/wiki/Registration#registering-an-instance) apply. Below is a flavour of how to implement the above objectives using `RegisterExplicit`:

```c#
//Registers CoffeeRobot with a named dependency
container.RegisterExplicit<CoffeeRobot, CoffeeRobot>(
  c => new CoffeeRobot(c.Resolve<IBrewEquipment>("plunger"))

//Resolve 2 parameter constructor instead of the
//greediest 3 parameter one  
container.RegisterExplicit<CoffeeRobot, CoffeeRobot>(c => new CoffeeRobot(
  c.Resolve<IBrewEquipment>(), 
  c.Resolve<Water>());
                                
//Property injection
container.RegisterExplicit<CoffeeRobot, CoffeeRobot>(c => new CoffeeRobot(
  new Chemex { FilterPaper = 10 }, //<--
  new FilteredWater()));
                                
//Specify that a dependency lives should be 
//resolved from the Parent container
container.RegisterExplicit<CoffeeRobot, CoffeeRobot>(
  c => new CoffeeRobot(c.Parent.Resolve<IBrewEquipment>())                                                           
```

> :memo: **On Performance** Registering with linq expressions generally results in slower resolution than normal registration. The difference is imperceptible, but if you're resolving thousands at a time, then there will be a small difference.



## Constructor Selection

>:memo: By **default** ZenIoc will use the "Greediest Constructor" to create an object. This is the constructor with the most parameters.

You can override this by specifying which constructor to use. For example, lets say our CoffeeRobot has the following constructors:


```c#
//ZenIoc will default to this one
public CoffeeRobot(IBrewEquipment equipment, Water water, Grinder grinder)

//2 parameters  
public CoffeeRobot(IBrewEquipment equipment, Water water)  

//single parameter  
public CoffeeRobot(IBrewEquipment equipment)
```

To register with the other constructors:


```c#
//2 parameters  
container.Register<CoffeeRobot>(typeof(IBrewEquipment), typeof(Water));

//single parameter  
container.Register<CoffeeRobot>(typeof(IBrewEquipment);
```

Alternatively, you can decorate the CoffeRobot constructor with Attributes:

```c#
//Greediest
public CoffeeRobot(IBrewEquipment equipment, Water water, Grinder grinder)

//ZenIoc will use this flagged constructor
[ResolveUsing]
public CoffeeRobot(IBrewEquipment equipment, Water water)  

//single parameter  
public CoffeeRobot(IBrewEquipment equipment)
```

Finally, one can force register with a specified constructor using [Linq Expressions](https://github.com/zenmvvm/ZenIoc/wiki/Registration#linq-expressions)

## Open Generic Types

Say we have a generic FrenchPress that can be either `Glass` or `Plastic`

```c#
public class FrenchPress<T> { }
```

We can register this as an open generic...

```c#
container.RegisterType(typeof(FrenchPress<>));
```

... and resolve both implementations

```c#
var glassPlunger = container.Resolve<FrenchPress<Glass>>();
var plasticPlunger = container.Resolve<FrenchPress<Plastic>>();
```



## IEnumerable

When we register multiple Types with the same Interface, ZenIoc is capable of resolving these services as an [IEnumerable](http://msdn.microsoft.com/en-us/library/9eekhta0.aspx). The easiest way to register the enumerable is to use `RegisterTypesOf` which will register all implementations of the provided interface, or all inherited members of a provided abstract class. The example below...

```c#
container.RegisterTypesOf<IBrewEquipment>();
```

... is equivalent to the long-hand version below:

```c#
//Register implementations, because more than one, need to name them 
container.Register<IBrewEquipment, FrenchPress>("FrenchPress");
container.Register<IBrewEquipment, Chemex>("Chemex");

//Register the Enumerable
// - order doesn't matter, you can register the Enumerable anywhere
container.Register<IEnumerable<IBrewEquipment>>();

```

You might want to use long-hand if you're only interested in resolving a subset of the implementations, or if you want to name the registrations yourself. By default, `RegisterTypesOf` will name the registrations with their type-name (as illustrated in the example above).



Resolving the Enumerable is easy:

```c#
var equipments = container.Resolve<IEnumerable<IBrewEquipment>>();
```

Enumerables also work with [Smart Resolve](https://github.com/zenmvvm/ZenIoc/wiki/Resolution#smart-resolve) meaning that you don't have to register for ZenIoc to resolve the classes.

