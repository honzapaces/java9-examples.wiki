# Project Jigsaw
Modules to solve class path problems AKA jar hell and monolithic JDK problems.

Simple module declaration
```
module xyz.honzpaces.module{}
```

Requires
```
module xyz.honzpaces.module{
   requires java.sql
   exports xyz.honzapaces.api
}
```


## Resources
* [Current state of Module system - design overview](http://openjdk.java.net/projects/jigsaw/spec/sotms/)
* [JDK Modularization](http://openjdk.java.net/projects/jigsaw/doc/jdk-modularization.html)
* [https://github.com/AdoptOpenJDK/jdk9-jigsaw](https://github.com/AdoptOpenJDK/jdk9-jigsaw) & [http://openjdk.java.net/projects/jigsaw/quick-start](http://openjdk.java.net/projects/jigsaw/quick-start)

## Related JEPs
* [JEP 200: The Modular JDK](http://openjdk.java.net/jeps/200)
* [JEP 261: Module System](http://openjdk.java.net/jeps/261)
* [JEP 201: Modular Source Code](http://openjdk.java.net/jeps/201)
* [JEP 220: Modular Run-Time Images](http://openjdk.java.net/jeps/220)
* [JEP 260: Encapsulate Most Internal APIs](http://openjdk.java.net/jeps/260)
** Possible braking changes
* [JEP 275: Modular Java Application Packaging](http://openjdk.java.net/jeps/275)
** packaging tools for support java modules
* [JEP 282: jlink: The Java Linker](http://openjdk.java.net/jeps/282)