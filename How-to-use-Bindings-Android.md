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