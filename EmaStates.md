EMA STATES
EMA allows the followings states:

NORMAL: It will be used to set the normal state of the screen, for example the data that is usually shown to the user.

LOADING: It should be used to show an alternative state, for example, when a loading or confirmation dialog is shown to the user.

ERROR: It is used to handle the visual state when an error has been produced.

The feature can have only one of these states, passing always through NORMAL state just before in case of LOADING/ERROR states, this way the NORMAL data state is always drawn if a activity/fragment recreation is launched.

The states must be data classes with invariable attributes (val) to avoid changes from the view. If they have to be modified, it would be inside EmaViewModel through copy operator.

They must implement as well EmaBaseState class and all its attributes must be Serializables

data class SampleLoginState(
	val userName:String,
	val password:String,
	val remembered:Boolean
) : EmaBaseState