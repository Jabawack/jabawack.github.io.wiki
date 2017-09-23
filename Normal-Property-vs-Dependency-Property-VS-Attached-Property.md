# Property vs Dependency Property 

the value of a normal .NET property is **read directly** from a private member in your class

the value of a DependencyProperty is **resolved dynamically** when calling the GetValue() method that is inherited from DependencyObject.

The DependencyProperty is a property that **can** be bound **dynamically**

	/// <summary>
	/// Gets or sets the MyProperty value.
	/// </summary>
	public string MyProperty
	{
		get { return (string)GetValue(MyProperty); }
		set { SetValue(MyProperty, value); }
	}

	/// <summary>
	/// Dependency field of MyProperty property.
	/// </summary>
	public static readonly DependencyProperty MyPropertyProperty =
			DependencyProperty.Register("MyProperty",
					 typeof(string),
					 typeof(MyControl),
					 new PropertyMetadata(
	new PropertyChangedCallback(OnMyPropertyPropertyChanged)));

	private static void OnMyPropertyPropertyChanged(DependencyObject sender,
				DependencyPropertyChangedEventArgs args)
	{
		MyControl myControl = (MyControl)sender;
		myControl.OnMyPropertyChanged((string)args.NewValue);
	}


	/// <summary>
	/// Event handler for the MyProperty property changed event.
	/// </summary>
	/// <param name="newMyPropertyValue">The new MyProperty value to set.</param>
	protected virtual void OnCurrentRatingValueChanged(string newMyPropertyValue)
	{
		if (newMyPropertyValue.Length == 0)
		{
			throw new ArgumentException("MyProperty cannot be null.");
		}
	}

[Original Article](https://blogs.msdn.microsoft.com/cstein/2008/10/29/normal-properties-vs-dependency-properties/)

&nbsp;

# Dependency Property

This is WPF property system, even though this is a property, it is not the same as regular property. The properties are not stored in an internal field, but it is stored in an internal storage system that stores per-instance value of the property.

The dependency property is a public static read-only field that must be registered first. After it has been registered, this static property is used to get and set the value in the internal storage system.

# Attached Property

This is also dependency property. The internal storage system takes a DependencyProperty as key to get and set value. Attached property allows an object to to store a value using key that belongs to another class.

Imagine WPF property system is a property bag, and the property bag can take any kind of values. In most cases, the key for this property bag is defined in the class itself, but for attached property, the key is defined in other class.

## To illustrate:

Imagine a person represents a class with dependency property. Let says his name is John. Whenever a dependency property is set, John writes this property in his notebook. When the property value is requested, he reads the note and return the value. John can only writes value for the property that he knows.

Now, imagine there is another person, Jane. She has her notebook, and she has a note, that one property in her notebook is also an attached property. The meaning of this property is relevant only for Jane, but everyone can keep it in their notebook. Everyone in the office knows about the attached properties.

John is assigned a property value, and he notices that this is value is for a property belongs to Jane and it is an attached property. He does not know what to do, but because this is an attached property, he writes it down in his notebook.

Jane asked John, if he has a value for a property which she understands, John reads his notebook, and give Jane the value. Based on that, Jane can do something.

Now replace John with Button class, Jane with Grid class, and the attached property with Grid.Row and Grid.Column.

[Original Article](https://blogs.msdn.microsoft.com/helloworld/2010/06/25/understanding-wpf-dependency-property-and-attached-property/)