# Lookups
There are different methods to define lookup-fields. You can do this by providing the correct datatype or by the Lookup-Attribute.

## Define by datatype
### Complex Datatypes
If you use a complex datatype of another entity, a field is automatically created as Lookup:
```C#
Car CustomerCar {get;set;}
Car[] CarsInProduction {get;set;}
```
Will create a Lookup-Field called "CustomerCar" that has a Lookup to the List "Car". If the class Car has an InternalField-Attribute, this name will be used as Listname. The second example will create a MultiLookup called "CarsInProduction"

### KeyValuePairs
If you provide a KeyValuePair<int,string> the field will be created as a LookupField with the PropertyName as FieldName and Lookup-Field. A Dictionary<int,string> does the same with a Multilookup.
```C#
KeyValuePair<int,string> Car {get;set;}
Dictionary<int,string> Cars {get;set;}
```
The first example creates a lookup-field called "Car" that is a lookup to the List "Car"
The second example created a multilookup-field called "Cars" that is a lookup to the List "Cars"

## Using Attributes
You can use attributes to fine-tune the behaviour of Lookup-fields and also define other types to act as a lookup:
```C#
[LookupId(List="Car")]
int CustomerCarId {get;set;}
```
If you use the LookupId-Attribute, the propertyname must end with "Id". The "Id" will be truncated when this field is created. So in the example above this will create a LookupField "CustomerCar" as a lookup to the list "Car".

```C#
[Lookup(List="Car")]
string CustomerCar {get;set;}
```
So in the example above this will create a LookupField "CustomerCar" as a lookup to the list "Car".

## Retrieving values
On ```KeyValuePair<int,string>``` and ```Dictionary<int,string>``` Lookup-Fields will always store the ```Id``` of the LookupValue in the Key and the ```Title```-Field in the Value.

On a complex Type, Awcesome will store Id and Title to the Properties of the same name if present.

When using the ```LookupId```-Attribute, only the Id of the lookup-field will be stored.

When using the ```Lookup```-Attribute, only the Title will be stored if the Property is a string type. In Complex types, ```Id``` and ```Title``` will be stored if the same properties exist in the target-Type.












## Naming
If a field is defined as a lookup-field and no additional information is provided, Awcesome tries to determine the target list by the name

### Lookup


# Lookup - Attributes
Lookup-Fields can be 