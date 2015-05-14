# Immutable Types

While JRGEN can handle immutable types, support for it is very limited and constrained. We hope to provide better support for it in later versions. Here are some rules regarding Immutable Types with JRGEN:

- An immutable type is a class that JRGEN cannot describe. A description is just a list of properties with getter/setter methods that JRGEN can then attempt to generate values for.
- The immutable type must have publicly accessible constructor(s) that allow it to be built.
- A JSON resource file with a configuration must be defined for the immutable type.

The JSON resource file for immutable types differs slightly than the JSON Resource files we have shown in previous examples. The JSON Resource file's data attribute should not name properties, instead it should name zero based indices. Each index represents the position of the constructor argument. For example, "0" would be the first argument of the constructor signature, "1" would be the second (if it exists), etc.

If the immutable type contains several overloaded constructors with varying parameters, JRGEN will choose the constructor with the matching number of arguments. If there exists multiple constructors with the same number of matching arguments, JRGEN will attempt to generate an instance of the immutable type by attempting to instantiate each of those constructors. Whichever constructor leads to a successful instantiation first, will be the constructor used.

Here is an example of what the JSON Resource file should look like when we want to generate an immutable type:

	[
        { 
        	"namespaces" : ["java.io.File"],
        	"data" : {
        		"0" : ["C:\\temp.txt", "/usr/home/temp.txt"]
        	}

        }
	]

Notice that we have a "0" as the name of property. The File class has two constructors that accept a single parameter. There is no pre-determined way to know which constructor was used since we cannot determine the traversal order when getting a list of constructors.





This example shouldn't be unfamiliar.

	//Files are immutable...by the class definition and by JRGEN's
	//inability to describe it.
	File file = jrgenContext.generate(File.class);
	log.info("file: " + file);
	TestCase.assertNotNull(file);
