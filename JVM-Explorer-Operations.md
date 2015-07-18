### JVM Explorer Logger:

1) **JVM connect**: local or remote _(Java Agent)_  
2) **Find type**: `Java_class_bytecode` in JVM  
3) **Log method**: add method logging to `Java_class_bytecode` _(ASM library)_  
4) **Retransform type**: inject `Java_class_bytecode_v2` back to JVM _(Java Instrumentation)_  


### JVM Explorer Editor:

5) **JVM checkout**: extract Java classes from JVM to `jvm.jar`  
6) **SVN checkout**: `Java_class_source_code` _(class changes, change annotations)_  
7) **Edit type**: `Java_class_source_code`  
8) **Compile type**: javac + `jvm.jar` + `Java_class_source_code` = `Java_class_bytecode_v3`  
9) **Redefine type**: inject `Java_class_bytecode_v3` to JVM _(Java Instrumentation)_  

![JVM Explorer Operations](http://2.bp.blogspot.com/-y9NqAmAcvvQ/VaWFb7MsVvI/AAAAAAAACF8/SZciUqsA5qM/s1600/In-the-Future-Screens-Will-Correct-Our-Eyesight-Not-Glasses-or-Contacts-452117-2.jpg)

### Links:

[http://mikelaud.blogspot.com/2015/07/jvm-explorer-operations.html](http://mikelaud.blogspot.com/2015/07/jvm-explorer-operations.html)