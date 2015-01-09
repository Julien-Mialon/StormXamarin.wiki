MessageDialogService is used to display popups/flyouts or alert dialogs in your application. In the same way that the [NavigationService](How-to-use-NavigationService), you need to first register your popups with a string key and then use IMessageDialogService instance to Show the popup.

Obviously, you can also pass parameters to the popup in the exact same way than with pages.

Sample : 
```c#
IMessageDialogService messageDialogService = Container.Resolve<IMessageDialogService>();
messageDialogService.Show("MyDialog");
```

***

### See also

* [How to use NavigationService ?](How-to-use-NavigationService)