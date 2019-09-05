
## The basics

**EMA** is based on ***<mark>Single State Concept</mark>***, so if there is a change in configuration or other action that needs an activity/fragment rebuilts, the state will be saved and it will be used to restore the state of the view.

### <a name="ema-state">EMA STATES</a>

**EMA** allows the followings states:

* **NORMAL:** It will be used to set the normal state of the screen, for example the data that is usually shown to the user.

* **LOADING:** It should be used to show an alternative state, for example, when a loading or confirmation dialog is shown to the user.

* **ERROR:** It is used to handle the visual state when an error has been produced.

>
>***The feature can have only one of these states, <mark>passing always through NORMAL state</mark> just before in case of LOADING/ERROR states, this way the NORMAL data state is always drawn if a activity/fragment recreation is launched.***
>
 

The states <mark>must be **data classes** with **invariable** attributes *(val)*</mark> to avoid changes from the view. If they have to be modified, it would be inside ***EmaViewModel*** through **copy operator**. 

They must implement as well **EmaBaseState** class and all its attributes must be **Serializables**

~~~kotlin
data class SampleLoginState(
	val userName:String,
	val password:String,
	val remembered:Boolean
) : EmaBaseState
~~~


### <a name="ema-navigation">EMA NAVIGATION</a>
To handle the navigation between different screens **EMA** has an ***EmaNavigator*** class  based on [Navigation Architecture Component](https://developer.android.com/guide/navigation/navigation-getting-started).

The navigation will be handled by a class where all possible destinations availables will be implemented by an ***EmaNavigationState***. They should be the implementation of a sealed class called Navigation.

~~~kotlin
class LoginNavigator(override val navController: NavController) :
EmaNavigator<LoginNavigator.Navigation> {

    sealed class Navigation : EmaNavigationState {

        object HomeFromLogin : Navigation() {
            override fun navigateWith(navigator: EmaBaseNavigator<out EmaNavigationState>) {
                val nav = navigator as LoginNavigator
                nav.toHomeLoginFromLogin()
            }
        }

        class SettingFromLogin(private val state:SettingsState) : Navigation() {
            override fun navigateWith(navigator: EmaBaseNavigator<out EmaNavigationState>) {
                val nav = navigator as LoginNavigator
                nav.toSettingsFromLogin(state)
            }
        }
        
    private fun toHomeLoginFromLogin() {
        navigateWithAction(R.id.action_loginViewFragment_to_homeViewFragment)
    }
    
    private fun toSettingsFromLogin(state: SettingsState) {
        navigateWithAction(
        		R.id.action_loginViewFragment_to_settingsViewFragment,
        		addInputState(state)
        )
    }
}
~~~
![EMA navigator](https://github.com/babel-cdm/EMA/blob/develop/documentation/EmaNavigator.png)  

It has support for the following features:

* **Back navigation:** 
	
	With ***navigateBack()*** method, it will pop up the last fragment to 	navigate to previous fragment.

* **Navigation based on action IDs or NavDirections:**

	To navigate between different actions you can use:

	* **navigateWithAction**:

		You can set the id of the navigate action from [Navigation Component Graph](https://developer.android.com/guide/navigation/navigation-design-graph).
	 
		~~~ kotlin
		fun navigateWithAction(
	 		@IdRes actionID: Int,		// Graph action ID
	  		data: Bundle?,  			// Bundle to pass data to next screen
	  		navOptions: NavOptions? 	// Nav options
		)
		
	 
	* **navigateWithDirections**
	 
		You can use a ***NavDirections*** object if you are using [Safe Args](https://developer.android.com/guide/navigation/navigation-pass-data#Safe-args) 
	 
	 	~~~ kotlin
		fun navigateWithDirections(
	 		navDirections: NavDirections,	// Nav direction object to navigate
	 		navOptions: NavOptions?			// Nav options
	 	)
    
	
* **Set the default state of the next screen:**

	As we said before, **EMA** is based on states to represent the view, so you can set the state of the new screen before navigate to it with ***addInputState***. You can use it to generate the ***Bundle*** argument in **navigateWithAction** method commented before. 
	
	~~~ kotlin
	fun addInputState(
			emaBaseState: EmaBaseState,	//State of next screen
			inputStateKey: String   	//Key of bunlde in next screen, class name by default
	): Bundle 
	~~~
	
	Example:
	
	~~~ kotlin
	navigateWithAction(R.id.action_login_to_user,addInputState(UserState())
	~~~
	
>
> ***The input state of the new screen <mark>only can be setted if the next screen is a fragment</mark>***
>	

### <a name="ema-usecases">EMA USE CASES</a>

***EmaUseCase*** is where the CRUD data logic should be implemented. It accepts an object as **input** data and return an **output** data.

The main features of ***EmaUseCase*** are:

* **They are always launched in a background thread:**

 You can choose the background thread overriding ***dispatcher*** property. The default one is **Dispatchers.IO**. 
 
 
 [See availables](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-dispatchers/index.html)

* **It receives always an input model and returns an output model:** 

	If the input model is not needed, you should put Unit as parameter.
	
	
	>
	>**Due to EmaUseCases are launched in a background thread, they have to be created inside a Coroutines scope.**
	>


	~~~ kotlin
		
	class LoginUseCase(private val serverRepository: ServerRepository)
 	: EmaUseCase<RequestLoginModel, ResponseLoginModel>() {

    		override suspend fun useCaseFunction(loginRequestModel:RequestLoginModel): ResponseLoginModel {
			val response = serverRepository.login(loginRequestModel)
        		return response
		}
    
    		/// OVERRIDE ONLY IF YOU WANT THE BACKGROUND THREAD. The default is Dispatchers.IO
    		override dispatcher = Dispatchers.Main
	}
	

### <a name="ema-viewmodel">EMA VIEW MODEL</a>

This is one of the most powerfull class of **EMA**, with the ***EmaViewFragment***.

It is the **wrapper of the View State** and allows to manipulate it by a reactive way
sending events to all the views that have been suscribed to it.

All the **presentation logic** of the applicacion should be **implemented in this class**. It <mark>**survives to configuration changes** </mark>so the views binded to it, will maintain the state when fragment/activity is recreated, for example, in a rotation.

These are the main features of ***EmaViewModel***:

* **Set view states:**
	- **Set NORMAL state for the view:**

		With ***updateViewState()*** you can change the current state of the view.
	Inside the body of the function the ***@this*** pointer will give you access to 	the current state of the view, and you will have to **return the new state**, for example with the **copy** operator, due to **EmaStates** should be ***data*** classes.
	
		~~~kotlin
	 	updateViewState(updateView:Boolean) {
            copy(
                		userName = "Sample User Name",
                		remembered = !remembered                    
            )
   		}
  	 	~~~
   
  		The view will be notified with the userName as *"Sample User Name"* and
  		remembered with the opposite value saved before.
	
		>
		> **The argument *updateView* is set up as true by default. If you put the value as false, the internal state 		      > of the view (inside the viewmodel) will be updated, but the <mark>view will not be notified</mark>. This is  		     > useful when you want to save the state of a view, for example a *CheckBox*, which itself changes it visual 		  > state to checked/unchecked and you want retain it if there is a configuration change as rotation without 		     > create an infinite loop.**
		>
		>
		> **Example:**
		>
		>	 
		> **A checkBox has a listener to notify the *ViewModel* the user has checked the button (it is 				>updated to check/uncheck automatically):** 
		>
		> * **The *ViewModel* updates the view with updateViewState()**
		> * **The view is notified and the checkbox is updated again**
		> * **The listener call again ViewModel**
		> * **The *ViewModel* notify the view**
		> * **<mark>INFINITE LOOP !!</mark>**
		>	 	
		> ![EMA navigator](https://github.com/babel-cdm/EMA/blob/develop/documentation/EmaInfiniteLoop.png) 
	
	-  **Set LOADING state for the view:**
		
		With ***loading()*** you can set an alternative state for the view passing ***EmaExtraData*** if it is needed for the alternative data.
		> 
		> ***EmaExtraData*** is ***null*** by default.
		> 
	
		~~~ kotlin
 		loading(
 			EmaExtraData(
 				type:Int,
 				extraData:Any?
 			)
 		)
		
	
	- **Set ERROR state for the view:**

		With ***notifyError*** you can set an error state for the view passing the ***Throwable*** which 		determine the exception to nofity.
	
		~~~ kotlin
		notifyError(exception: Throwable)
		~~~
	
	**States Flow**

	![EMA states](https://github.com/babel-cdm/EMA/blob/develop/documentation/EmaStates.png)



)

* **Send single events:**

   Due to the nature of ***ViewModel***, if a fragment/activity recreation happens, the last **ViewModel State** will be invoked on the view attached.

	>  
	> **For example:**
	> 
	> **If the last state of the ViewModel was the LOADING state, the *onStateLoading()* method of the 	fragment/activity attached will be executed after recreation.**
	> 
	> **To avoid this fact, the developer can use the *sendSingleEvent()* to execute logic that only has like 	a *Toast*, then if a fragment/activiy is recreated, the *Toast* will not be executed again.**
   
    ~~~ kotlin
   	sendSingleEvent(data:EmaExtraData)
    ~~~	
	
* **Launch tasks in background**

	With ***executeUseCase()*** and ***executeUseCaseWithException()*** you will execute all code inside the lambda function in a background thread through coroutines. You could notify ***updateViewState()*** events with no problem because these coroutines are executed in ***Dispatchers.Main*** so you will not receive the exception :

     ~~~ kotlin	
	  android.view.ViewRoot$CalledFromWrongThreadException: 
	  Only the original thread that created a view hierarchy can touch its views.
     ~~~
	 
	
	* **With no exception:** 
	
	~~~kotlin
	executeUseCase{ 
		//THE BLOCK TO HANDLE THE LOGIC IN BACKGROUND THREAD
                   
       val responseLogin  = loginUseCase
                   				.execute(requestLogin)
                   				.await()
       updateViewState()  
       
    }
	~~~
    
	* **With exception handling:**
	 
	~~~ kotlin
	  executeUseCaseWithException(
                {  //THE BLOCK TO HANDLE THE LOGIC IN BACKGROUND THREAD
                   
                   val responseLogin  = loginUseCase
                   							.execute(requestLogin)
                   							.await()
                   updateViewState()  
                },
                {   // THE BLOCK TO HANDLE THE EXCEPTION
                		
                		e ->                      
                    		notifyError(e)
                }
    )
    ~~~
    
    
* **Navigate to other screens**

	To navigate to other screen you can use the ***navigate*** function:

	~~~kotlin
 	navigate(navigationState: EmaNavigationState)
 	~~~

	You have to pass as argument an object that implements ***EmaNavigationState*** interface, it should implemented by a sealed class as you can see in [EMA NAVIGATION](#ema-navigation). This way the developer only could choose the available navigations from the screen, and all the navigation implementation logic is in the same place.


* **Control start lifecyle flow**

	We can access to the start control flow to make the proper logic according to the requeriments. This start flow is attached to the scope of the view model that we explain in [EMA VIEW FRAGMENT](#ema-view).

	- **onStart**

		This method is called every time this fragment/activity attached is created/recreated, so every logic the developer wants to be executed at this time, should be implemented here overriding the method.

		Examples when it is called:
 
		* There is a configuration  change, like rotation.
		* Fragment goes from background to foreground.

		In resume, every time the view is created, the method is called.


	- **onStartFirstTime**

		This method is called only the first time the fragment/activity is created, if there is a recreation due to a configuration change, or the fragments/activities goes from background to foreground, this method is **not** called.

		In resume, the method is called **only** when the fragment/activity is **added to the backstack**.

### <a name="ema-view_fragment">EMA VIEW FRAGMENT</a>

This class handles all the data provided by the [EMA VIEW MODEL](#ema-viewmodel) to show it in the view.

All the view **data assignation** must be done here, as the **binding between** the view **listeners** and their corresponding methods in the **ViewModel**.

The main features of ***EmaViewFragment*** are:

* **<a name="ema-viewmodel-initalized">Access to the viewmodel</a>**

    In **onInitalized(viewModel:VM)** method we can access to the viewmodel attached to the fragment/activity. 
    
    Here should go the view setup logic:
    
   * Binding between view listeners and viewmodel methods.
   * View setup methods: Setup programatically view parameters that couldn't been set up by XML. 

	Example:
	
   ~~~kotlin
    override fun onInitialized(viewModel: EmaHomeViewModel) {
        setupButtons(viewModel)
        setupDialog(viewModel)
    }

    private fun setupDialog(viewModel: EmaHomeViewModel) {
        errorDialog.dialogListener  = object : SimpleDialogListener {
            override fun onCancelClicked() {
                viewModel.onActionDialogErrorCancel()
            }

            override fun onBackPressed() {
                viewModel.onActionDialogErrorCancel()
            }

            override fun onConfirmClicked() {
                viewModel.onActionDialogErrorAccept()
            }

        }
    }

    private fun setupButtons(viewModel: EmaHomeViewModel) {
        swLightLoginRememberPassword.setOnCheckedChangeListener { _,isChecked -> viewModel.onActionRemember(isChecked) }
        ivHomeTouchEmptyUser.setOnClickListener { viewModel.onActionDeleteUser() }
        ivHomePassEmptyPassword.setOnClickListener { viewModel.onActionDeletePassword() }
        ivHomePassSeePassword.setOnClickListener { viewModel.onActionShowPassword() }
        ......
    }
      
   
   ~~~
    
* **Handle states provided by *EmaViewModel* through different methods:**

	- **onStateNormal(data:S):**
	
		Here should go the view assignation data
	
	- **onStateLoading(data:EmaExtraData):**
	
		The logic relative to alternative view states, for example, when a dialog is shown, should be implemented here.
	
	- **onStateError(error:Throwable):**
	 
	 	When error is received, it should be handled here and represented by the proper way defined by the developer.
	 
   - **onSingleEvent(data:EmaExtraData):**
   
	 	Logic that developer wants to be executed only once, like a *Toast*, should be done here.
	 
		>
		**Example launching Normal State:**
	
		>* **ViewModel sets the Normal State.**
		>* **There is a recreation of the fragment/activity.**
		>* **The logic of Normal State is executed again.**
	
		>
		**Example launching Single Event:**
		
		>* **ViewModel launchs a Single Event.**
		>* **There is a recreation of the fragment/activity.**
		>* **The previous state is executed (Normal/Loading/Error).**

	 
* **<a name="ema-viewmodel-scope">Define the scope of ViewModel</a>**

	Overriding the ***fragmentViewModelScope*** we can define if the **ViewModel** is <mark>attached to the activity or fragment lifecycle</mark>.

	Depending its value the viewmodel lifecycle is the following:

	- ***fragmentViewModelScope*** **= TRUE**

		The **ViewModel is attached to the fragment**, so it is created when the fragment is created and destroyed the the fragment is destroyed.
	
	- ***fragmentViewModelScope*** **= FALSE**

		The **ViewModel is attached to the activity**, so it is created when the activity is created and destroyed the the activity is destroyed. This can be used as well to share data between fragments due to the activity viewmodel attached to the activity will be kept in memory until the activity is destroyed.

### <a name="ema-activity">EMA VIEW ACTIVITY</a>

**EMA** follows the Android Team patterns so it recommends use a single activity app as fragment container.

There are two types of activities availables:

* **EmaFragmentActivity**

	Is an activity with support for [Android Navigation Library] (https://developer.android.com/guide/navigation/navigation-getting-started). 
	
	The main features of ***EmaFragmentActivity*** are:
	
	* **<a name="ema_activity_fragment_navigation">Handle Android Navigation Library</a>**

		You don't need to provide a layout, this class has a default one with a ***NavHostFragment*** to support fragment navigation through the **navigation graph**, so you only has to provide the ***default navigation graph resource***.
	
		The default layout is an empty layout with the ***navHost*** fragment container, so if you want to override the layout for custom design, it <mark>must have a ***NavHostFragment*** container identified by ***id : navHostFragment***.</mark>
	
	
* **EmaToolbarFragmentActivity**
	
	It has the same feature of ***EmaFragmentActivity*** but with toolbar support. 
	
	The main features of ***EmaToolbarFragmentActivity*** are:
	
	* **<a name="ema_activit_toolbar_fragment_navigation">Handle Android Navigation library</a>**
	
		Due to it extends form ***EmaFragmentActivity***, it has support for fragment navigation.
	
	* **<a name="ema_activity_toolbar_fragment_toolbars">Handle toolbar</a>**
	
		You can manipulate the visibility of the toolbar with ***showToolbar()*** and ***hideToolbar()*** methods, set the title overriding the method ***getToolbarTitle():String?***, and access to the ***toolbar(Toolbar)*** and ***toolbarLayout(AppBarLayout)*** properties for more advance customizations.

		
		In this case, the default layout is an empty layout, but with a toolbar layout, so if you want to override the layout for custom design, you <mark>must provide additionally in the layout a ***Toolbar*** identified by ***id : emaToolbar*** and an ***AppBarLayout*** identified by ***id : emaAppBarLayout***</mark>.
	
	>
	**If it possible attach a viewmodel for activity extending from *EmaView*, but we will explain it on [EmaViewDeclaration](#ema-view_declaration)**

