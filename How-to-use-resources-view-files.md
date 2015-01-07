You can put some resources in Android view files by using the `<Resources>` xml tag. For now, only some resources are supported but more will come. Supported resources will be detailed just below.

Resources are global to the view file where they are declared. Including global resources file through the project is planned but not implemented yet. Global to the view file mean that you can declare your resources anywhere in the file and use it anywhere in it.

All resources you declare in those Resources tag must have a Key attribute to affect it a unique name. Next, if you want to access this resource somewhere, you just have to use : `{Resource Your_Resource_Key}`

### Converters

_See [Advanced binding](Advanced-binding-in-Android) for more information on how to use converters_

To declare a converter in resources just use the `<Converter>` tag as below : 
```xml
<Converter Key="StringToUpperConverter" 
           Class="TestApp.Android.Converters.StringToUpperConverter" />
```
The class attribute must be the full name of the class (with its namespace). And that's it, you can the use your converter in your view file.

### DataTemplate

Data templates are an easy way to define reusable piece of view to define a DataTemplate just use `<DataTemplate>` tag, give it a key and put the view code in it just as below.
```xml
<DataTemplate Key="ItemTemplate">
	<TextView xmlns:android="http://schemas.android.com/apk/res/android"
			  android:layout_width="wrap_content"
			  android:layout_height="fill_parent"
			  text="Reusable item"
			  />
</DataTemplate>
```

### ViewSelectors

View Selector are equivalent to DataTemplate Selector system in WinRT. The goal is to give them one or more DataTemplate and let them decide when to display one or other depending on context.
```xml
<ViewSelector Key="SpinnerAdapter"
			  Class="Storm.Mvvm.ViewSelectors.SimpleViewSelector"
			  View="{Resource ItemTemplate}"
			  />
```
The Class attribute must be fill with the complete name (including namespace) of the ViewSelector class and after that, you're free to assign any property of this class. Here for instance, we only assign the View property but if you define a ViewSelector with 2 property, you just have to specify a value for both property.
