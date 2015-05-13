# Arrays

JRGEN can also generate arrays of some specified type. It can be a primitive, wrapper, some user-defined type (so long as such type is Java bean), or any type that JRGEN can handle.

Arrays of primitive char:

	char[] charArray = jrgenContext.generate(char[].class);
	log.info("charArray: " +  Arrays.toString(charArray));
	Output:
	INFO: charArray: [5, 2, c, s]

**Note: JRGEN will randomly select sizes of "container" types (arrays, maps, various collection types). You can change this by doing the following:**

	jrgenContext.getSettings().setRandomContainerSize(false);
	jrgenContext.getSettings().setDefaultContainerSize(8);

	char[] charArray = jrgenContext.generate(char[].class);

	log.info("charArray: " +  Arrays.toString(charArray));

	Output:

	INFO: charArray: [o, 1, h, k, a, b, t, u]

Arrays of Date:

	Date[] dateArray = jrgenContext.generate(Date[].class);
	log.info("dateArray: " + Arrays.toString(dateArray));
	Output:
	INFO: dateArray: [Thu Oct 31 15:02:00 EST 1940, Mon Sep 20 06:57:00 EDT 1937, Wed Nov 04 04:02:00 EST 1953]

Arrays of NutritionFacts (user defined type):

	NutritionFacts[] nFactsArray = jrgenContext.generate(NutritionFacts[].class);
	log.info("nFactsArray: " + Arrays.toString(nFactsArray));

	Output:
	INFO: nFactsArray: [
	NutritionFacts [calories=307, 
	caloriesFromFat=9942, 
	servingSize=Y9m8e2W3a2G1Q6J8n3K1J6, 
	servingsPerContainer=964, 
	totalFat=77, 
	saturatedFat=5596, 
	monoUnsatFat=9918, 
	polyUnsatFat=9071, 
	transFat=1674, 
	cholesterol=5841, 
	sodium=6965, 
	potassium=8327, 
	totalCarb=5943, 
	fiber=7116, 
	sugar=1817, 
	protein=2180], 
	NutritionFacts [calories=722, 
	caloriesFromFat=5461, 
	servingSize=G1x5o9l9q4I9u8N1P0d7m0, 
	servingsPerContainer=913, 
	totalFat=5004, 
	saturatedFat=1941, 
	monoUnsatFat=6615, 
	polyUnsatFat=7562, 
	transFat=6947, 
	cholesterol=499, 
	sodium=2717, 
	potassium=7462, 
	totalCarb=4250, 
	fiber=1647, sugar=2901, protein=2991], 
	NutritionFacts [calories=5180, caloriesFromFat=6160, 
	servingSize=F6H4r5Q1S7w4c3p9A0l4b7, 
	servingsPerContainer=1314, 
	totalFat=9601, 
	saturatedFat=709, 
	monoUnsatFat=5320, 
	polyUnsatFat=1302, 
	transFat=5244, 
	cholesterol=2267, 
	sodium=3930, 
	potassium=4128, 
	totalCarb=4945, 
	fiber=9050, sugar=9437, protein=3239]
	]