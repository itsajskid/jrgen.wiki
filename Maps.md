# Maps

JRGEN handles Maps similar to the collections we saw in the last section. Maps have the same challenges as collections with the difference being the possibility of both the key and value types containing parameters.  We show in the following examples that JRGEN can handle these scenarios.

The default type of a Map is a HashMap.  We've shown in the previous section: _Collections_ how to change this behavior.

Generate a plain Map (defaults to Object which defaults to String):

	Map map = jrgenContext.generate(Map.class);
	log.info("map: " + map);

	Output:
	INFO: map: {D0n4p3w5v2M3N6C9G1J6f5=k3s5f2j5A9m6i3o3a3j2R4, 
	j8T3g2A2K9l0f0n5Z1O6o4=z6b9V1V3V3t7f9A6k4G3F3, 
	c3X3N6J0Q8G9m1j4p0M0q2=y3n0v9Q7u1U7K7m6G8V2g5}



As we've described earlier, when an Object is the class type encountered, JRGEN uses a String.

Generate a Map of the lottery numbers (Date, int[])

	Map<Date, int[]> lottery =
	jrgenContext.generate(Map.class, Date.class, int[].class);

	log.info("lottery: " + lottery);

	Output:
	INFO: lottery date: Sat Oct 22 04:22:00 EST 1904, lottery numbers: [7057, 4036, 7040]
	INFO: lottery date: Thu Jul 19 10:16:00 EDT 2012, lottery numbers: [3774, 3479, 4844]
	INFO: lottery date: Wed Jul 26 08:31:00 EDT 1961, lottery numbers: [307, 9811, 95]

Notice the use of the overloaded generate method, which is a convenience method for creating standard maps that contain non-parameterized key/value pairs.

Generate a Map with keys of Set of Date and Arrays of NutritionFacts:

	TypeFactory tf = TypeFactory.defaultInstance();

	JavaType setDateJavaType = tf.constructCollectionType(Set.class, Date.class);
	JavaType mapJavaType = tf.constructParametrizedType(Map.class, Map.class,
	setDateJavaType, tf.constructArrayType(NutritionFacts.class));

	Map<Set<Date>, NutritionFacts[]> dateNFactsMap = (Map<Set<Date>, NutritionFacts[]>)jrgenContext.generate(mapJavaType);

	Output (truncated):

	key: [Thu Jun 06 00:05:00 EDT 1996, Sun Aug 22 10:42:00 EDT 2010, Wed Jan 16 10:33:00 EST 2008], 
	value: [NutritionFacts [calories=4663, 
	caloriesFromFat=9663, 
	servingSize=x2X2u6C0u5y4H2q3u3w7s5, 
	servingsPerContainer=4579, 
	totalFat=617, 
	saturatedFat=6315, 
	monoUnsatFat=1294, 
	polyUnsatFat=2563, 	
	transFat=9627, 
	cholesterol=720, 
	sodium=3146, 
	potassium=503, 
	totalCarb=7453, 
	fiber=1649, 
	sugar=8615, protein=2643],
	NutritionFacts [calories=6153,
	caloriesFromFat=6102, 
	servingSize=O8U6F2L6w4e1H1U3A3b0l9, 
	servingsPerContainer=6783, 
	totalFat=1679, 
	saturatedFat=2164, 
	monoUnsatFat=825, polyUnsatFat=9761, 
	transFat=2323, cholesterol=13, sodium=3335, 
	potassium=7860, totalCarb=3135, fiber=7940, 
	sugar=1044, protein=2933], 
	NutritionFacts [calories=4470, 		
	caloriesFromFat=2133, 
	servingSize=D6C5r9U1X5O0o9S4O2e5X0, 
	servingsPerContainer=3682, totalFat=9573, 
	saturatedFat=4500, monoUnsatFat=9049, 
	polyUnsatFat=2298, transFat=6976, 
	cholesterol=2234, sodium=5851, potassium=120, 
	totalCarb=5793, fiber=9161, sugar=2627, 
	protein=3912]]



Note that the use of the constructParameterizedType method. This is a useful method in the JavaType class that allows you to create encapsulated class types with deep levels of parameters. Also note the output is truncated. For full output you'll have to download and execute the source code if you have not done so already.

As we mentioned in the previous section _Collections_, any user-defined Maps will be similarly resolved, but will not require the use of, or declaration of JavaType.