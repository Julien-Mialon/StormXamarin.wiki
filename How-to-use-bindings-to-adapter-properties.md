In order to use bindings to Adapter properties (ListView, Spinner and other...), you have to define the Template to use to display the items in your resources and then to instantiate a ViewSelector to use in the adapter.

So, first of all, let's create your DataTemplate in your resources (in your view file).
```xml
<Resources>
	<DataTemplate Key="ListItemTemplate">
		<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
					  android:orientation="horizontal"
					  android:layout_width="fill_parent"
					  android:layout_height="fill_parent">
			
			<TextView android:layout_width="wrap_content"
					  android:layout_height="fill_parent"
					  text="{Binding MyTextItem}"
					  />
		</LinearLayout>
	</DataTemplate>
</Resources>
```

The DataTemplate has to be used exactly as a different view file (it means you have to rewrite the xmlns:android on the root of the DataTemplate). The binding became relative to the item in the list, it means that if you have a List<string> the binding context of items in the DataTemplate became the string (means you have to use {Binding} to display the text).

The second step is to declare a ViewSelector resource. ViewSelector need to be an instance of a class that inherit ViewSelectorBase (to simplify the process, the library came with a SimpleViewSelector which just declare the View in the DataTemplate).

The ViewSelector has also to be defined in the resources of the view just as follow : 
```xml
<Resources>
	<ViewSelector Key="ListAdapter"
				  Class="Storm.Mvvm.ViewSelectors.SimpleViewSelector"
				  View="{Resource ListItemTemplate}"
				  />
</Resources>
```
You can set the ViewSelector property with the attribute of the Xml. ({Resource ListItemTemplate} would be turned into the integer id (just like R.layout.xxx).

Then, you can use it in your Spinner or ListView with the special "ViewSelector" attribute in the Binding expression. For instance, to use it with the Spinner : 
```xml
<Spinner android:id="ComboBox"
		 android:layout_width="120dp"
		 android:layout_height="40dp"
		 adapter="{Binding MyCollection, ViewSelector={Resource SpinnerAdapter}}"
		 />
```
The ViewSelector have to be a resource of type ViewSelector.
In order to use the binding, MyCollection should be of type IEnumerable<T> (List<T> or something else) and if you need to update your data during the execution, you have to use an ObservableCollection<T>.