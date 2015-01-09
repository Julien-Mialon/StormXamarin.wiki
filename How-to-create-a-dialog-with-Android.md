In order to create a Dialog with Android, you must create an Xml view file exactly like a page. Next you have to create a class which extend AlertDialogFragmentBase or DialogFragmentBase if you want or not have some buttons on the bottom of the dialog and a default layout for Title and Message.
__Warning : This class must be partial !__

In both case, you have to implement two abstracts methods : 
```c#
protected override View CreateView(LayoutInflater inflater, ViewGroup container)
{
    // Here, inflate the view you want to associate with your Fragment
	return inflater.Inflate(Resource.Layout.MainDialogFragment, container, false);
}

protected override ViewModelBase CreateViewModel()
{
    // Here, return an instance of the ViewModel which control the Fragment
	return new MainDialogViewModel();
}
```

*** 
### AlertDialogFragmentBase specific process
If you extend AlertDialogFragmentBase, you also have to set a value for Title and Message properties and also to add buttons you want. For this, in your constructor, just set those property like this : 
```c#
public MainDialogFragment()
{
	Title = "My Title";
	Message = "My Message";
	Buttons.Add(DialogsButton.Positive, "Ok");
	Buttons.Add(DialogsButton.Negative, "Cancel");
	Buttons.Add(DialogsButton.Neutral, "Skip");
}
```
In order to link a Command with buttons in the AlertDialog, you have to put some BindingAttribute on your class : 
```c#
[BindingElement(Path = "OkCommand", TargetPath = "PositiveButtonEvent")]
public partial class MainDialogFragment : AlertDialogFragmentBase
{
    // ... Your class code ...
}
```
Here, we are binding the OkCommand in your view model to the PositiveButtonEvent of the Dialog. (This could also be done for NeutralButtonEvent and NegativeButtonEvent)
***

Then, just like Activity, you have to declare the association between your Fragment and the View in the ActivityDescription.json file.
```javascript
{
    //instead of activity, use fragment name
	"fragment": {
		"outputFile": "MainDialogFragment.ui.cs",
		"className": "MainDialogFragment",
		"namespaceName": "Sample.Fragments"
	},
	"view": {
		"inputFile": "Views/MainDialogFragment.xml",
		"outputFile": "MainDialogFragment.axml"
	}
}
```

Last step is to declare your Dialog in the MessageDialogService. To do this, you have to add an entry in the Dictionary you pass to initialize the AndroidContainer. (In MyApplication.cs file)
```c#
Dictionary<string, Type> views = new Dictionary<string, Type>
{
	//specify all your activities here
	{"First", typeof(FirstActivity)},
	{"Second", typeof(SecondActivity)},
};
Dictionary<string, Type> dialogs = new Dictionary<string, Type>
{
	//specify all your dialogs here
	{"MainDialog", typeof(MainDialogFragment)},
};

AndroidContainer.CreateInstance<Container>(this, views, dialogs);
```

***

### See also

* [How to use MessageDialogService to show dialogs](How-to-use-MessageDialogService)