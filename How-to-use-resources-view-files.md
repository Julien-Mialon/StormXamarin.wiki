You can put some resources in Android view files by using the `<Resources>` xml tag. For now, only some resources are supported but more will come. Supported resources will be detailed just below.

Resources are global to the view file where they are declared. Including global resources file through the project is planned but not implemented yet. Global to the view file mean that you can declare your resources anywhere in the file and use it anywhere in it.

All resources you declare in those Resources tag must have a Key attribute to affect it a unique name. Next, if you want to access this resource somewhere, you just have to use : `{Resource Your_Resource_Key}`

### Converters

By using binding with Android you will probably need Converters at a time. Converters is an easy way to apply a preprocess step between data from your ViewModel and your View element. For example, if you need to convert an integer to a string or other possibility.

Converters are class that implements System.Windows.Data.IValueConverter (included in Storm.Mvvm.Android but declared in this namespace for compatibility with default IValueConverter included in .Net Framework).
This interface declare two simple methods : 
```c#
object Convert(object value, Type targetType, object parameter, CultureInfo culture);

object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture);
```
Both function are use at different moment, Convert is use to affect a value from the ViewModel to the view element whether ConvertBack is called in the other case when you affect to the ViewModel property the value from the view element. (ConvertBack only has sense with TwoWay binding)

_Ok but how I declare a converter in resources ?_
To declare a converter in resources just use the `<Converter>` tag as below : 
```xml
<Converter Key="StringToUpperConverter" 
           Class="TestApp.Android.Converters.StringToUpperConverter" />
```
The class attribute must the full name of the class (with its namespace). And that's it, you can the use your converter in your view file.