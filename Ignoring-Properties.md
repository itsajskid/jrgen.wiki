# Ignoring Properties

The ObjectMapper class has annotations and methods that allow you to ignore properties when JSON is deserialized into an object. Please refer to the Jackson JSON documentation for examples and directions on how to achieve this.

As with registering and using concrete classes in place of abstract classes, JRGEN provides an alternative. We provide this alternative as a simple means to achieve the same result without use of the ObjectMapper. In the end, you can use whichever method you like, its all a matter of what your preference is.

JRGEN makes use of the class TransientPropertyHandler to provide a means of ignoring properties. Under the hood it uses a plain old HashMap, but provides some convenience methods to make registering properties JRGEN should ignore easier.

	jrgenContext.getSettings().setGenerateUndefined(false);

	Name name = jrgenContext.generate(Name.class);

	strBlder.append("Before Ignoring: ").append(name).append("\n");

	jrgenContext.getTransientPropertyHandler().addProperties(Name.class,
	"salutation",
	"middleName");

	name = jrgenContext.generate(Name.class);

	strBlder.append("After Ignoring: ").append(name).append("\n");

	log.info(strBlder);

	TestCase.assertNull(name.getSalutation());
	TestCase.assertNull(name.getMiddleName());

In the example above, we first generate a Name object just as we have in previous examples. We turn auto-generation of undefined properties off for this example just to get all of the values from a Configuration object as we have seen earlier. The most important code in the example above is the call to the getTransientPropertyHandler() method. This gives us a handle on TransientPropertyHandler reference and allows us to register which properties we want to ignore for which classes. See the javadoc for the TransisentPropertyHandler for further details on its convenience methods available to you.