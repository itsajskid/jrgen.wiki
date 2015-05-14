## JSON Resource Files

You need to be familiar with JSON to utilize this option. JRGEN will by default look for JSON Resource Files in a directory named "jrgen-resources" in the root of the classpath. You can change this in the settings by doing the following:

	//remove default
	jrgenContext.getSettings().getResources().clear();

	//Changes the default
	jrgenContext.getSettings().getResources().add(new URI("/data"));
	
	//YOU MUST REINITIALIZE THE CONTEXT WHEN CHANGING RESOURCES
	jrgenContext.initialize();



You can also add additional locations. You are not bound to one location. Also, the resources property is a Set<URI>. Since it accepts URIs, the URIs can be anywhere with respect to the URI rules regarding valid URIs syntax. See the URI class for further details. If you are adding locations or changing the default location, you must call the initialize method of the JrgenContext again. You can avoid this by passing in your customized Settings object at construction, but if you choose to change the URIs of the resource files later, you will have to re-initialize the context.







What does a JSON Resource file look like? Below is an example:



A JSON Resource file must always start with array braces. The elements of the array must be an object (map). The object must have the following properties:

	[
		{
		"namespaces" : 
	["com.github.jrgen.example.domain.NutritionFacts"],
		"data" : {
			"servingSize" : ["1 bar", "1 bag", "1 package", "4 oz."]
			}
		}
	]

- namespaces - this is an array of classes to which the data (described below should be applied).
- data - this is the actual data that will be chosen at random at by JRGEN. The data property must be an object with properties that are arrays. The property names must match the property names of the class. You can have a null value among the values in the array. Simply write null as is with no quotes.

The types must match the property's type (or be convertible). Consult the JSON specification for more information about types.

You can specify as many JSON Resource files as you want. You can also keep all the configurations in a single JSON Resource file if you like. They need to be part of the same array and comma separated. For example:

	[
		{
	 		"namespaces" : ["com.github.jrgen.example.domain.NutritionFacts"],
			"data" : {
				"servingSize" : ["1 bar", "1 bag", "1 package", "4 oz."]
			}
		},
		{
			"namespaces" : ["com.github.jrgen.example.domain.Product"], 
			"data" : {
				"cost" : [1.75, 1.00, 1.25, 0.75]
			}
		}
	]

Please take a look at the example code for a more complete JSON Resource file.

## Settings

For primitive types, you can simply use the Settings class to adjust the minimum and maximum values to get data within a certain range. All the number types have minimum and maximum values. Strings can be adjusted as well by specifying the length and what character types are included.

We strongly encourage you to use the Settings class for primitive and wrapper types. Using the JSON Resource file to specify primitives does not produce consistent results.

The Settings class has several options available to specify what data gets generated. Consult the Javadoc for a complete listing. Some examples are listed below.

### String and Character Settings

You can change the way JRGEN generates Characters and Strings using the following options in the examples below:

	//No alphas
	settings.setAlphaUsed(false);
	settings.setDigitsUsed(true);
	settings.setSpecialsUsed(true);

	String noAlpha = jrgenContext.generate(String.class);
	log.info("noAlpha: " + noAlpha);
	TestCase.assertFalse(StringUtils.isAlpha(noAlpha));

	//No digits
	settings.setAlphaUsed(true);
	settings.setDigitsUsed(false);
	settings.setSpecialsUsed(true);

	String noDigits = jrgenContext.generate(String.class);
	log.info("noDigits: " + noDigits);
	TestCase.assertFalse(StringUtils.isNumeric(noDigits));

	//change the default length
	settings.setDefaultStringLength(5);
	String strOfFiveLength = jrgenContext.generate(String.class);
	log.info("strOfFiveLength: " + strOfFiveLength);
	TestCase.assertTrue(strOfFiveLength.length() == 5);

The Settings properties that are being changed above are pretty self-explanatory. Unlike the previous sections, we will omit the output. You can run the examples yourself if you want to see the output.

### Numbers

	settings.setMinIntValue(-1000);
	settings.setMaxIntValue(-1);
	int negNum = jrgenContext.generate(int.class);
	log.info("negNum: " + negNum);
	TestCase.assertTrue(negNum < 0);
	
	settings.setMinFloatValue(-1000.5f);
	settings.setMaxFloatValue(0.00001f);
	float negFloat = jrgenContext.generate(float.class);
	log.info("negFloat: " + negFloat);
	TestCase.assertTrue(negFloat <= 0.00001f);



As mentioned above all number types have a minimum and maximum value setting. You can change these to any values you like, so long as the minimum is less than or equal to the maximum. Since all the numbered type settings are similar, we will omit examples of each. The examples above should give you a general idea how to change the setting for the number type(s) you wish to generate.

### Object Generation

You can change how objects are generated by modifying the options shown in the examples below. Again, we do not show the output generated.

	//set the resource location...
	settings.getResources().clear();
	settings.getResources().add(new URI("/myresources/myresources.json"));
	jrgenContext.initalizeContext();
	
	//Will generate all nutrition facts properties, from configuration
	//first, then automatically.
	NutritionFacts nFacts = jrgenContext.generate(NutritionFacts.class);
	log.info("nFacts: " + nFacts);

	//Turn off generation from undefined properties in the configuration
	//file. Only properties defined in the configuration will be defined.
	settings.setGenerateUndefined(false);
	nFacts = jrgenContext.generate(NutritionFacts.class);
	log.info("nFacts: " + nFacts);

When a JSON Resource file that contains the information needed to create a Configuration is present, JRGEN will use that information to generate an instance of that object populated with the data defined in the Configuration. It is possible that the Configuration that was created does not have certain properties defined (as dictated by the JSON Resource file). When this happens by default, JRGEN will try to generate a value for that property.

In some cases, generation of undefined properties may not be what you want. The example above shows how to turn this off. When this setting is turned off, only properties defined in the JSON Resource file (which ultimately becomes a Configuration) will have values when the respective class is generated. Properties that are not defined will have their default values according to Java default value rules.

	//We force an empty collection, array, or map.
	settings.setRandomContainerSize(false);
	settings.setDefaultContainerSize(0);

	//Will return an empty collection, array or map.
	Integer[] nullList = jrgenContext.generate(Integer[].class);
	log.info("nullList: " + Arrays.toString(nullList));
	TestCase.assertNotNull(nullList);

	//We want a null value instead of a collection, array, or
	//map that contains no elements.
	settings.setNullOnEmptySet(true);
	nullList = jrgenContext.generate(Integer[].class);
	log.info("nullList: " + nullList);
	TestCase.assertNull(nullList);

In this example, we show how you can have JRGEN return a null value instead of an empty list. If you have JRGEN generate a randomized Collection, Array, or Map, it is possible for that generated structure to be empty. The example above illustrates how to get a null value instead of an empty structure.

	//Getters and Setters maybe present...so we turn off auto generation
	settings.setGenerateUndefined(false);
	
	//By default notNull is turned off...will get back a null reference.
	SimpleDateFormat sdf = jrgenContext.generate(SimpleDateFormat.class);
	log.info("isNotNull OFF. Generated SimpleDateFormat: " + sdf);
	TestCase.assertNull(sdf);
	
	//Turn on isNotNull...Jrgen will attempt to create a reference.
	settings.setNotNull(true);
	sdf = jrgenContext.generate(SimpleDateFormat.class);
	log.info("isNotNull ON. Generated SimpleDateFormat: " + sdf);
	TestCase.assertNotNull(sdf);

By default, when JRGEN cannot handle the type that it is asked to generate a null value is returned. In the example above, we change this setting so that JRGEN will return to us an instance of the object even if it cannot generate one with prepopulated data.

This feature should be used with great care, as an object must have a default constructor defined.
