# Enumeration Types

JRGEN can handle Java enumeration types as well. However, unlike some of the previous examples, enumeration types are not generated, since that cannot be done. JRGEN inspects enumerations, randomly selects one of them, and then returns it to the caller.

Generating an enum called Category:

	Category category = jrgenContext.generate(Category.class);
	log.info("category: " + category);
	Output:
	INFO: category: PASTRIES