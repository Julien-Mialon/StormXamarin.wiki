# Binding in Android views

The goal of this is to allow you to use Mvvm with binding just like in Xaml but in Android views.

**_Binding is not supported on Adapter properties for now, but it's planned to be_**

### Setting up your project
First of all, you need to import both nuget packages ([Storm.Mvvm](https://www.nuget.org/packages/Storm.Mvvm/) and [Storm.Mvvm.Android](https://www.nuget.org/packages/Storm.Mvvm.Android/)) in your Android project.
This will create an ActivityDescription.json file on the root of your project, you need to change the build action of this file to BindingProcess. (Use right-click => properties on the file and changed the build action using the dropdown list.) In case the option is not available in the dropdown list, unload and reload your project.

### Initializing IoC and services
In order to initialize our IoC system and all of our services, we need to create the MyApplication.cs file (you could named it as you want) to hook on application start process. Copy/Paste the code below in it (more explanation in the code)
```c#
[Application]
public class MyApplication : ApplicationBase
{
    //Default constructor, mandatory otherwise your app won't start
	public MyApplication(IntPtr handle, JniHandleOwnership transfer)
		: base(handle,transfer)
	{
		
	}
    //Override the OnCreate to add our initialization logic
	public override void OnCreate()
	{
		base.OnCreate();
        // Create a default container which expose base services like Navigation, Logger, ...
		AndroidContainer.CreateInstance<AndroidContainer>(this, null, null);
	}
}
```

### Creating your ViewModel
Now, we create the ViewModel which will then be used by our View. In order to be used next

### Creating your activity
Let's say you want to create an Activity named MainActivity, and let's say we will create it on an Activities subfolder. The code of the activity will mainly looks like this : 
```c#
using System;
using Android.App;
using Android.OS;
using Android.Widget;
using Storm.Mvvm;
using Storm.Mvvm.Bindings;
using TestApp.Android.Converters;

namespace TestApp.Android.Activities
{
	[Activity(Label = "TestApp.Android", MainLauncher = true, Icon = "@drawable/icon")]
	public partial class MainActivity : ActivityBase
	{
		private string _myString;

		private Random _generator = new Random((int)DateTime.Now.Ticks);

		[Binding("InputText", Converter = typeof(StringToUpperConverter))]
		public string MyString
		{
			get { return _myString; }
			set
			{
				_myString = value;
				Toast.MakeText(this, "I just changed !", ToastLength.Short);
			}
		}

		protected override void OnCreate(Bundle bundle)
		{
			base.OnCreate(bundle);

			// Set our view from the "main" layout resource
			SetContentView(Resource.Layout.Main);
			
		}
	}
}
```
