Welcome to the Calldorado Templates wiki!

## Documentation

Calldorado SDK now provides a view called CalldoradoCustomView from where your classes can extend from, and have access to the methods listed below.

### CalldoradoCustomView Methods

| Gets  | Description  |
|---|---|
| String getPhoneNumber()  | Phone number of who is calling or who the user is calling to  |
| String getContactName()  | Contact name of who is calling or who the user is calling to  |
| Context getContext()  | Context from your receiver  |
| Context getCalldoradoContext()  | Context from Aftercall activity or WIC receiver  |
| RelativeLayout getRelativeViewGroup()  | Returns a simple Relative Layout to use as View Group when inflating a layout resource  |
| LinearLayout getLinearViewGroup()  | Returns a simple Linear Layout to use as View Group when inflating a layout resource  |

| Utils  | Description  |
|---|---|
| void saveItem (String key, Object newValue)  | Saves object of any simple type into shared preferences  |
| Object findItem (String key, Object defaultValue)   | Finds object of any simple type from shared preferences  |
| int convertDpToPixel (int dp)  | Converts dp (density independent pixels) units to equivalent pixels, depending on device density  |
| void showFeedbackMessage (String message)  | Shows a toast message on the bottom if from the WIC or a snack bar on the top if from the aftercall screen  |

| @Override  | Description  |
|---|---|
| View getRootView()  | Initialize your view here with all the UI elements and logic necessary, then return it.  |
| void executeOnStart()  | Place here the code to be executed on start of the aftercall activity (not valid for the WIC)  |
| void executeOnResume()  | Place here the code to be executed on resume of the aftercall activity (not valid for the WIC)  |
| void executeOnPause()  | Place here the code to be executed on pause of the aftercall activity (not valid for the WIC)  |
| void executeOnStop()  | Place here the code to be executed on stop of the aftercall activity (not valid for the WIC)  |
| void executeOnDestroy()  | Place here the code to be executed on destroy of the aftercall activity (not valid for the WIC)  |

We also provide error and debug logs which can be found by the tag "CalldoradoCustomView".

## Best Practices

We recomend you to follow the practices below:

* Surround with a try catch all the code from inner classes; for instance, the code inside the method onClick() from the OnClickListener.
* Do not use heavy layout or heavy logic on the WIC; the overlay is a fragily component, a crash or ANR from it can freeze the Android system and ruin the user experience.
* The WIC action custom view should be only an icon; width and height preferably equals 30dp, as the other buttons from the WIC.