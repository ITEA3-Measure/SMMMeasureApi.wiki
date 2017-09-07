Measure properties allow to parametrise the execution of an SMM Measure. When a measure is registred on the Measure Platform, this properties are defined during the creation of measure instance.

![](http://img11.hostingpics.net/pics/127316properties.png)


## Property Definition

Properties are defined in the MetaData.xml file.  They are identified by their name.

```xml
    <scopeProperties defaultValue="0" name="MinRange">
        <description>Min range of RandomGenerator</description>
    </scopeProperties>
    <scopeProperties defaultValue="100" name="MaxRange">
        <description>Max range of RandomGenerator</description>
    </scopeProperties>
```

## Usage of properties in the measure implementation

* **Retrieve property**

```Java
String maxRange = getProperty("MaxRange");
```

* **Update Property**: a measure can update the value of a property. The next execution of this measure will access the updated value.

```Java
 getProperties().put("LastUpdate",new Long(new Date().getTime()).toString());
```
