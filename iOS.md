## Code Convention

> raywenderlich-style-guide-guide

[raywenderlich/swift-style-guide](https://github.com/raywenderlich/swift-style-guide)

## Table of Contents

- [Correctness](https://github.com/raywenderlich/swift-style-guide#correctness)
- [Using SwiftLint](https://github.com/raywenderlich/swift-style-guide#using-swiftlint)
- [Naming](https://github.com/raywenderlich/swift-style-guide#naming)
    - [Prose](https://github.com/raywenderlich/swift-style-guide#prose)
    - [Delegates](https://github.com/raywenderlich/swift-style-guide#delegates)
    - [Use Type Inferred Context](https://github.com/raywenderlich/swift-style-guide#use-type-inferred-context)
    - [Generics](https://github.com/raywenderlich/swift-style-guide#generics)
    - [Class Prefixes](https://github.com/raywenderlich/swift-style-guide#class-prefixes)
    - [Language](https://github.com/raywenderlich/swift-style-guide#language)
- [Code Organization](https://github.com/raywenderlich/swift-style-guide#code-organization)
    - [Protocol Conformance](https://github.com/raywenderlich/swift-style-guide#protocol-conformance)
    - [Unused Code](https://github.com/raywenderlich/swift-style-guide#unused-code)
    - [Minimal Imports](https://github.com/raywenderlich/swift-style-guide#minimal-imports)
- [Spacing](https://github.com/raywenderlich/swift-style-guide#spacing)
- [Comments](https://github.com/raywenderlich/swift-style-guide#comments)
- [Classes and Structures](https://github.com/raywenderlich/swift-style-guide#classes-and-structures)
    - [Use of Self](https://github.com/raywenderlich/swift-style-guide#use-of-self)
    - [Protocol Conformance](https://github.com/raywenderlich/swift-style-guide#protocol-conformance)
    - [Computed Properties](https://github.com/raywenderlich/swift-style-guide#computed-properties)
    - [Final](https://github.com/raywenderlich/swift-style-guide#final)
- [Function Declarations](https://github.com/raywenderlich/swift-style-guide#function-declarations)
- [Function Calls](https://github.com/raywenderlich/swift-style-guide#function-calls)
- [Closure Expressions](https://github.com/raywenderlich/swift-style-guide#closure-expressions)
- [Types](https://github.com/raywenderlich/swift-style-guide#types)
    - [Constants](https://github.com/raywenderlich/swift-style-guide#constants)
    - [Static Methods and Variable Type Properties](https://github.com/raywenderlich/swift-style-guide#static-methods-and-variable-type-properties)
    - [Optionals](https://github.com/raywenderlich/swift-style-guide#optionals)
    - [Lazy Initialization](https://github.com/raywenderlich/swift-style-guide#lazy-initialization)
    - [Type Inference](https://github.com/raywenderlich/swift-style-guide#type-inference)
    - [Syntactic Sugar](https://github.com/raywenderlich/swift-style-guide#syntactic-sugar)
- [Functions vs Methods](https://github.com/raywenderlich/swift-style-guide#functions-vs-methods)
- [Memory Management](https://github.com/raywenderlich/swift-style-guide#memory-management)
    - [Extending Object Lifetime](https://github.com/raywenderlich/swift-style-guide#extending-object-lifetime)
- [Access Control](https://github.com/raywenderlich/swift-style-guide#access-control)
- [Control Flow](https://github.com/raywenderlich/swift-style-guide#control-flow)
    - [Ternary Operator](https://github.com/raywenderlich/swift-style-guide#ternary-operator)
- [Golden Path](https://github.com/raywenderlich/swift-style-guide#golden-path)
    - [Failing Guards](https://github.com/raywenderlich/swift-style-guide#failing-guards)
- [Semicolons](https://github.com/raywenderlich/swift-style-guide#semicolons)
- [Parentheses](https://github.com/raywenderlich/swift-style-guide#parentheses)
- [Multi-line String Literals](https://github.com/raywenderlich/swift-style-guide#multi-line-string-literals)
- [No Emoji](https://github.com/raywenderlich/swift-style-guide#no-emoji)
- [No #imageLiteral or #colorLiteral](https://github.com/raywenderlich/swift-style-guide#no-imageliteral-or-colorliteral)
- [Organization and Bundle Identifier](https://github.com/raywenderlich/swift-style-guide#organization-and-bundle-identifier)
- [Copyright Statement](https://github.com/raywenderlich/swift-style-guide#copyright-statement)
- [Smiley Face](https://github.com/raywenderlich/swift-style-guide#smiley-face)
- [References](https://github.com/raywenderlich/swift-style-guide#references)

## Mark Comment 순서

1. IBInspectable
2. IBOutlet
3. Properties
4. Lifecycle
5. IBAction
6. Methods - setup, configuration
7. Objc