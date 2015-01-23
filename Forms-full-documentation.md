Here is the 0.1 version of the documentation to use Storm.Mvvm.Forms nuget package.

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

The class ViewModelBase inherit NotifierBase (so you've got access to INotifyPropertyChanged implementation) and expose one more property : `NavigationService` (of type `INavigation`) to be able to Navigate between views from your ViewModel.
In order to get your ViewModel works well, always create Page with the `PageHelper.Get<TPage>` function !
```c#
// Let's say that I have a HomePage in my project which inherit ContentPage
// In order to create it to navigate, I'm gonna do just as below
Page homePage = PageHelper.Get<HomePage>()
```
To this Get function, you can pass a parameter of type `Dictionary<string, object>` to send navigation parameter to the other ViewModel.

In order to retrieve the parameters in the other ViewModel, you have two choice : 
* You can use the GetNavigationParameter<TParameter>(string key) function in Initialize after base.Initialize has been called,
* You can label your property with the NavigationParameter attribute to auto fill them.

```c#
// Let's say you navigate to the DetailsPage (and associated DetailsViewModel) with this code : 
NavigationService.PushAsync(PageHelper.Get<DetailsPage>(
    new Dictionary<string, object>()
    {
        { "Age", 42 },
        { "Name", "Bouh"},
    }
));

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
