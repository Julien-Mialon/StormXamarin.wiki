Since the pretty first version of the engine, you can bind to event using ICommand subclass. A default implementation is proposed in the framework (DelegateCommand) but you can use any implementation you want to. In the new version (1.1.12), you now have also access to CommandParameter attribute. 

Since CommandParameter is not an Android property, it required some work to implement the support of it but now, you can just use it as if you were using WinRT. You can find a sample below where a button CommandParameter is set to be an Item from your ViewModel.

```xml
<Button android:layout_width="wrap_content"
		android:layout_height="wrap_content"
		android:text="Click me !"
		click="{Binding ButtonClickCommand}"
		commandParameter="{Binding CurrentItem}"
		/>
```

And the associated C# code to declare your command (let's say that the type of CurrentItem is "Model").
```c#
ButtonClickCommand = new DelegateCommand<Model>(ButtonClickAction);
// ...
private void ButtonClickAction(Model item)
{
    // Do stuff...
}
```

Thanks to this system, you can easily reuse the same command for multiple things and just changing its parameter.