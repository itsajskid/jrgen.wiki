# Collections

You can generate collections like any other type in similar fashion. However, there are a few challenges with collections:

1. Collections are parameterized. They usually have a specified type chosen by the developer. You cannot easily get a class object of some collection that is parameterized. For example, there is no simple way to get a Set<Integer>.class object.
2. Collections are usually assigned to an interface based type (i.e. List, Set, or Collection itself). You cannot instantiate an interface, so a default type as well as the ability to specify a type is needed.

To solve the first issue we need to introduce Jackson's JavaType. JavaType is very similar to a class object we'd get with the standard Java language, except that it provides utilities, features, and other conveniences a standard class object does not.  For example, we can create a JavaType that specifies a Set<Integer> and get back type information if we choose. We show an example of its use below. For more information on JavaType and its many features, consult the Jackson JSON documentation on the web.

For the second issue, the default types are listed below:

| **Collection Type** | **Default Implementation** |
| --- | --- |
| Collection | ArrayList |
| List | ArrayList |
| Set | HashSet |

While the provided defaults will suffice in most cases there are some cases where you prefer a specific implementation. We'll demonstrate how to do this in the examples that follow.

Generate a Collection (default to Object, which defaults to String):

	Collection collection = jrgenContext.generate(Collection.class);
	log.info(String.format("collection type: %s, \ncollection data: %s",
	collection.getClass(), collection));
	
	Output:
	INFO: collection type: class java.util.ArrayList,collection data: [y9I8h5G4e8B2R3t1o8y2A2, r6s0i4j8J3N5T4T7r5r1q5, z3Q9j4w7Y6o6S8x3r8R1t1]

Generate a Set of Date:

	TypeFactory tf = TypeFactory.defaultInstance();
	JavaType javaType = tf.constructCollectionType(Set.class, Date.class);
	Set<Date> dateSet = (Set<Date>) jrgenContext.generate(javaType);
	log.info(String.format("dataSet type: %s, \ndateSet data: %s",dateSet.getClass(), dateSet));

	Output:
	INFO: dataSet type: class java.util.HashSet, dateSet data: [Sun Jun 05 05:59:00 EST 1904, Mon Mar 22 02:27:00 EST 1920, Mon Jun 15 15:41:00 EST 1914]

**Note: You don't have to use the** TypeFactory **class to create a** JavaType **. You can reference the** TypeFactory **through the** ObjectMapper **. Using the** TypeFactory **in such fashion as we have done in the example above is terser. We go into some detail about the** ObjectMapper **later. The** ObjectMapper **is a Jackson specific class. For real in-depth specifics see the Jackson JSON website.**

List of Set which contain NutritionFacts:

	JavaType elementType = tf.constructCollectionType(Set.class, NutritionFacts.class);
	JavaType listType = tf.constructCollectionType(List.class, elementType);
	List<Set<NutritionFacts>> nFactsSetList =
	(List<Set<NutritionFacts>>) jrgenContext.generate(listType);
	log.info(String.format(
        "nFactsSetList type: %s, \nnFactsSetList data: %s",\nFactsSetList.getClass(), nFactsSetList));



**Note: In the example above, we do not show an output because as you can imagine, it's pretty large! If you would like to see the output generated, (not just with this example, but all the examples) you can execute them yourself by downloading the test code.**

In the examples shown above, we use a JavaType for the scenarios where we need parameterized collections. We've also verified the default types. Notice that the JrgenContext has an overloaded generate method that accepts a JavaType. The only detriment to using this method is that a cast is required when assigning its results to typed variables.

Generate a TreeSet of Integer:

	JavaType setOfIntegerJavaType =
	tf.constructCollectionType(Set.class, Integer.class);
	jrgenContext.getAbstractTypeHandler()
		.registerAbstractType(Set.class, TreeSet.class);
	Set<Integer> intSet = (Set<Integer>) jrgenContext.generate(setOfIntegerJavaType);
	log.info(String.format("intSet type: %s, \nintSet data: %s", intSet.getClass(), intSet));

	Output:
	INFO: intSet type: class java.util.TreeSet,
	intSet data: [5103, 5979, 6539]



Notice that the class type is now a TreeSet, and the integers are in their natural order.

Also notice in the example above, we used the AbstractTypeHandler to notify JRGEN to use a TreeSet instead of the default HashSet. We could have easily used the TreeSet class instead of the Set class in the constuctCollectionType method, but that would not change the default. We'd have to use the same JavaType each time we want a TreeSet of integers or create a new JavaType for a TreeSet of some other type.

Any user-defined types that contain Collections will be resolved similar to the examples above automatically (no creating JavaType).