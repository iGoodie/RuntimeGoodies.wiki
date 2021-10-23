# 📚 Goodie Queries
Goodie Queries are a way to query data from GoodieObjects and GoodieArrays with a Goodie Path. They can also be used to set a value at given Goodie Path.

Goodie Paths are constructed using those basic statements:
- Target a field of an object: `.fieldName`
- Target an index of an array: `[0]`

Goodie Paths **MUST** start with `$`, which represents the root.

## 📖 Fetch data via Goodie Query
```java
GoodieObject goodieObject = ... // Omitted for simplicity
GoodieQuery.query(goodieObject, "$.field1.field2.array[5]");
// This will return the value at index=5, or null if does not exist.
```

## 📖 Set data via Goodie Query
```java
GoodieObject goodieObject = ... // Omitted for simplicity
GoodieQuery.set(goodieObject, "$.field1.field2.array[5]", GoodiePrimitive.from("Hello!"));
// This will set the value at index=5.
// If given path does not exist, it will create to make given Goodie Path exist!
```

## 📖 Save GoodieQuery for Reusage
Using `GoodieParser`, a Goodie Query statement can be parsed, and saved for reusage later.
```java
GoodieQuery query = new GoodieParser("$.field1.field2.array[5]").parse();
query.query(...);
```