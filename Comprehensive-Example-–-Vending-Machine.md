# Comprehensive Example – Vending Machine

In the final section of this guide, we provide a more detailed explanation about what happens behind the scenes.

Imagine that we had a simulator for vending machine software. Obviously the vending machine software must test a variety of operations with the products it contains. We could use JRGEN to generate pseudo items and begin writing and testing those operations. (This is just an example scenario; we do not provide "vending machine" code in this example.)

Setup our JrgenContext:

	//Change the default JSON Resource URI...
	Settings settings = Settings.getInstance();
	settings.getResources().clear();
	settings.getResources().add(new URI("/myresources/vending.json"));

	//Change the integer generation settings.
	settings.setMinIntValue(0);
	settings.setMaxIntValue(10);

	//Instantiate the JrgenContext...
	jrgenContext = new JrgenContext(settings);

	//Register an abstract type with a concrete type...
	jrgenContext.getAbstractTypeHandler()
        .registerAbstractType(VendingItem.class, VendingProduct.class);

	//Initialize the JrgenContext...
	jrgenContext.initalizeContext();



As we've seen in prior examples, the URI defaults have been changed. Notice that we changed it to a single file. We could have easily used the folder name instead, and by doing so; we can take every single JSON file and attempt to build Configuration objects out of them. There are two potential issues to be aware of when you use folders:

1. The folders can have conflicting configurations defined in the JSON Resource files. Two configurations with the same namespaces (or at least one class defined in two or more configurations) can have differing data sets resulting in one overwriting the other.
2. The folders may contain files with a .json extension which that may not conform to the JSON Resource file conventions. This will break JRGEN.

Any files located in folders that do not have a .json extension will be ignored.

We've already seen examples of setting the minimum and maximum values for number types. If we look at the vending.json JSON Resource file, we will see there are properties for the NutritionFacts class that are undefined. In situations such as this, JRGEN will generate these values by default. We want to change what JRGEN generates so we change the ranges of the integers it generates.

We also get another look at the AbstractTypeHandler. We get a handle on the instance and register an abstract class and a concrete subclass. When JRGEN encounters a property or class it must generate and the type is a VendingItem, it will instantiate a VendingProduct instance, populate that instance, and either assign it to the VendingItem property or simply return the VendingProduct instance it just generated.

Generate an instance of a VendingItem:

	VendingItem v = jrgenContext.generate(VendingItem.class);
	log.info(v);

If we did not register the VendingItem class with AbstractTypeHandler, JRGEN would have broken because it cannot instantiate an instance.

Despite how trivial the example above may seem, there are a lot of actions taking place behind the scenes. While we don't go into all the details of every step, we detail some of the more important ones:

1. JrgenContext attempts to get a description of the VendingProduct class **not** the VendingItem interface. Remember, we registered this with AbstractTypeHandler.
2. The description reveals all the properties and their types for the VendingProduct. Every property in the description has both a getter and setter.
3. If a Configuration object is found for the VendingProduct, it randomly selects the data for each property defined in the Configuration object for VendingProduct. If the property has a Configuration matching it's type, that property is resolved using the Configuration object. This is true of NutritionFacts, a property of VendingProduct.
4. If the setting to generate undefined properties is turned on (which it is by default), then JRGEN will attempt to generate those properties. In the case of NutritionFacts, there are several properties that are not defined in vending.json. Hence, they are auto generated.

