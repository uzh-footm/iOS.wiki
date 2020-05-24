# Architecture

When it comes to choosing the architecture for an iOS application, these are the usual suspects:
* [MVC](https://developer.apple.com/library/archive/documentation/General/Conceptual/DevPedia-CocoaCore/MVC.html) (Model View Controller)
* [MVVM](https://www.objc.io/issues/13-architecture/mvvm/) (Model View ViewModel)
* [MVVM-C](https://khanlou.com/2015/10/coordinators-redux/) (Model View ViewModel) - current standard, also used in Betterpick
* [VIPER](https://www.objc.io/issues/13-architecture/viper/) (View, Interactor, Presenter, Entity, and Routing) - a bit overkill for small to mid sized apps 🙂

**MVC** (also know as MassiveViewController) is the default option that Apple still recommends. However, this approach has been rather outdated compared to the others. It is true, that MVC is the simplest and also requires the least amount of code, however it makes the code very hard to test. Essentially, you don't have clear rules on how to separate business logic from the UI / data layer.

This is where **MVVM** comes in. MVVM Defines a ViewModel which is owned by the ViewControllers. This ViewModel updates the data layer and notifies the ViewController whenever it needs to redisplay something. This approach already gives us better Testing capabilities because the ViewControllers are only required to display the UI / present new controllers. Thus, all the network requests / data operations are separated.

However, the ViewControllers still have too much responsibilities. Namely, each ViewController should be able to live without knowing the context of other ViewControllers around itself. So a ViewController shouldn't be able to present a new ViewController directly. The presentation logic is moved to a *Coordinator*. **MVVM-C** allows the coordinators to decide on the Navigation / presentation hierarchy. The Coordinators *own* their ViewControllers and VCs can then later delegate back to the Coordinators that some action happened. If the Coordinator decides that this action should push a new ViewController, it does so. The action triggering ViewController doesn't know about this at all. 


> To be fair, obeying the rules of these architectures is not something you would want to do 100% of the time. For example, you could also create ViewModels for each `TableView` cell. However this would introduce a lot of unnecessary complexity to the code and in most simple cases it wouldn't help at all. In our project, the tableView cells didn't posess that much information, or didn't have to adapt dynamically to various user interactions so the ViewModels were left out. 

This covers our motivation for choosing MVVM-C.