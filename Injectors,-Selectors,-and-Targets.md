# Injectors, Selectors, and Targets
Classes annotated with mixins are able to inject code into the specified target classes. But how exactly do you tell MixinLib where and how to inject? The answer is a combination of `[Target]`, `[At]` and `[Injector]` attributes.

## Method Targeting
First, MixinLib must figure out the method to inject into in the target class (the "injectee"). MixinLib goes through the following steps:
1. Looks for methods annotated with an attribute derived from `[Injector]` (this will be explained later). 
2. Scans for all `[Target]` annotations. Each `[Target]` annotation is initialized with a method name, and optionally, method parameters. 
3. Looks for methods matching the specific named in the injectee. Optionally, if parameter types are specific, those are matched (an exact match is required)

Example:
```cs
class Foo
{
    void foo() {}        // selected by (1)
    void foo(int) {}     // selected by (1) and (2) 
    void bar(Foo rhs) {} // selected by (3)
}

[Mixin(typeof(Foo))]
class FooMixin
{
    [Target("foo")]              // (1)
    /* omitted */
    [Target("foo", typeof(int))] // (1)
    /* omitted */
    [Target("bar", "Foo")]       // (3), resolves "Foo" -> typeof(Foo)
    /* omitted */
}
```

## Selectors
Now that MixinLib has a collection of methods to inject into, it must determine where to inject. This is done using the `[At]` family of attributes (note: you must never use the `[At]` attribute directly!).
MixinLib goes through the following steps:
1. Each method is turned into a list of CIL instructions
2. For each instruction, the processor for the specific `[At]` instruction is invoked
3. Shifts and ordinals are processed
4. Each targeted instruction is stored

A disassembler is a useful tool in choosing good selectors!

Builtin selectors can be found [TODO: link]

Example:
```cs
/* ... */
void func() 
{
    // <- [AtHead]
    int a = 
        4 // <- [AtLoadConstant(4)]
    ;

    return; // <- [AtTail], [AtReturn]
}
```

If something misbehaves, enable debug output to see method disassembly and selected opcodes.

## Injectors
Injectors transform a target method's CIL instructions.

The simplest one is the `[Inject]`. The Inject simply inserts a call to your injection body method before the selected instruction. You can return from the injectee method by using the `CallbackInfo(Return)` parameter.

Builtin injectors can be found [TODO: link]