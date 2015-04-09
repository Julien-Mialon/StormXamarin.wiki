Binding on Android views with this framework will look quite simple if you know how to use binding with Windows Phone or Windows 8. This chapter will be separated in parts to be able to do really simple things first and then the more complicated.

Binding is the way you will make your View and your ViewModel communicate. Some binding could be in only one way (for instance, a text in a TextView) or in twoway mode (for instance, the text you type in an EditText).

******
Let's first see how to use binding with a simple TextView. First, we define our ViewModel with a string property `LabelText` which contains "Hello World !" (original isn't it). Then in our view, we can write something like : 
```xml
<TextView android:layout_width="wrap_content"
		  android:layout_height="wrap_content"
		  Text="{Binding LabelText}"
		  />
```
First important things, on attribute where you use binding, you do not need to put the "android:" prefix (you can if you want anyway). Then, we see that we define a Binding expression (with brackets and Binding) and we give the name of the property to use in this expression.
******
So ok, binding a text to a label is quite easy, now, let's say, we want a button and be able to react to the button click. In our ViewModel, we need to have a property of type ICommand named ClickCommand. (A DelegateCommand implementation is provided in the framework to use with ICommand) Then we can write our view as below : 
```xml
<Button android:layout_width="wrap_content"
		android:layout_height="wrap_content"
		Text="{Binding ButtonText}"
		Click="{Binding ClickCommand}"
		/>
```
With this, the ClickCommand will be automatically executed when the Click event of the button is raised. (you can obviously use the same process with other events)
******
Let's complicate things, now, we have two Buttons linked to same command but we want a way to know which one has been clicked. We can use a CommandParameter attribute on the button to add a parameter to the command call. CommandParameter is global for all events of the object so if we only want this additional parameter for the Click event, we can use the Click.CommandParameter attribute. (and more generally, eventName.CommandParameter to associate with only one event).

```xml
<Button android:layout_width="wrap_content"
		android:layout_height="wrap_content"
		Text="{Binding FirstText}"
		Click="{Binding ClickCommand}"
		Click.CommandParameter="{Binding FirstButtonKey}"
		/>
<Button android:layout_width="wrap_content"
		android:layout_height="wrap_content"
		Text="{Binding SecondText}"
		Click="{Binding ClickCommand}"
		Click.CommandParameter="{Binding SecondButtonKey}"
		/>
```
Then, you just have to change your command in your ViewModel to be a DelegateCommand<string> instead of a simple DelegateCommand to get the parameter when your function is called. Any type of object can be use in CommandParameter.

*******

Now we will use binding to let a user type a text into an EditText. In this case, we need to get the text entered in the EditText into a property of our ViewModel. In our ViewModel, we have a InputText property of type string. And in our view, we will have : 
```xml
<EditText android:layout_width="fill_parent"
		  android:layout_height="60dp"
		  Text="{Binding InputText, Mode=TwoWay, UpdateEvent=TextChanged}"
		  />
```
Our binding expression change a little bit compare to before, we added some parameters. The first one "Mode" let us specify we need this binding to be in TwoWay mode (View to ViewModel and reverse). The second one, "UpdateEvent" is mandatory when we have a TwoWay binding, it's the name of the event raised by the EditText when we need to update the property of the ViewModel with the value of the EditText.

*******

If you were familiar with Binding in WPF, Windows Phone or Windows 8, you had probably encoutered the mecanism of Converter. You can also use them with Android. A converter have to inherit IValueConverter which provides two functions : 
```c#
public interface IValueConverter
{
	object Convert(object value, Type targetType, object parameter, CultureInfo culture);
	object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture);
}
```
The convert method is called on the data from the ViewModel before putting them into the View and the ConvertBack is called in other way when the ViewModel is updated from the View.

Converters could be used to put a text in uppercase (or lower case) before displaying it for instance. In this case, we need to define a Converter that we gonna call CaseConverter.
```c#
namespace Storm.Mvvm.Converters
{
	public class CaseConverter : IValueConverter
	{
		public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
		{
			bool upper = parameter as bool? ?? true;
			string val = value as string ?? "";
			return upper ? val.ToUpperInvariant() : val.ToLowerInvariant();
		}

		public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
		{
			throw new NotImplementedException();
		}
	}
}
```

Then we need to define the new converter as resources in the view file (or global resource file).
```xml
<Resources xmlns:converters="using:Storm.Mvvm.Converters">
	<converters:CaseConverter Key="MyNewConverter" />
</Resources>
```
Pay attention to the definition of the xml namespace "converters" with the same style than on Windows 8 app and not Xamarin.Forms. Then, we just create an instance of our CaseConverter named "MyNewConverter". You can assign other property there if needed.

And finally, in order to use it, we create two TextView, one with text in upper case and the other one with text in lower case. (ConverterParameter is optional if you do not need a parameter to your converter)
```xml
<!-- upper case text -->
<TextView android:layout_width="wrap_content"
		  android:layout_height="wrap_content"
		  Text="{Binding Text, Converter={Resource MyNewConverter}, ConverterParameter=True}" />
<!-- lower case text -->
<TextView android:layout_width="wrap_content"
		  android:layout_height="wrap_content"
		  Text="{Binding Text, Converter={Resource MyNewConverter}, ConverterParameter=False}" />
```
To use a resource, just write {Resource KeyOfTheResource}.

*******

In this last part, we will see how to bind collection to ListView or Spinner (dropdown list) and more generally to object that expect an Adapter.
With Adapter, you need to give the collection of object you want to use and also the view to display them. In order to make easy to use all of this, we have reimplemented the DataTemplate (just like in Windows 8 app).
So with this framework, to bind your collection, you will need to create a DataTemplate as resources and then when you bind your collection to the adapter property, give your DataTemplate resource key.

```xml
<Resources xmlns:converters="using:Storm.Mvvm.Converters">
	<converters:StringFormatConverter Key="StringFormatConverter" />
	<DataTemplate Key="SizeTemplate">
		<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
					  android:orientation="horizontal"
					  android:layout_width="fill_parent"
					  android:layout_height="fill_parent">
					  
			<TextView android:layout_width="wrap_content"
					  android:layout_height="fill_parent"
					  text="{Binding Converter={Resource StringFormatConverter}, ConverterParameter='{0}x{0}'}"
					  />
		</LinearLayout>
	</DataTemplate>
</Resources>
		  
<Spinner android:layout_width="150dip"
		 android:layout_height="wrap_content"
		 adapter="{Binding SizeCollection, Template={Resource SizeTemplate}}"
		 />
```
This is the simple way to display a collection. If you need more advanced control on how your data are displayed like when you use a TemplateSelector, it's also possible. The Binding expression with Collection accept two other property (all of the three are exclusive) TemplateSelector, which need an instance of a ITemplateSelector and Adapter which need an instance of class that implement IAdapter and IMvvmAdapter. The TemplateSelector attribute is easy to use and implement whereas the Adapter one give you full control but need a really good knowledge of how the native Adapter system works in Android.