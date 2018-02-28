# Optional Field-Attributes
Not only the lists can have multiple Attributes to change their behaviour, the Fields can have them, too. 
The usage is still the same:
```C#
public class Car {
  [DisplayName("Passenger Seats")]
  public int Seats {get;set;}  
...
}
```

# Appearance-Attributes
The following _optional_ Attributes are recognized:
## InternalName
`[InternalName(string internalName)]`changes the internal name

_Example_: `[InternalName("PassengerSeats")]`

## DisplayName
`[DisplayName(string displayName)]`changes the displayname

_Example_: `[DisplayName("Passenger Seats")]`

## Description
`[Description(string description)]` changes the description

_Example_: `[Description("How many passengers fit into this vehicle")]`

## AddToDefaultView
`[AddToDefaultView]` if set, this field is added to the default view. No Parameters

# Type-Fields
Type-Fields define which fieldtype to create. If none of this is present, the fieldtype will be chosen by the property type. (e.g. string=Text, enum=Choice)

## Boolean
`[Boolean(DefaultValue=false)]` Defines this as a boolean field. DefaultValue can define the default behavior.

## Choice
`[Choice]` Defines this as a choice field. Can have additional properties:
`[Choice(Choices=new string[] {"one", "two", "three"})]` Defines the available choices. Not required on Enum-Fields

`[Choice(DisplayChoices=DisplayChoiceTypes.DropDown)]` Defines the visual appearance. Allowed values are `DropDown`, `RadioButtons`and `CheckBoxes` (for Multi-Choice-Fields)

`[Choice(AllowFillIn=true)]` Sets the "Allow Fill-In"-property

`[Choice(DefaultValue="one")]` Sets the default value

## Currency
`[Currency]` defines this as a currency field. Can have additional properties:

`[Currency(Min=0)]` Sets the minimum value

`[Currency(Max=100)]` Sets the maximum value

`[Currency(NumberOfDecimalPlaces=0)]` Sets the number of decimal places

`[Currency(CurrencyLocaleId=34)]` Sets the currencyLocaleId

## DateTime
`[DateTime]` defines a date field. Can have additional properties:

`[DateTime(DateTimeFormat=DateTimeFormat.DateOnly)]` Sets the DateTime-Format. Can be `DateTime` or `DateOnly`

`[DateTime(DefaultValue="2013-03-03")] Sets the default value

`[DateTime(DateTimeFriendlyFormatType=DateTimeFriendlyFormatType.Relative)] Sets the friendly (human-readable) time-format

## Lookup, LookupId
See the lookup-Document for these Attributes

## 

