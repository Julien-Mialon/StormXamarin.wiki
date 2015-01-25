Here is the 0.1 version of the documentation to use Storm.Mvvm.Forms nuget package.

### NotifierBase

The class NotifierBase is a default implementation for INotifyPropertyChanged interface, it defines one more method named `SetProperty` which you can use to easily trigger PropertyChanged : 
```c#
bool SetProperty<T>(ref T storage, T value, [CallerMemberName] string propertyName = null);

// Sample on how to use in an object
private int _age;

public int Age
{
    get { return _age; }
    set { SetProperty<int>(ref _age, value); } 
    // The <int> is optional since it's inferred during compilation
}
```

### MvvmApplication

Your application must inherit MvvmApplication<T> where T should be the type of your MainPage.
For instance, with a Page named `HomePage`, your Application will be declared like this : 
```c#
public class App : MvvmApplication<HomePage>
{
    // implementation of the App class
}
```

### ViewModelBase

The class ViewModelBase inherit NotifierBase (so you've got access to INotifyPropertyChanged implementation) and expose one more property : `NavigationService` (of type `INavigationService`) to be able to Navigate between views from your ViewModel.

You can pass parameters between your ViewModels using the parameters in PushAsync method of the NavigationService.

In order to retrieve the parameters in the other ViewModel, you have two choice : 
* You can use the GetNavigationParameter<TParameter>(string key) function in Initialize after base.Initialize has been called,
* You can label your property with the NavigationParameter attribute to auto fill them.

```c#
// Let's say you navigate to the DetailsPage (and associated DetailsViewModel) with this code : 
NavigationService.PushAsync<DetailsPage>(
    new Dictionary<string, object>()
    {
        { "Age", 42 },
        { "Name", "Bouh"},
    }
);

// The code for DetailsViewModel will be like this : 
// Age is got by the function GetNavigationParameter and Name is auto filled during the navigation process
public class DetailsViewModel : ViewModelBase
{
	private string _name;
	private int _age;

	[NavigationParameter]
	public string Name
	{
		get { return _name; }
		set { SetProperty<string>(ref _name, value); }
	}

	public int Age
	{
		get { return _age; }
		set { SetProperty<int>(ref _age, value); }
	}

	public override void Initialize(Dictionary<string, object> navigationParameters)
	{
		base.Initialize(navigationParameters);

		Age = GetNavigationParameter<int>("Age");
	}
}
```

### DependencyService

Xamarin give access to a DependencyService natively and some services has been created and registered using this service. Those service can be accessed using : 
```c#
DependencyService.Get<T>(); // where T should be the type of the Service
// Warning : always use the interface of the service to get it !
```

Below are the service which are registered by default : 

* **_IDialogService_** : help you to display alert message on your pages from your ViewModel.
* **_INavigationService_** : handle all the navigation stuff for you. You already have access to it in your ViewModel.
* **_ICurrentPageService_** : can get the current Page instance. (not recommended for use in ViewModels !)
