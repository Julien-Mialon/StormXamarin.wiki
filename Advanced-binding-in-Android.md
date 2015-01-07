In [How to use Bindings in Android views ?](How-to-use-Bindings-in-Android-views) you see how to use binding in many way but there is other possibilities. Those possibilities will be resume there and be focusing on option you can use in Binding expressions.

You will also find in the bottom of the document some explanation about the `Binding` attribute you can use to use binding on activity/dialog/fragment properties.

### Converters

By using binding with Android you will probably need Converters at a time. Converters is an easy way to apply a preprocess step between data from your ViewModel and your View element. For example, if you need to convert an integer to a string or other possibility.

Converters are class that implements System.Windows.Data.IValueConverter (included in Storm.Mvvm.Android but declared in this namespace for compatibility with default IValueConverter included in .Net Framework).
This interface declare two simple methods : 
```c#
object Convert(object value, Type targetType, object parameter, CultureInfo culture);

object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture);
```
Both function are use at different moment, Convert is use to affect a value from the ViewModel to the view element whether ConvertBack is called in the other case when you affect to the ViewModel property the value from the view element. (ConvertBack only has sense with TwoWay binding)

Once your converters is created, define it in your resources. (see [How to use Resources in view files ?](How-to-use-resources-view-files)) For this example, let's say you have created a `TestApp.StringFormatConverter`, this converter take a parameter and apply `string.Format` with the parameter (format) and the value it receive.
It will look like this : 
```c#
public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
{
	string format = (parameter as string) ?? string.Empty;
	return string.Format(format, value);
}
```
The ConvertBack function just throw an Exception since it does not really has sense here.

Now let's use our converter to display age of people. The ViewModel expose the age of the current people in the Age property which is an int. 
```xml
<Resources>
	<Converter Key="StringFormatConverter"
			   Class="TestApp.StringFormatConverter" />
</Resources>

<TextView android:layout_width="wrap_content"
		  android:layout_height="wrap_content"
		  text="{Binding Age, Converter={Resource StringFormatConverter}, ConverterParameter='{0} years old'}"
		  />
```
In the Binding, we specified the converter to use and the parameter to pass to this converter. If the age is 42, the TextView will display `42 years old`.

### TwoWay Bindings

In order to retrieve value from a view element, you need to use a TwoWay mode bindings. Default mode is OneWay and only allow your ViewModel to update view element but not the other way. TwoWay mode allow the other way. To make this other way to work, you also need to specify an UpdateEvent to say "Hey, when the view raise this event, update the value in the ViewModel with the one in the view !". So to use TwoWay binding, you have to write something as below : 
```xml
<EditText android:layout_width="fill_parent"
		  android:layout_height="60dp"
		  text="{Binding InputText, Mode=TwoWay, UpdateEvent=TextChanged}"
		  />
```
Here, we just bind the text of the EditText to the InputText property in our ViewModel. In this case, the update event is obviously `TextChanged`. In some other case, you will have to explore a little bit the documentation to find the right event. In some case, it could not exists, in this case, think about extend the class to add it.

### Binding attribute

In some case, you will need to have some Android specific UI manipulation code. In this case you will probably need to bind the ViewModel to some property in the Activity (or Dialog or Fragment). In order to do this, you have to use the Binding attribute. You can find a simple example just below : 
```c#
public partial class MainActivity : ActivityBase
{
	private string _myString;

	[Binding(Path="InputText")]
	public string MyString
	{
		get { return _myString; }
		set
		{
			_myString = value;
			Toast.MakeText(this, "I just changed !", ToastLength.Short);
		}
	}
}
```
Here we bind the MyString property in the Activity with the InputText property in our ViewModel. This simple method also support to use Converter or TwoWay binding. Just note that in case of TwoWay binding, the UpdateEvent is not necessary since we use the PropertyChanged from INotifyPropertyChanged event. This interface is implemented by ActivityBase and you can use the `SetProperty` function just as you do in your ViewModel.

**The `Binding` attribute can only be used on property**

In case you have to bind to property from your superclass, you have a `BindingElement` attribute you can apply on your class. This attribute have just one mode parameter available, "TargetPath" which is the name of the property to bind in the superclass. You can find a sample of this with AlertDialogFragmentBase there : [How to create a dialog ?](How-to-create-a-dialog-with-Android).