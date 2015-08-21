# The ObjectMapper and AbstractTypes

## The ObjectMapper

Like JavaType, the ObjectMapper is a Jackson JSON component that JRGEN uses behind the scenes. The ObjectMapper is a crucial piece in that JRGEN relies on it convert the JSON Resource file to Configuration objects, as well as, instantiate the class types and populate them with data (either from Configuration object, through generation, or both). For more information on the ObjectMapper and it's capabilities see the Jackson JSON project's website.

The ObjectMapper instance used by JRGEN can be modified or set the way you like.  You can force JRGEN to use the ObjectMapper instance you want by calling its setter method on the JrgenContext. There are several options available to you with the  ObjectMapper instance you can use, but we have not tested JRGEN with those features enabled, so we cannot predict which options will work or how it will effect any object generation.

## AbstractTypes

Aside from the Collection and Map based examples we've shown previously, abstract types must have a concrete implementation set. If JRGEN encounters an abstract type such an interface or abstract class (neither of which can be instantiated through a constructor) it will throw an exception. Since many developers as best practice use interface or abstract types as properties or variables, there must be a way to handle this.

One popular way of handling this situation is through the use of the Jackson's annotations. While this is very helpful and transparent, a well-known problem with annotations is that they rely on the developer having access to, and being able to modify the source code. This is not always the case.

While the ObjectMapper provides ways of handling abstract types without the use of annotations, JRGEN provides a means of accessing this feature through an abstraction that also provides some features the ObjectMapper does not seemingly have at the time of this writing. This abstraction is called the AbstractTypeHandler, and it can be accessed through JrgenContext.

## JavaBean Properties

By default, the ObjectMapper does not enforce JavaBean naming standards strictly. In some situations this can cause problems. For example, suppose we had a  JavaBean that looks like the following:

	public class NonJavaBeanConventionTest {
		private String AName;
		
		public String getAName() {
			return AName;
		}

		public void setAName(String aName) {
			AName = aName;
		}
	}

The properties in this class do not strictly comply with the JavaBeans naming standard. The ObjectMapper by default will serialize this class in the following way:

	{"aname":"Allan"}

If we tried to use the JRGEN to generate an instance of a NonJavaBeanConventionTest, it will fail. You will get an exception that looks like the following:

	java.lang.IllegalArgumentException: Unrecognized field "AName" (class com.github.jrgen.test.domain.NonJavaBeanConventionBean), not marked as ignorable (one known property: "aname"])

Jackson serializes the properties of a class (java.util.Map in the case of JRGEN) into JSON and then attempts to deserialize the JSON to the proper Java type. The error happens because during deserialization, Jackson finds no property matching "aname" or as we should say in the JavaBean property standard "Aname". 

To solve this issue, you must turn standard JavaBean naming on. For example, you can do the following:

		JrgenContext jrgenContext = new
				JrgenContext().initalizeContext();
		
		//Get the default ObjectMapper instance from JRGEN...
		ObjectMapper mapper = 
				jrgenContext.getAbstractTypeHandler().getObjectMapper();
		
		mapper.configure(MapperFeature.USE_STD_BEAN_NAMING, true);
		
		//Use the ObjectMapper we changed...
		jrgenContext.getAbstractTypeHandler().setObjectMapper(mapper);
		
		NonJavaBeanConventionBean bean = 
				jrgenContext.generate(NonJavaBeanConventionBean.class);
		
		System.out.println(bean);
		
**NOTE:** We did not set the property directly on the ObjectMapper from the getter method because this method returns a new instance each time it is called unless it has been explicitly set by the developer. See the javadoc for further details.

See the next section: _Comprehensive Example – Vending Machine_ for examples on the usage of the AbstractTypeHandler.