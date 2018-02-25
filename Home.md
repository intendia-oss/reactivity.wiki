Welcome to the reactivity wiki! Reactivity is a port of [GWTP](https://github.com/ArcBees/GWTP), the final goal is to make it a reactive friendly MVP library, but before that, I want to clean up some old APIs and avoid the necessity of code generation (as much as possible 😉). 

There is an important premise, this lib depends directly on [Dagger](https://google.github.io/dagger/) (IoC) and [RxJava](https://github.com/ReactiveX/RxJava) (Async). I hope (in my projects it's true 😬) this will simplify the library implementation and usage. 
* **Dagger** is used because IoC is almost mandatory for big projects and dagger 2 uses code generation which is GWT friendly. 
* **RxJava** is used because I really think that presenters behaviors definitions are much richer and descriptive using reactive code like the one RxJava exposes. Also, until you get forced to use RxJava, you can unify all callbacks strategies using RxJava (like browser events, widgets events, requests, timers… anything that responds with callback, promises or any kind of async response), and this end up being super handy because you can finally mix all those async (or maybe sync but callback based, yep this happens a lot too). So just to be clear, *DO NOT EVER* create a functional interface if you are going to use reactivity, all callback/async action should be a RxJava type. 

##  Differences with GWTP
In general, the idea is exactly the same. There are Places that reveal Presenters which has a View. The Presenter may have a parent or may reveal a child in a slot.

### Proxy
This has a lot of logic in GWTP, it was generated and is responsible for the async loading of the presenter and to bind events that should listen before the presenter is loaded. The first thing I realized was that it has part of the place reveal logic, all this logic should be in the PlaceManager so I move it to the PlaceManager. After some refactoring the Proxy end up as an async wrapper for the presenter, with the premises of this project this means ```Single<P extends Presenter>```.

### Place
In GWTP this is quite coupled with ```Proxy```, it was auto-generated from the annotations of the Proxy. I want to remove the GWT generators, and in this process, I concluded that the APT is not needed either. So now instead of an annotation you just need to instantiate a Place in the ```Proxy``` constructor.
```java
public static class MyProxy extends Proxy<HomePresenter> {
    @Inject MyProxy(Provider<HomePresenter> p) { super(p, new Place(NameTokens.homePage)); }
}
```

### UiHandlers
UiHandlers to the view with the presenter makes no sense IMO. This lib depends on RxJava, so if you need a back-communication between the view and the presenter you just need to expose an ```Observable``` in the View. This ends up being even better bc this encourage an event best-practice API instead of a command handler. I.e. instead of ```void UiHandler.goEditUser(User user)``` method you will expose the ```Observable<User> View.rowClicked()``` method.

### Reveal based on EventBus
It was a good solution, but after some refactoring, I realized that it was not needed anymore. ```PlaceRequestInternalEvent``` was used to find the place to be revealed, all proxies subscribe to it and reveal itself if matches the with the ```PlaceRequest```. Now all the logic is in the ```PlaceManager``` and this includes the list of all available ````Places```, so now the ```PlaceManager``` iterate over all available the places and check if it matches, no event bus involved.


