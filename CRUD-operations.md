# CRUD operations
Once you created the Lists on SharePoint you can read and write Data to SharePoint. 

## Create 
`InsertItem<T>(T entity)`. 

Example:
```C#
_aweCsomeTable.InsertItem(new Car { 
  Color=Colors.Green,
  Manufacturer="Mazda",
  Seats=2,
  Title="MX5 RF"
});
```

## Read
### Select by Id
`T SelectItemById<T>(int d)`

Example:
```C#
Car firstCar=_aweCsomeTable.SelectItemById(1);
```

### Select by Title
`List<T> SelectItemsByTitle<T>(string title)`

Example:
```C#
Car mazdaMx5Rf=_aweCsomeList.SelectItemsByTitle<Car>("MX5 RF").FirstOrDefault();
```

### Select all Items
`List<T> SelectAllItems<T>()`

Example:
```C#
List<Car> mycars=_aweCsomeList.SelectAllItems<Car>();
```

### Query by single field value
`List<T> SelectItemsByFieldValue<T>(string fieldname, object value)`

Example:
```C#
List<Car> mazdas=_aweCsomeList.SelectItemsByFieldValue<Car>("Manufacturer", "Mazda");
```

### Query by multiple field values
`List<T> SelectItemsByMultipleFieldValues<T>(Dictionary<string,object> conditions, bool isAndCondition=true)
`

Examples: 
```C#
var redMazdas=_aweCSomeTable.SelectItemsByMultipleFieldValues(new Dictionary<string,object> {{ "Manufacturer","Mazda"} {"Color","Red"}});
var japaneseCars=_aweCSomeTable.SelectItemsByMultipleFieldValues(new Dictionary<string,object> {{ "Manufacturer","Mazda"} {"Manufacturer","Toyota"}}, false);
```

### Run custom Query
You also can run CAML-Queries directly. But as this is against the "Entity-framework" rule it is not recommend.

`List<T> SelectItemsByQuery(string query);`

### Counting
Every Select also has Count()-Function:
```C#
int CountItems<T>();
int CountItemsByFieldValue<T>(string fieldname, object value) where T : new();
int CountItemsByMultipleFieldValues<T>(Dictionary<string, object> conditions, bool isAndCondition = true);
int CountItemsByQuery<T>(string query);
```

## Update

### Update an item
`void UpdateItem<T>(T entity)`

Example:
```C#
var car=_aweCsomeTable.SelectItemById<Car>(1);
car.Manfacturer="Toyota";
_aweCsomeTable.UpdateItem(car);
```

### Like item
`T Like<T>(int id, int userId)`

Example:
```C#
_aweCsomeTable.Like<Car>(1, currentUserId);
```

### Unlike an item
`T Unlike<T>(int id, int userId)`

Example:
```C#
_aweCsomeTable.Unlike<Car>(1, currentUserId);
```
## Delete

### Delete by Id
`void DeletItemById<T>(int id);`

Example:
```C#
_aweCsomeTable.DeleteItemById<Car>(1);
```

### Empty List
`void Empty<T>()`

Example:
```C#
_aweCsomeTable.Empty();
```