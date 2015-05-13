# Primitives

JRGEN can handle primitive types as well. You have a couple of options here. You can use the class object of the primitive, or a type wrapper class (which can then be unboxed). Either choice should work fine.

Primitive class:

	int myPrimInt = jrgenContext.generate(int.class);
	log.info("myPrimInt: " + myPrimInt);

	Output:
	INFO: myPrimInt: 7329

Using the type wrapper and primtive is similar with the only difference being that the generate method of the JrgenContext is passed the type wrapper's class object. Earlier examples show how this is done.

**Note: Regardless of which option you choose, JRGEN will always return the Wrapper of the primitive type.**