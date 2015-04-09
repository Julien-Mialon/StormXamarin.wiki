INavigationService is the interface to use when you want to navigate between different pages of your application. This service is available to all ViewModel through the NavigationService property in ViewModelBase.

In order to be used, the NavigationService will need to be initialized first. When you initialize it, you give a Dictionary indexed by string key (the value depends on the platform implementation). Those string keys will be the key to pass to the Navigate function to go to the pages.

So, if you registered two views ("First" and "Second") and you want to navigate to the Second views, just call this line in your First ViewModel.
```c#
NavigationService.Navigate("Second");
```

In some case, you need to pass some parameters to the Second view, this is also handled quite easily. For instance, we want to pass a string to the Second ViewModel. Here the string is "bar" and the key is "Foo"
```c#
NavigationService.Navigate("Second", new Dictionary<string, object>()
										 {
										 	 {"Foo", "bar"}
										 });
```

And to receive it in the Second ViewModel, you just have to declare a property Foo of type string and add the [NavigationParameter] attribute : 
```c#
[NavigationParameter]
public string Foo { get; set; }
```

Thanks to this, your property will be auto filled when the Navigation is done. After the call to `base.OnNavigatedTo` has been executed.

In case you want different names for property and navigation parameter, you can use the `[NavigationParameter("Navigation_parameter_name")]` forms instead of just the the simple way.

***

### Message dialogs

IMessageDialogService is used to display popups/flyouts or alert dialogs in your application. In the same way than the INavigationService, you need to first register your popups with a string key and then use IMessageDialogService instance to Show the popup.

Obviously, you can also pass parameters to the popup in the exact same way than with INavigationService.

Sample : 
```c#
IMessageDialogService messageDialogService = Container.Resolve<IMessageDialogService>();
messageDialogService.Show("MyDialog");
```

***