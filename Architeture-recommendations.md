# ARCHITECTURE RECOMMENDATIONS

Here we give some recommendation to create robust, maintenable and testable apps by a quickly and confortable way.

## <a name="ema-architecture_divide">DIVIDE THE APP IN ANDROID MODULES</a>

To have the code better organized and avoid coupling, we recommend divide the app in the following modules, each one with its own responsability:

|     Modules  | Description  | Library Type  |
|:-------------:|:------------:|:-------------:|
| **DOMAIN**|It contains the business models, use cases and repository abstractions, so all business logic happens in this module.|Kotlin|
| **DATA**|Here are the implementation of repositories,so all the third parties used for that purpose should be implemented here.|Android|
| **COMMON**|All common resources that can be used for app/data/injection modules should be go here. For example: string resources, extension files for android framework, icons, etc.|Android|
| **INJECTION**|The binding between domain and data layer for implementation should be done here. This is the module the app will use to get the dependencies, this way, we achieve decoupling the dependency between app module and data module.|Android|
| **APP** |It is implemented by EMA features (Activity/Fragment, ViewModels,States)|Application|

* **Module dependencies (Vertical):**

|              	 |**DOMAIN MODULE**|**DATA MODULE**|**COMMON MODULE**|**INJECTION MODULE**|**APP MODULE**|
| :-------------: |:---------------:|:------------:|:----------------:|:-----------------:|:-------------:|
| DOMAIN MODULE 	 | 					  |              X|                X|                   X|              X|
| DATA MODULE     |					  |               |                 |                   X|               |
| COMMON MODULE 	 | 					  |              X|                 |                   X|              X|
| INJECTION MODULE| 				  |               |                 |                    |              X|
| APP MODULE		 | 					  |               |                 |                    |               |



## <a name="ema-architecture_base_classes">CREATE BASE CLASSES</a>

Its a good approach create base classes which extends from **EMA** classes, this way, the developer can **add custom features to the fragment/activities/viewmodel/navigator** used in the application, and simplify the development.

Example:

~~~kotlin
abstract class BaseFragment<S : EmaBaseState, VM : BaseViewModel<S, NS>, NS : EmaNavigationState> : EmaFragment<S, VM, NS>() {

    override fun injectFragmentModule(kodein: Kodein.MainBuilder): Kodein.Module = generateFragmentModule(this)

    override val fragmentViewModelScope: Boolean = true

    override fun onStateError(error: Throwable) {
         when (error) {
            is SessionException -> onSessionException(error)
            is BadRequestException -> onBadRequestException(error)
            is NoInternetException -> onNoInternetException(error)
            is InvalidCredentialsException -> onInvalidCredentialsException(error)
            is TimeoutException -> onTimeoutException(error)
            is InternalServerException -> onInternalServerException(error)
            is IllegalArgumentException -> onInternalServerException(error)
            else -> {
                if (!onError(error))
                    onInternalServerException(error)
            }
        }
    }

    override fun onStateLoading(data: EmaExtraData) {
        onLoading(data)
    }

    override fun onStateNormal(data: S) {
       onNormal(data)
    }

    abstract fun onLoading(data: EmaExtraData)

    abstract fun onNormal(data: S)

    abstract fun onError(error: Throwable): Boolean

    override fun onNavigation(navigation: EmaNavigationState) {
        super.onNavigation(navigation)
        context?.let {
            val hideKeyboard: InputMethodManager = it.getSystemService(Context.INPUT_METHOD_SERVICE) as InputMethodManager
            view?.let { view ->
                hideKeyboard.hideSoftInputFromWindow(view.windowToken, 0)
            }
        }
    }
}
~~~
In this case we create this abstract class to handle some **common features for fragment implementation** like **fragment injection** or **view model scope**, as well,  we **override the state functions**  to apply default behaviours in ***[onStateNormal],[onStateError],[onStateLoading]*** if it are needed.

For example you can see we define a **hide keyboard behaviour** every time a navigation is done, or **handle common errors** every time a **ViewModel** notify an error.

For these reasons is good to **create abstract base classes extending from EMA classes** to modify **common behaviours in the future** if it is needed.

     

## <a name="ema-architecture_naming">NAMING CONVENTIONS</a>

* **Icons should be named  by  *ic_*feature_name***:
	- Where ***feature*** is the feature the icon belongs.
	- Where ***name*** is the name of the icon.
	
	Example: ic_login_user

* **Layout should be named by view_feature:**
	- Where ***view*** is the context type which layout is bounded.
	- Where ***feature*** is the feature the layout belongs.
	
	Example: fragment_login, activty_login.
	
* **ID's for layout view should be name by *viewFeatureName*:**
	- Where ***view*** is the view type initials.
	- Where ***feature*** is the feature the layout belongs.
	- Where ***name*** is the name we assign to the ID
	
	Example: etLoginPassword (for EditText) / ivLoginUser (for ImageView)
	
* **The feature classes (View,ViewModel,State,Navigator) should be named:**
	- **For activities/fragment by *feature*View*Type*.**
		- Where ***feature*** is the feature the class belongs.
		- Where ***type*** is the context type.
		
		Example: LoginViewFragment
		
	- ***For view models by featureViewModel:***
		- Where ***feature*** is the feature the class belongs.
		
		Example: LoginViewModel
		
	- ***For view models by featureState:***
		- Where ***feature*** is the feature the class belongs.

		Example: LoginState
		
	- ***For navigator by featureNavigator:***
		- Where ***feature*** is the feature the class belongs.

		Example: LoginNavigator
		


* **Interfaces implementation should be named by ImplementationDescriptionInterface:**
	- Where ***ImplementationDescription*** is the name of the implementation.
	- Where ***Interface*** is the name of the interface
	
	Example: Interface -> Repository 
			  Implementations -> ApiRepository/DBRepository/CacheRepository
			  
* **Use cases should be named by sufix UseCase:**
	
	Example: GetUserUseCase / SaveUserUseCase

* **Create setup methods for view programatic setup:**

	Example:
	
	~~~kotlin
	override fun onInitialized(viewModel: EmaHomeViewModel) {
        setupButtons(viewModel)
        setupDialog(viewModel)
	}
   
	fun setupButtons(viewModel:EmaHomeViewModel){
     /// BUTTONS ASSIGNATION LISTENERS AND VALUES
	}
   
	fun setupDialog(viewModel:EmaHomeViewModel){
     /// DIALOG ASSIGNATION LISTENERS AND VALUES
	}
	~~~	

## <a name="ema-architecture_styles">USE STYLES</a>

It recommendable use always an style every time you declare a ***TextView, Button*** or every view types which has a custom design to achieve a maintenable look and feel, if some design approach changes in the future, the developer only has to change the style. 

The style only should implements attributes as color, size, font, padding and **NOT** aspects relative to the view arounds them like margin attributes.

## <a name="ema-architecture_dimens">CREATE DIMENS ONLY WHEN NEEDED</a>

For layout design its no recommendable use dimens attributes for every margin between values, it spends a developer time that normally doesn`t give added value. Create dimens only for common values that apply generally for all layout, for example a padding for screen sides that applies to all fragment designs.
	
## <a name="ema-architecture_repositories">REPOSITORIES MUST BE ONLY ACCESSED INSIDE AN USECASE</a>

The repositories should be accessed directly. It must be accessed thorough an UseCase. This way all the logic applied to obtain some kind of data can be reusable.

