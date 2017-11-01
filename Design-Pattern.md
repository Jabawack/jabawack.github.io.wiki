[Design Pattern](https://sourcemaking.com/design_patterns)

[CSharpDeisngPatterns](https://github.com/ScottLilly/CSharpDesignPatterns)
***

# Creational Pattern
## Singleton
You might want to use the singleton pattern for classes that use an external resource, and there might be problems if multiple objects try to use that resource at the same time. For example, the file system, a database server, a web service, etc.

Another option is to use a global, or static, class. But that usually leads to bad programming practices. After a while, those classes tend to hold a lot of unrelated information and objects.

This can still happen with singletons, which is why some programmers say singletons are an “anti-pattern” – a bad programming practice.

## Factory Method
...