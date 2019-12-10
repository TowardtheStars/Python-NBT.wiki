
```python
from python_nbt import nbt
```

This is the basic module of this package. It contains everything you need to read, edit and write NBT format files such as *.mca, *.dat inside Minecraft saves folder, *.nbt, and so on. Also, it can export your NBT to json and import them json!

## Classes

### NBTTagBase(object)

Also named and can be referred as "TAG_Base", which is the name on [Minecraft Wiki](https://minecraft.gamepedia.com/NBT_format). This is the super class for all other NBT types and as a result, DO NOT instanciate this class directly. Use its subclasses instead.

#### Initializer

`NBTTagBase(value=None, **kwargs)`

| Parameter | Default Value | Description |
|--|--|
|

**NO, PLEASE DON'T USE THIS**

#### Properties

| Name | Description | Get | Set |
|------|-------------|-----|-----|
| `type_id` | NBT type id, always an `int` | ✔ |  |
| `value` | Value stored in NBT | ✔ |  |

#### Methods

##### `json_obj(self, full_json=True)`
Return an object that can be accepted by `json` module built in Python.

| Parameter | Default Value | Description |
|-------|----|---------|
| `full_json` | `True` | When is `True` by default, function will return a dict containing tag type id and its values. When set as `False`, function will return an object that omits tag type id and can be accepted by `json` module containing only this tag's value.|

For example, in IDLE

```python
>>> nbt_str = nbt.NBTTagString('I\'m a string!')
>>> nbt_str.json_obj()
{'type_id': 8, 'value': "I'm a string!"}
>>> a.json_obj(False)
"I'm a string!"
```

#### Magic methods overriden

##### `__eq__` (`tag == obj`)

Equals when:

- NBTTagBase or its subclasses: `True` for same `type_id` and same `value`, `False` for otherwise.
- Other types: `True` when `value` equals `obj`, `False` for otherwise

Of course `!=` is also overriden automatically.

##### `__str__` (`str(tag)`)

Returns `str(tag.json_obj())`

##### `__repr__` (`repr(tag)`)

Returns `repr(tag.json_obj())`

### NBTTagSingleValue(NBTTagBase)

Base class for NBTTagByte, NBTTagShort, NBTTagInt, NBTTagLong, NBTTagFloat, NBTTagDouble, and NBTTagString. Added validator for those types.
If applied invalid values, it will raise an `ValueError`.

Use subclasses instead.

#### Properties (Overriden)

| Name | Description | Get | Set |
|------|-------------|-----|-----|
| `value` | Value stored in NBT | ✔ | ✔ |

#### Subclasses

| Class | Description | Value Requirements |
|------|-------|---------|
| NBTTagByte | Class for TAG_Byte | integer in `range(-128, 128)` |
| NBTTagShort | Class for TAG_Short | integer in `range(-65536, 65536)` |
| NBTTagInt | Class for TAG_Int | integer in `range(-2,147,483,648‬, 2,147,483,648‬)` |
| NBTTagLong | Class for TAG_Long | interger in `range(-9,223,372,036,854,775,808‬, 9,223,372,036,854,775,808‬)` |
| NBTTagFloat | Class for TAG_Float | `float` | 
| NBTTagDouble | Class for TAG_Double | `float` |
| NBTTagString | Class for TAG_String | string with 65535 bytes or less |

### NBTTagContainerList (NBTTagBase, _util.RestrictedList)

Base class for NBTTagList, NBTTagByteArray, NBTTagIntArray, and NBTTagLongArray. Added validator for entries.
If applied invalid values, it will raise an `ValueError`.

Use subclasses instead.

This class is also a subclass of `list`, so feel free to use its subclasses like `list`s. 

#### Properties (Overriden)

| Name | Description | Get | Set |
|------|-------------|-----|-----|
| `value` | Value list stored in NBT | ✔ |  |

#### Subclasses

| Class | Description | Valid entries |
|-------|-------------|---------------|
| NBTTagByteArray | Class for TAG_Byte_Array | integer in `range(-128, 128)` |
| NBTTagIntArray | Class for TAG_Int_Array | integer in `range(-2,147,483,648‬, 2,147,483,648‬)` |
| NBTTagLongArray | Class for TAG_Long_Array | interger in `range(-9,223,372,036,854,775,808‬, 9,223,372,036,854,775,808‬)` |
| [NBTTagList](#nbttaglist) | Class for TAG_List | instances of NBTTagBase |

### NBTTagList(NBTTagContainerList)



