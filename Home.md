# Attributes
All elements have the same required XML attributes: name, type, source, and id.<br/>
Attributes are key value pairs with the pattern `key="value"`.<br/>

| Key    | Constraint                                                                                                 |
|--------|------------------------------------------------------------------------------------------------------------|
| name   | any String                                                                                                 |
| type   | any valid [type](#types)                                                                                   |
| source | the name of any [source](#source)                                                                          |
| id     | any string that uniquely identifies this element. A pattern of `ID_AUTHOR_SOURCE_TYPE_NAME` is recommended |

For example the Auril [Deity](#deity):
```xml
<element name="Auril" type="Deity" source="Player’s Handbook" id="ID_WOTC_PHB_DEITY_AURIL">
</element>
```
