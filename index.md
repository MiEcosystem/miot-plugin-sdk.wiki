<a name="module_miot"></a>

## miot
米家ReactNative插件SDK

**Export**:   
**Example**  
```js
import {API_LEVEL, Package, Device, Service, Host, Resources, Bluetooth, DeviceProperties} from 'miot'
import {PackageEvent, DeviceEvent, BluetoothEvent} from 'miot'
import SDK from 'miot'

import {ImageButton, InputDialog} from 'miot/ui'
import Res from 'miot/resources'

import Bluetooth from 'miot/Bluetooth'
```

* [miot](#module_miot)
    * [module.exports](#exp_module_miot--module.exports) ⏏
        * [.API_LEVEL](#module_miot--module.exports.API_LEVEL) : <code>int</code>
        * [.Package](#module_miot--module.exports.Package)
        * [.Entrance](#module_miot--module.exports.Entrance)
        * [.PackageEvent](#module_miot--module.exports.PackageEvent)
        * [.Device](#module_miot--module.exports.Device) : <code>IDevice</code>
        * [.DeviceEvent](#module_miot--module.exports.DeviceEvent)
        * [.DeviceProperties](#module_miot--module.exports.DeviceProperties) : <code>IProperties</code>
        * [.Service](#module_miot--module.exports.Service)
        * [.Host](#module_miot--module.exports.Host)
        * [.Resources](#module_miot--module.exports.Resources)
        * [.Bluetooth](#module_miot--module.exports.Bluetooth)
        * [.BluetoothEvent](#module_miot--module.exports.BluetoothEvent)
        * [.SceneType](#module_miot--module.exports.SceneType)

<a name="exp_module_miot--module.exports"></a>

### module.exports ⏏
**Kind**: Exported member  
**Export**:   
<a name="module_miot--module.exports.API_LEVEL"></a>

#### module.exports.API\_LEVEL : <code>int</code>
MIOT SDK 版本

**Kind**: static constant of [<code>module.exports</code>](#exp_module_miot--module.exports)  
**Export**:   
<a name="module_miot--module.exports.Package"></a>

#### module.exports.Package
插件包基本配置
[module:miot/Package](module:miot/Package)

**Kind**: static constant of [<code>module.exports</code>](#exp_module_miot--module.exports)  
**Export**:   
<a name="module_miot--module.exports.Entrance"></a>

#### module.exports.Entrance
插件入口类型
[module:miot/Package~Entrance](module:miot/Package~Entrance)

**Kind**: static constant of [<code>module.exports</code>](#exp_module_miot--module.exports)  
**Export**:   
<a name="module_miot--module.exports.PackageEvent"></a>

#### module.exports.PackageEvent
插件全局事件
[module:miot/Package~PackageEvent](module:miot/Package~PackageEvent)

**Kind**: static constant of [<code>module.exports</code>](#exp_module_miot--module.exports)  
**Export**:   
<a name="module_miot--module.exports.Device"></a>

#### module.exports.Device : <code>IDevice</code>
当前设备
[module:miot/Device](module:miot/Device)

**Kind**: static constant of [<code>module.exports</code>](#exp_module_miot--module.exports)  
**Export**:   
<a name="module_miot--module.exports.DeviceEvent"></a>

#### module.exports.DeviceEvent
设备系统事件
[module:miot/Device~DeviceEvent](module:miot/Device~DeviceEvent)

**Kind**: static constant of [<code>module.exports</code>](#exp_module_miot--module.exports)  
**Export**:   
<a name="module_miot--module.exports.DeviceProperties"></a>

#### module.exports.DeviceProperties : <code>IProperties</code>
当前设备属性缓存
[module:miot/Properties](module:miot/Properties)

**Kind**: static constant of [<code>module.exports</code>](#exp_module_miot--module.exports)  
**Export**:   
<a name="module_miot--module.exports.Service"></a>

#### module.exports.Service
MIOT 提供的云服务
[module:miot/Service](module:miot/Service)

**Kind**: static constant of [<code>module.exports</code>](#exp_module_miot--module.exports)  
**Export**:   
<a name="module_miot--module.exports.Host"></a>

#### module.exports.Host
插件运行环境的本地服务
[module:miot/Host](module:miot/Host)

**Kind**: static constant of [<code>module.exports</code>](#exp_module_miot--module.exports)  
**Export**:   
<a name="module_miot--module.exports.Resources"></a>

#### module.exports.Resources
资源类
[module:miot/resources](module:miot/resources)

**Kind**: static constant of [<code>module.exports</code>](#exp_module_miot--module.exports)  
**Export**:   
<a name="module_miot--module.exports.Bluetooth"></a>

#### module.exports.Bluetooth
蓝牙类
[module:miot/Bluetooth](module:miot/Bluetooth)

**Kind**: static constant of [<code>module.exports</code>](#exp_module_miot--module.exports)  
**Export**:   
<a name="module_miot--module.exports.BluetoothEvent"></a>

#### module.exports.BluetoothEvent
蓝牙事件
[module:miot/Bluetooth~BluetoothEvent](module:miot/Bluetooth~BluetoothEvent)

**Kind**: static constant of [<code>module.exports</code>](#exp_module_miot--module.exports)  
**Export**:   
<a name="module_miot--module.exports.SceneType"></a>

#### module.exports.SceneType
场景类型
[module:miot/service/scene~SceneType](module:miot/service/scene~SceneType)

**Kind**: static constant of [<code>module.exports</code>](#exp_module_miot--module.exports)  
**Export**:   
