### Default ViewModel code

ViewModels can be created in PCL (Portable Class Library) project, the only requirements is to import the [Storm.Mvvm](https://www.nuget.org/packages/Storm.Mvvm/) nuget package.

Next, you can create your class in VisualStudio, just don't forget to extend Storm.Mvvm.ViewModelBase. As ViewModelBase only have one constructor with an IContainer parameters for IoC, you need to create a constructor with at least same parameters.

So default code for a ViewModel will look like this : 
```c#
public class MainViewModel : ViewModelBase
{
	public MainViewModel(IContainer container) : base(container)
	{
		
	}
}
```

***

### Useful properties

ViewModelBase expose to its descendants some useful property : 
* `IContainer Container` : the IoC container,
* `INavigationService NavigationService` : the service to navigate between pages of your application,
* `IDispatcherService DispatcherService` : in case you need to absolutely run something on the UI thread, use this,
* `ILoggerService LoggerService` : some basic logging function in order to debug your apps.

***

### Navigation 

You can also override two navigation functions in your ViewModel : 
```c#
// This function is called when your ViewModel become the active one (check NavigationArgs if you want to know if it's a new navigation or a back)
// Do not forget to call the base function, this will auto fill your navigation parameters (see links in the next section)
public override void OnNavigatedTo(NavigationArgs e, string parametersKey)
{
	base.OnNavigatedTo(e, parametersKey);
}

// This function is called when your ViewModel is removed from the stack or when a new one is pushed on it
public override void OnNavigatedFrom(NavigationArgs e)
{
	base.OnNavigatedFrom(e);
}
```

***

### See also
* [How to pass navigation parameters to ViewModels?](How-to-use-NavigationService)