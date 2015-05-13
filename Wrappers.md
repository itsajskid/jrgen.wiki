# Wrappers

In this example, we show how to use JRGEN to generate a value for a basic type or members of a Java-bean. You can generate a simple Integer by doing the following:

    JrgenContext jrgenContext = new JrgenContext().initialize();
    Integer myInt = jrgenContext.generate(Integer.class);
    log.info("myInt: " + myInt);

    Output:
	INFO: myInt: 2887

**Note: The very first line to instantiate and initialize the JRGEN context will be ignored going forward unless there is a need to show some of its many options.**

You can also generate a Date:

	Date myDate = jrgenContext.generate(Date.class);
	log.info("myDate: " + myDate);
	
	Output:
	INFO: myDate: Tue Apr 24 21:02:00 EDT 2001

JRGEN supports the following basic Java Types:

- BigDecimal
- BigInteger
- Boolean
- Byte
- Character
- Date
- Double
- Float
- Integer
- Long
- Object (defaults to String)
- Short
- String

Suppose we have a class named NutritionFacts that has as properties all of the nutritional properties found on a nutrition facts label on food (this class is in the example project). We could have JRGEN generate an instance of that class, and populate it with data for all its properties (which are Wrappers in this case).

	NutritionFacts nFacts = jrgenContext.generate(NutritionFacts.class);
	log.info(nFacts);
	Output:
	INFO: NutritionFacts [calories=4338, caloriesFromFat=1889, 
	servingSize=o1n9A9R9H1o3v5v1T3h4U6, servingsPerContainer=5629, 
	totalFat=5444, 
	saturatedFat=6864, 
	monoUnsatFat=7643, 
	polyUnsatFat=5891, 
	transFat=9459, 
	cholesterol=3062, 
	sodium=6122, 
	potassium=800, 
	totalCarb=8180, 
	fiber=2499, 
	sugar=320, 
	protein=677]

It's very trivial to write code that can generate "junk" data. For some cases that maybe all that is needed. In some situations however, you may need to specify the data you want. JRGEN allows you to specify the data that you want in what we call JSON resources files. This topic is covered in the _User-Defined Data_ section.