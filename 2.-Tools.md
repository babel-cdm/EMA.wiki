# TOOLS

## <a name="ema-tools_dialog_providers">DIALOG PROVIDERS</a>

EMA provides a dialog manager to handle dialog management by a single interface. This will make possible launch different dialogs by the following way:

~~~ kotlin
class EmaHomeFragment : EmaFragment<EmaHomeState, EmaHomeViewModel, EmaHomeNavigator.Navigation>() {

    private val errorDialog: EmaDialogProvider = SimpleDialogProvider(requireFragmentManager())
    private val loadingDialog: EmaDialogProvider = LoadingDialogProvider(requireFragmentManager())
    
  
 	 /*WITH KODEIN 
    
    private val errorDialog: EmaDialogProvider by instance(tag = "SIMPLE")
    
    */

    /*WITH KODEIN 
    
    private val loadingDialog: EmaDialogProvider by instance(tag = "LOADING")
    
    */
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
    
     private fun showErrorDialog() {
        errorDialog.show(SimpleDialogData(
                "INVALID CREDENTIALS",
                "Your credentials are invalid, please retry it",
                accept = "Accept"
        ))
    }

    private fun showLoadingDialog(){
            loadingDialog.show(
                    LoadingDialogData(
                            "Loading",
                            "Getting user data..."
                    ))
    }
    
    private fun hideLoading(){
        loadingDialog.hide()
    }
    
    
    private fun hideError(){
        errorDialog.hide()
    }
~~~

As we can see, different dialogs use the same interface to show their data:

* ***dialogListener***
	Set the dialog listener for clicking views in the corresponding layout.
* ***show(data:EmaDialogData)***
   Show the dialog with the corresponding data.
* ***hide***
   Hide the dialog.


To create a dialog provider we need implement/extend the following EMA classes:

* **EmaDialogData**

| Overriding methods/fields        | Description                                                        |
| :------------------------------: | :----------------------------------------------------------------  |
| proportionWidth:Float?           | The proportion width respect to the screen that dialog will fill, if it is null, it will fill only the necessary space. Example: 6/8 will fill almost all screen widht.         |
| proportionHeight:Float?          | The proportion height respect to the screen that dialog will fill, if it is null, it will fill only the necessary space. Example: 1/2 will fill medium screen height.         |

* **EmaDialogListener**

| Overriding methods/fields        | Description                                                        |
| :------------------------------: | :----------------------------------------------------------------  |
| onBackPressed()                  | You will have to implement this method to set the behaviour of hardware back button if dialog is shown     	                                                                   |

* **EmaBaseDialog<T : EmaDialogData>**

| Overriding methods/fields        | Description                                                        |
| :------------------------------: | :----------------------------------------------------------------  |
| getLayout():Int                  | The layout xml resource                                            |
| setupData(data: T, view:View)    | Here you will have access to the dialog layout view elements through *view* for setting their values with *data*   

* **EmaBaseDialogProvider**

| Overriding methods/fields          | Description                                                        |
| :---------------------------------:| :----------------------------------------------------------------  |
| generateDialog(): EmaBaseDialog<*> | The EmaBaseDialog the provider will show                           |

Example:

**<u>SimpleDialogData</u>**

~~~kotlin
data class SimpleDialogData(
        val title: String = "",
        val message: String = "",
        val accept: String = "",
        val cancel: String = "",
        val showCross: Boolean = true,
        val image: Drawable? = null,
        override val proportionWidth: Float? = null,
        override val proportionHeight: Float? = null) : EmaDialogData
~~~

**<u>SimpleDialogListener</u>**

~~~kotlin
interface SimpleDialogListener : EmaDialogListener {
    fun onCancelClicked()
    fun onConfirmClicked()
}
~~~

**<u>SimpleDialog</u>**

~~~kotlin
class SimpleDialog : EmaBaseDialog<SimpleDialogData>() {

    override fun getLayout(): Int {
        return R.layout.dialog_simple
    }

    override fun setupData(data: SimpleDialogData, view: View) {
            with(data){
                (dialogListener as? SimpleDialogListener)?.let { listener ->
                    view.bDialogSimpleNo.setOnClickListener { listener.onCancelClicked() }
                    view.ivDialogSimpleCross.setOnClickListener { listener.onCancelClicked() }
                    view.bDialogSimpleYes.setOnClickListener { listener.onConfirmClicked() }
                }

                view.tvDialogSimpleTitle.text = title

                if (showCross)
                    view.ivDialogSimpleCross.visibility = if (showCross) View.VISIBLE else View.GONE

                view.tvDialogSimpleMessage.text = message

                view.bDialogSimpleYes.text = accept

                view.ivDialogSimple.visibility =
                        image?.let {
                            view.ivDialogSimple.setImageDrawable(it)
                            View.VISIBLE
                        } ?: View.GONE

                if (cancel.isEmpty()) {
                    view.bDialogSimpleNo.visibility = View.GONE
                }

                view.bDialogSimpleNo.text = cancel

                isCancelable = true
            }
    }
}
~~~

**<u>SimpleDialogProvider</u>**

~~~kotlin
class SimpleDialogProvider constructor(fragmentManager: FragmentManager) : EmaBaseDialogProvider(fragmentManager) {
    override fun generateDialog(): EmaBaseDialog<*> = SimpleDialog()
}
~~~

**With dialog provider we can simplify the dialog management and make them interchangeable. It has support as well for configuration changes, so the dialog will remain in the same state after a device rotation, for example, that is a common problem in Android.**
