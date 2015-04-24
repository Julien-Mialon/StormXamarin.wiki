With Android, in order to create a view, you need to decide if you want it to be a full page (activity) or just part of a page (fragment). Below, you'll see how to create both using this framework.

### Activity

Let's start with the most complete one, the creation of Activity. For this, you will normally need to create two files, the first one for the C# code (let's call it MyActivity.cs) and another one for the view (let's call it MyActivity.axml).

With Xamarin, you were supposed to put your view file (MyActivity.axml) in the Resources/layout/ folder. But here, since the system will do some preprocessing on your file, you need to put it in another place. To have a clear project, we will create a "Views" subfolder and put our view file in it. Your view file doesn't have to have axml extension since the Android designer will not work well with our custom format.

Below is a sample code for the view. Since we didn't had any custom things, it's a valid Android view.
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
			  android:orientation="vertical"
			  android:layout_width="fill_parent"
			  android:layout_height="fill_parent">
	<Button android:layout_width="fill_parent"
			android:layout_height="wrap_content"
			android:text="OK" />
	
	<TextView android:layout_width="fill_parent"
			  android:layout_height="wrap_content"
			  android:text="I'm a TextView"
			  />
</LinearLayout>
```

In the other file (MyActivity.cs), we need to code the Android activity. A basic code for this activity is available below : 
```c#
[Activity(Label = "MyActivity", MainLauncher = true, Icon = "@drawable/icon")]
public partial class MyActivity : Storm.Mvvm.ActivityBase
{
	protected override void OnCreate(Bundle bundle)
	{
		base.OnCreate(bundle);

		// Set our view from the "MyActivity" layout resource
		SetContentView(Resource.Layout.MyActivity);
		SetViewModel(new MyViewModel());
	}
}
```

Your activity should inherit `Storm.Mvvm.ActivityBase` and call first the function `SetContentView` to give the xml view resource and then call the `SetViewModel` function to associate the ViewModel. Most of the feature added by the framework make view model a requirements for view even if it's empty.

Now we just need to add our View and Activity to a json file which store the association between Xml and Cs file to do the preprocessing correctly. See [Json file format](json-file-format-Android).

### Fragment

Fragment works exactly like Activity regarding view file but have some difference for the C# code. If, for instance, we created two file MyFragment.cs and MyFragment.axml, the axml could be exactly the same than before but the C# file will look like below : 
```c#
public partial class MyFragment : FragmentBase
{
	// This function should inflate the view from the resource file and return it
	protected override View CreateView(LayoutInflater inflater, ViewGroup container)
	{
		return inflater.Inflate(Resource.Layout.MyFragment, container, false);
	}

	// This function should return the instance of the ViewModel to use with this fragment
	protected override ViewModelBase CreateViewModel()
	{
		return new MyViewModel();
	}
}
```

Now we just need to add our View and Fragment to a json file which store the association between Xml and Cs file to do the preprocessing correctly. See [Json file format](json-file-format-Android).