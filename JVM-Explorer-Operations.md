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

### Links:

[http://mikelaud.blogspot.ru/2015/07/jvm-explorer-operations.html](http://mikelaud.blogspot.ru/2015/07/jvm-explorer-operations.html)