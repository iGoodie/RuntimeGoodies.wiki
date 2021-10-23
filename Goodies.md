# 📚 Goodie Elements
Goodies are runtime-only entities to hold data. They have a JSON-like structure.

### 📕 GoodieNull
- GoodieNull objects represent a `null`, `nil` or `undefined` value.
- JSON equivalent: `null`

### 📙 GoodiePrimitive
- GoodiePrimitive objects wrap Java primitives (Numerals, `String`, `char` and `boolean`)
- JSON equivalent: `1`, `"Foo"`,  `true`, `false`

### 📗 GoodieArray
- GoodieArray objects wrap other GoodieElements in an indexed manner.
- Implements `List<GoodieElement>`, therefore all the `List` methods are available.
- JSON equivalent: `[]`, `[1, 2, 3]`, `[1, "Foo", true, [1, 2, 3]]`

### 📘 GoodieObject
- GoodieObject objects wrap maps String keys to GoodieElements.
- Implements `Map<String, GoodieElement>`, therefore all the `Map` methods are available.
- JSON equivalent: `{}`, `{"name": "John", age: 5, friends:["Sue"]}`

# 📚 Examples
1. GoodieElements can be manually initialized and popularized.
```java
GoodieObject goodieObject = new GoodieObject();
goodieObject.put("name", new GoodiePrimitive("John Doe"));
goodieObject.put("age", new GoodieNull());

GoodieArray friendsList = new GoodieArray();
friendsList.add(GoodiePrimitive.from("John"));
friendsList.add(GoodiePrimitive.from("Patrick"));
friendsList.add(GoodiePrimitive.from("Sue"));
goodieObject.put("friends", friendsList);

Map<String, Object> attributes = new HashMap<>();
attributes.put("profession", "Warrior");
attributes.put("STR", 10);
attributes.put("AGI", 10);
goodieObject.put("attributes", GoodieElement.from(attributes));

System.out.println(goodieObject);
// {name="John Doe", attributes={profession="Warrior", STR=10i, AGI=10i}, age=Null, friends=["John", "Patrick", "Sue"]}
```

2. GoodiePrimitives can be parsed from other file formats via GoodieFormat implementations. (There's a built-in GoodieFormat for parsing from Google's GSON) ([see Goodie Formats Page](wiki/Goodie-Formats))
```java
GsonGoodieFormat gsonGoodieFormat = new GsonGoodieFormat();

// Read Goodie from runtime JSON objects
JsonObject jsonObject = new JsonObject();
jsonObject.add("name", new JsonPrimitive("John Doe"));
GoodieObject goodieObject = gsonGoodieFormat.writeToGoodie(jsonObject);

// Read Goodie from JSON string
GoodieObject goodieObject = gsonGoodieFormat.readGoodieFromString("{\"name\": \"John Doe\"}");

System.out.println(goodieObject);
// {name="John Doe"}
```