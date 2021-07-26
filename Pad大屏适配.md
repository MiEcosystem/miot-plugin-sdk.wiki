## 注意事项

1、请确保本地SDK版本在10052及以上，使用```Host.isPad```即可判断是否为Pad设备

2、在Pad上请取消```Orientation.lockToXXX```API，否者会导致屏幕无法转动

3、Pad上所有的插件都是竖屏展示的，即使物理设备横屏了，插件的小窗依旧是竖屏的，所以开发者如果发现设备横屏后自己的插件UI有问题，请先自查一下是不是使用的了```Orientation.addOrientationListener```来适配横屏时的UI，从而导致在Pad上因看不到横屏效果而显示异常

## 常见问题

### 1、Android平板设备上转屏后插件退出到首页，APP界面异常

如果在Android上适配平板时发现以下现象

竖屏时↓                                                           转屏后↓

<img src="https://user-images.githubusercontent.com/85099657/126947278-e5b98374-8984-4d3e-a174-fed348be663d.png" width="30%" height="30%" /> <img src="https://user-images.githubusercontent.com/85099657/126947297-bb48d5f7-040c-476b-ae29-7e03b1cb9b24.png" width="50%" height="50%"/>


这是rom的问题，米家APP还未适配平行视界，请在手机“设置”->"应用"->“平行视界”中关闭米家APP的开关，就不会有这个问题了