# EMA

**EMA** is a library to implement the architecture of an Android app by an easy and confortable way, getting an structured code, testable and maintaneable, and using the patterns recommended by Android Team. The library is based on :

**Kotlin:** The library has been created using Kotlin language.

**Dependency injection:** The dependency injection to provide the app models is based on Kodein modules.

**Navigation patterns:** With the navigation classes provided, you can navigate between screens through the [Navigation Architecture Component](https://developer.android.com/guide/navigation/navigation-getting-started).

**MVVM architecture:** The communication between data providers and visual components is based on MVVM reactive pattern through [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel), using the ***Single State Concept<mark>*** as unique source of truth for view drawing.

**Coroutines:** All concurrency tasks are handle by Kotlin coroutines.

> 
>  ***Single State Concept:***  All dynamic data a screen needs to draw itself, must be saved in an unique object.
> > 




#
