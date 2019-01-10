<a name="module_miot/Properties"></a>

## miot/Properties
用于设备属性集合的本地缓存工具类

**Export**:   
**Example**  
```js
//加载根设备的属性缓存对象
  import {Device, DeviceProperties} from "miot" 
  
  const eventSubscription = DeviceProperties.addListener(["prop1", "prop2"], deviceProps=>{
     
  })
   
  ...

  Device.getDeviceWifi().loadProperties("prop1", "prop2")
     .then(propsMap=>{
         DeviceProperties.setProperties(propsMap).notifyPropertiesChanged();
      })
     .catch(err=>{})

   ...
   eventSubscription.remove()
```
**Example**  
```js
//创建新的设备属性缓存对象
  import {createProperties} from "miot/Properties"
  const myDeviceProperties = createProperties();

  ...

  myDeviceProperties.clear();
```

* [miot/Properties](#module_miot/Properties)
    * _static_
        * [.createProperties](#module_miot/Properties.createProperties)
        * [.RootDeviceProperties](#module_miot/Properties.RootDeviceProperties)
    * _inner_
        * [~IProperties](#module_miot/Properties..IProperties)
            * [.getProperty(name)](#module_miot/Properties..IProperties+getProperty)
            * [.setProperty(name, value)](#module_miot/Properties..IProperties+setProperty) ⇒ <code>IProperties</code>
            * [.getPropertyNames()](#module_miot/Properties..IProperties+getPropertyNames) ⇒ <code>Set.&lt;string&gt;</code>
            * [.hasProperty(name)](#module_miot/Properties..IProperties+hasProperty) ⇒ <code>boolean</code>
            * [.removeProperty(name)](#module_miot/Properties..IProperties+removeProperty) ⇒ <code>IProperties</code>
            * [.removeProperties(...names)](#module_miot/Properties..IProperties+removeProperties) ⇒ <code>IProperties</code>
            * [.removeAllProperties()](#module_miot/Properties..IProperties+removeAllProperties) ⇒ <code>IProperties</code>
            * [.isPropertyChanged(name)](#module_miot/Properties..IProperties+isPropertyChanged) ⇒ <code>boolean</code>
            * [.getProperties(...names)](#module_miot/Properties..IProperties+getProperties) ⇒ <code>Map.&lt;string, object&gt;</code>
            * [.setProperties(nameValues, nameConvertor)](#module_miot/Properties..IProperties+setProperties)
            * [.addListener(names, callback)](#module_miot/Properties..IProperties+addListener) ⇒ <code>EventSubscription</code>
            * [.notifyPropertiesChanged(...names)](#module_miot/Properties..IProperties+notifyPropertiesChanged) ⇒ <code>IProperties</code>
            * [.triggerListeners(...names)](#module_miot/Properties..IProperties+triggerListeners) ⇒ <code>IProperties</code>
            * [.removeListeners(...names)](#module_miot/Properties..IProperties+removeListeners) ⇒ <code>IProperties</code>
            * [.removeAllListeners()](#module_miot/Properties..IProperties+removeAllListeners) ⇒ <code>IProperties</code>
            * [.clear()](#module_miot/Properties..IProperties+clear) ⇒ <code>IProperties</code>

<a name="module_miot/Properties.createProperties"></a>

### miot/Properties.createProperties
创建一个新的属性缓存对象

**Kind**: static constant of [<code>miot/Properties</code>](#module_miot/Properties)  
<a name="module_miot/Properties.RootDeviceProperties"></a>

### miot/Properties.RootDeviceProperties
根设备属性缓存对象

**Kind**: static constant of [<code>miot/Properties</code>](#module_miot/Properties)  
<a name="module_miot/Properties..IProperties"></a>

### miot/Properties~IProperties
**Kind**: inner interface of [<code>miot/Properties</code>](#module_miot/Properties)  

* [~IProperties](#module_miot/Properties..IProperties)
    * [.getProperty(name)](#module_miot/Properties..IProperties+getProperty)
    * [.setProperty(name, value)](#module_miot/Properties..IProperties+setProperty) ⇒ <code>IProperties</code>
    * [.getPropertyNames()](#module_miot/Properties..IProperties+getPropertyNames) ⇒ <code>Set.&lt;string&gt;</code>
    * [.hasProperty(name)](#module_miot/Properties..IProperties+hasProperty) ⇒ <code>boolean</code>
    * [.removeProperty(name)](#module_miot/Properties..IProperties+removeProperty) ⇒ <code>IProperties</code>
    * [.removeProperties(...names)](#module_miot/Properties..IProperties+removeProperties) ⇒ <code>IProperties</code>
    * [.removeAllProperties()](#module_miot/Properties..IProperties+removeAllProperties) ⇒ <code>IProperties</code>
    * [.isPropertyChanged(name)](#module_miot/Properties..IProperties+isPropertyChanged) ⇒ <code>boolean</code>
    * [.getProperties(...names)](#module_miot/Properties..IProperties+getProperties) ⇒ <code>Map.&lt;string, object&gt;</code>
    * [.setProperties(nameValues, nameConvertor)](#module_miot/Properties..IProperties+setProperties)
    * [.addListener(names, callback)](#module_miot/Properties..IProperties+addListener) ⇒ <code>EventSubscription</code>
    * [.notifyPropertiesChanged(...names)](#module_miot/Properties..IProperties+notifyPropertiesChanged) ⇒ <code>IProperties</code>
    * [.triggerListeners(...names)](#module_miot/Properties..IProperties+triggerListeners) ⇒ <code>IProperties</code>
    * [.removeListeners(...names)](#module_miot/Properties..IProperties+removeListeners) ⇒ <code>IProperties</code>
    * [.removeAllListeners()](#module_miot/Properties..IProperties+removeAllListeners) ⇒ <code>IProperties</code>
    * [.clear()](#module_miot/Properties..IProperties+clear) ⇒ <code>IProperties</code>

<a name="module_miot/Properties..IProperties+getProperty"></a>

#### iProperties.getProperty(name)
获取属性

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  

| Param | Type |
| --- | --- |
| name | <code>\*</code> | 

<a name="module_miot/Properties..IProperties+setProperty"></a>

#### iProperties.setProperty(name, value) ⇒ <code>IProperties</code>
设置属性, 同时将设置属性数值被改变

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  

| Param | Type |
| --- | --- |
| name | <code>\*</code> | 
| value | <code>\*</code> | 

<a name="module_miot/Properties..IProperties+getPropertyNames"></a>

#### iProperties.getPropertyNames() ⇒ <code>Set.&lt;string&gt;</code>
获取所有的属性名

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  
<a name="module_miot/Properties..IProperties+hasProperty"></a>

#### iProperties.hasProperty(name) ⇒ <code>boolean</code>
判断是否存在某个属性

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  

| Param | Type |
| --- | --- |
| name | <code>\*</code> | 

<a name="module_miot/Properties..IProperties+removeProperty"></a>

#### iProperties.removeProperty(name) ⇒ <code>IProperties</code>
删除属性

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | 属性名称, 如果为*则表示删除所有属性 |

<a name="module_miot/Properties..IProperties+removeProperties"></a>

#### iProperties.removeProperties(...names) ⇒ <code>IProperties</code>
删除一系列属性

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  

| Param | Type | Description |
| --- | --- | --- |
| ...names | <code>Array.&lt;string&gt;</code> | 如果第一个 name 为*, 则表示删除所有属性 |

<a name="module_miot/Properties..IProperties+removeAllProperties"></a>

#### iProperties.removeAllProperties() ⇒ <code>IProperties</code>
删除所有属性

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  
<a name="module_miot/Properties..IProperties+isPropertyChanged"></a>

#### iProperties.isPropertyChanged(name) ⇒ <code>boolean</code>
某个属性值是否被改变过

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  

| Param | Type |
| --- | --- |
| name | <code>\*</code> | 

<a name="module_miot/Properties..IProperties+getProperties"></a>

#### iProperties.getProperties(...names) ⇒ <code>Map.&lt;string, object&gt;</code>
批量获取属性的 Map

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  

| Param | Type | Description |
| --- | --- | --- |
| ...names | <code>\*</code> | 属性名 |

<a name="module_miot/Properties..IProperties+setProperties"></a>

#### iProperties.setProperties(nameValues, nameConvertor)
批量设置属性值

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| nameValues | <code>\*</code> |  | -属性数值map, 可以为Map<string, object>或object |
| nameConvertor | <code>function</code> | <code></code> | -转换属性名, 如果没有则不转换 |

**Example**  
```js
Map map = new Map();
    map.set("a", 1)
    map.set("b", 2)
    myDeviceProperties.setProperties(map, n=>n.startsWith("prop.")?n.substr(5):n)     
    
```
**Example**  
```js
myDeviceProperties.setProperties({a:1, "b":2})
```
<a name="module_miot/Properties..IProperties+addListener"></a>

#### iProperties.addListener(names, callback) ⇒ <code>EventSubscription</code>
监听属性变化事件

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  

| Param | Type | Description |
| --- | --- | --- |
| names | <code>\*</code> | 要监听的属性名, 可以为string 或数组, 如果为*则表示监听所有的属性变化 |
| callback | <code>\*</code> |  |

**Example**  
```js
const eventSubscription = myDeviceProperties.addListener("prop1", (deviceProperties)=>{...})
     ...
     eventSubscription.remove()
```
**Example**  
```js
const sub =  myDeviceProperties.addListener("*", (deviceProperties)=>{...})
     ...    
     sub.remove()
```
**Example**  
```js
const sub = myDeviceProperties.addListener(["prop1", "prop2"], (deviceProperties)=>{...})
     ...
     sub.remove()
```
<a name="module_miot/Properties..IProperties+notifyPropertiesChanged"></a>

#### iProperties.notifyPropertiesChanged(...names) ⇒ <code>IProperties</code>
检查并触发属性变化事件, 一般情况下, 在设置了新的属性数值后, 应该调用此方法触发监听事件

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  

| Param | Type | Description |
| --- | --- | --- |
| ...names | <code>\*</code> | 属性名, 如果为空或 names[0]=="*" 则自动检查所有的属性变化 |

**Example**  
```js
myDeviceProperties.notifyPropertiesChanged()
     myDeviceProperties.notifyPropertiesChanged("*")
```
**Example**  
```js
myDeviceProperties.notifyPropertiesChanged("prop1", "prop2")
```
<a name="module_miot/Properties..IProperties+triggerListeners"></a>

#### iProperties.triggerListeners(...names) ⇒ <code>IProperties</code>
强制触发属性相关事件,但不会检查相关属性是否已经改变

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  

| Param | Type | Description |
| --- | --- | --- |
| ...names | <code>\*</code> | 如果names[0]=="*"则表示触发所有的事件 |

<a name="module_miot/Properties..IProperties+removeListeners"></a>

#### iProperties.removeListeners(...names) ⇒ <code>IProperties</code>
删除属性相关的事件

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  

| Param | Type | Description |
| --- | --- | --- |
| ...names | <code>\*</code> | 属性名, 如果 names[0] == "*", 表示删除所有事件监听 |

<a name="module_miot/Properties..IProperties+removeAllListeners"></a>

#### iProperties.removeAllListeners() ⇒ <code>IProperties</code>
删除所有的事件监听

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  
<a name="module_miot/Properties..IProperties+clear"></a>

#### iProperties.clear() ⇒ <code>IProperties</code>
清除缓存并删除所有的事件监听

**Kind**: instance method of [<code>IProperties</code>](#module_miot/Properties..IProperties)  
