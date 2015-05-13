##Wrappers

In this example, we show how to use JRGEN to generate a value for a basic type or members of a Java-bean. You can generate a simple Integer by doing the following:

    JrgenContext jrgenContext = new JrgenContext().initialize();
    Integer myInt = jrgenContext.generate(Integer.class);
    log.info("myInt: " + myInt);
    
    Output:
    INFO: myInt: 2887

<b>Note: The very first line to instantiate and initialize the JRGEN context will be ignored going forward unless there is a need to show some of its many options.</b>

You can also generate a Date:

    Date myDate = jrgenContext.generate(Date.class);
    log.info("myDate: " + myDate);
    
    Output:
    INFO: myDate: Tue Apr 24 21:02:00 EDT 2001

