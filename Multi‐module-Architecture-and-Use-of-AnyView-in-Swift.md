# Introduction

Lemur uses a multi-module architecture. In Swift, this architectural decision has implications on how we structure our views, particularly when dealing with SwiftUI.

SwiftUI, Apple's declarative user interface framework, comes with its own set of challenges when working in a multi-module architecture. SwiftUI requires the type of each view to be known at compile time, which can become a limitation when you want to return different views based on certain conditions. This is where `AnyView` comes into play.

# What is `AnyView`?

`AnyView` is a type-erased wrapper view that can be used to represent instances of different View types. It's an essential tool when dealing with SwiftUI in a multi-module architecture. It allows us to return different views while hiding their actual type. This gives us flexibility in structuring our code in a more modular way, but there are trade-offs which we will discuss later.

# Why Use `AnyView` in Multi-Module Architecture?

In order to achieve a multi module architecture `AnyView` has to be used to maintain a clean separation of concerns between the modules. Each module can define its own views, and we can compose these views together in higher-level modules without needing to know their specific type.

Here's a simple example:

```
public class ViewProvider: PostViewProvider {
    public func listView() -> AnyView {
        return AnyView(PostListView())
    }
    
    public func detailView(postId: String) -> AnyView {
        return AnyView(PostDetailView(id: postId))
    }
}
```
In the example above, `AnyView` allows us to return a concrete view across modules as attempting to return `any View` causes compiler errors when attempting to use a non specialised type.

# Trade-offs of Using AnyView

While `AnyView` gives us a great deal of flexibility, it comes with its own set of trade-offs. `AnyView` creates a level of indirection and can impact SwiftUI's diffing algorithm, making updates less efficient. In turn, this can lead to increased memory usage and potentially slow down your UI if overused. Therefore, while AnyView is a powerful tool for handling complex scenarios, it's essential to use it judiciously to avoid unnecessary performance penalties.