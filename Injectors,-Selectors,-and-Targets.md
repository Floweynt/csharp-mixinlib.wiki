# Injectors, Selectors, and Targets
Classes annotated with mixins are able to inject code into the specified target classes. But how exactly do you tell MixinLib where and how to inject? The answer is a combination of `[Target]`, `[At]` and `[Injector]` attributes.

## Method Targeting
First, MixinLib must figure out the method to inject into in the target class (the "injectee"). MixinLib goes through the following steps:
1. Looks for methods annotated with an attribute derived from `[Injector]` (this will be explained later). 
2. Scans for all `[Target]` annotations. Each `[Target]` annotation is initialized with a method name, and optionally, method parameters. 
3. Looks for methods matching the specific named in the injectee. Optionally, if parameter types are specific, those are matched (an exact match is required)

For example:
```cs
class Foo
{
    void foo() {}    // selected by (1)
    void foo(int) {} // selected by (1) and (2) 
    void bar(int) {} // selected by (3)
}

[Mixin(typeof(Foo))]
class FooMixin
{
    [Target("foo")] // (1)
    /* omitted */

}