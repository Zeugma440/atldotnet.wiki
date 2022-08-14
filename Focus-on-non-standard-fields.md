# What are non-standard fields ?

A given field is considered "non standard" when :
- The metadata container specification has **a finite set of standard fields** (e.g. ID3v2) and the field you're trying to write is not among them
- The metadata container specification has **rules for field names** (e.g. MP4 where field codes shouldn't be longer than 4 characters) and the field you're trying to write doesn't follow these rules


# How does ATL handle them at read time ?

* If they are mapped to a standard ATL field, they appear as such (e.g. MP4 where `----:com.apple.iTunes:CONDUCTOR` which is mapped as `IMetaData.Conductor`;
* If not, will appear as a key-value pair inside `AdditionalFields`.

## Specifics

### ID3v2

Non-standard fields persisted using the `TXXX` field code appear with their actual field name inside `AdditionalFields`.

Using specifications vocabulary, `AdditionalFields`'s key contains the _Description_ and `AdditionalFields`'s value contains the _Value_.


### MP4/M4A/M4B

Non-standard fields persisted using the `----` field code appear prepended with `----` inside `AdditionalFields` (e.g. if you saved `<name>=my.namespace:MY_CUSTOM_FIELD`, the corresponding `AdditionalFields` key will read `----:my.namespace:MY_CUSTOM_FIELD`)



# How does ATL handle them at write time ?

## General rule

When the field is mapped to a standard ATL field, it is handled by the library. No extra processing is required.

When the metadata container has a "wildcard" field type that can host custom fields (e.g. `TXXX` for ID3v2.4), ATL uses it to write non-standard fields.

If not, the field is ignored and a warning message will be logged to [the ATL logger](https://github.com/Zeugma440/atldotnet/wiki/2.-Software-Architecture#focus--logging).

## Specifics

For any given input field with `<name>` and `<value>` stored into `AdditionalFields` for writing :

### ID3v2

Any field that is outside predefined standards is converted into a `TXXX` field, using the following convention :
* Code : `TXXX`
* Value : `<name>` `\0` `<value>` (where, according to specs, `<name>` is the _Description_ and `<value>` is the _Value_)

### MP4/M4A/M4B

* If `<name>` starts with `WM/`, the field is part of the specific Microsoft `Xtra` atom and is written there;
* If `<name>` is longer than 4 characters, ATL tries to create the field a `----` custom field. To do that, `<name>` **must** contain a namespace. You must provide it by formatting `<name>` in two possible ways :
  * `----` `:` `namespace` `:` `field name`
  * `namespace` `:` `field name`
* If no namespace is provided, the field is ignored


### AIFF

Any field with a `<name>` longer than 4 characters is ignored.


### TwinVQ

Any field with a `<name>` longer than 4 characters is ignored.