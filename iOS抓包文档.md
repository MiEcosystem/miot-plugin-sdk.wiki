## 背景

SDK中的接口大部分都涉及到网络请求，开发者在使用SDK时难免会遇到一些问题。为了加强开发者的问题自排查能力，以及在提工单时能给我们提供更直接有效的信息，需要教会开发者如何抓包米家APP的网络请求。

## 教程

工具：Charles：https://www.charlesproxy.com/

此次教程以iPhone 7为例进行教学，iOS版本为13.3，本地操作系统为Mac

**抓包前确保手机和电脑处于同一局域网下**

### 1、下载证书

打开Charles，下载证书有两种方式

#### 一、浏览器下载证书

此方式在Mac系统下成功率较高，Windows系统下可能出现无法下载的情况，此时建议使用方案二

1、首先打开Charles，Help->SSL Proxying->Install Charles Root Certificate on a Mobile Device or Remote Browser

![img](https://user-images.githubusercontent.com/85099657/121151230-c31bb080-c876-11eb-9d51-1b94de413af9.png)

会弹出如下窗口

![img](https://user-images.githubusercontent.com/85099657/121151246-c57e0a80-c876-11eb-972e-717e19802ab4.png)



2、设置手机HTTP代理，主机名填上图中的ip部分10.224.206.77，端口也是，此处填8888

<img src="https://user-images.githubusercontent.com/85099657/121151256-c747ce00-c876-11eb-9bab-ed172e161883.png" alt="img" width="40%" height="60%" /><img src="https://user-images.githubusercontent.com/85099657/121151256-c747ce00-c876-11eb-9bab-ed172e161883.png" alt="img" width="40%" height="60%" />

3、设置好后随便进行一次网络请求，Charles会弹出提示框，点击Allow

<img src="https://user-images.githubusercontent.com/85099657/121151275-ca42be80-c876-11eb-893a-976226859bdc.png" alt="img" width="80%" height="100%" />

4、打开Safari浏览器，输入地址: chls.pro/ssl，在弹窗中点击允许，下载证书

<img src="https://user-images.githubusercontent.com/85099657/121151278-cc0c8200-c876-11eb-806c-4ce13f927e7e.png" alt="img" width="40%" height="60%" /><img src="https://user-images.githubusercontent.com/85099657/121151301-d0389f80-c876-11eb-90b8-87575b5775f0.png" alt="img" width="40%" height="60%" />

#### 二、电脑传输证书

使用Mac的 **隔空投送** 传递证书给iPhone

1、下载证书到Mac本地， 打开Charles，Help->SSL Proxying->Save Charles Root Certificate...

<img src="https://user-images.githubusercontent.com/85099657/121151307-d169cc80-c876-11eb-8bed-baf427b947dc.png" alt="img" width="80%" height="0%" />

2、打开Mac和iPhone的**隔空投送**，将下载到Mac本地的证书传递给iPhone

### 2、信任证书

在iOS在系统版本高于10的机型上，需要在 **设置->通用->关于本机->证书信任设置** 中信任证书

首先安装证书，在**设置->通用->描述文件与设备管理** 中

<img src="https://user-images.githubusercontent.com/85099657/121151322-d464bd00-c876-11eb-9262-9a45f9c3d7e5.png" alt="img" width="40%" height="60%" /><img src="https://user-images.githubusercontent.com/85099657/121151331-d6c71700-c876-11eb-8c80-4379a3807141.png" alt="img" width="40%" height="60%" />

<img src="https://user-images.githubusercontent.com/85099657/121151338-d7f84400-c876-11eb-9e90-a5557f338510.png" alt="img" width="40%" height="60%" /><img src="https://user-images.githubusercontent.com/85099657/121151344-d9297100-c876-11eb-9638-6c1eedcfaea1.png" alt="img" width="40%" height="60%" />


信任证书，找到**设置->通用->关于本机->证书信任设置** 打开证书的开关，点击继续即可

<img src="https://user-images.githubusercontent.com/85099657/121151350-daf33480-c876-11eb-8a51-27fc6691af28.png" alt="img" width="40%" height="60%" /><img src="https://user-images.githubusercontent.com/85099657/121151358-dc246180-c876-11eb-9f29-9567de5a65b0.png" alt="img" width="40%" height="60%" />


### 3、打开抓包开关

经过上述步骤就已经可以在Charles上看到米家APP传输的数据了，不过是APP加密后的数据，要看到明文数据还得在APP中打开抓包模式。

![img](https://user-images.githubusercontent.com/85099657/121151363-dd558e80-c876-11eb-94fc-bc91d7ba0a3f.png)


iOS米家APP抓包需要在http://d.7short.com/mijiadevelopment (密码:keliyuan)下载DB包，登录开发者账号，在“我的”->“开发者选项”->“开发者模式”->“其他设置”中打开“是否开启抓包模式”即可。

<img src="https://user-images.githubusercontent.com/85099657/121151371-de86bb80-c876-11eb-979d-5e836ccec5b8.png" alt="img" width="40%" height="60%" /><img src="https://user-images.githubusercontent.com/85099657/121151380-e0507f00-c876-11eb-86ef-8e34b893bd33.png" alt="img" width="40%" height="60%" />


打开开关后在某些情况下可能还是无法看到明文数据，退出APP重进一次即可。

米家APP的所有网络请求都在https://api.io.mi.com/app 下，其中插件请求的接口大部分都在v2下。

<img src="https://user-images.githubusercontent.com/85099657/121151386-e21a4280-c876-11eb-94b5-08c52309772b.png" alt="img" style="zoom: 50%;" />


Charle中选中某个接口，右边窗口选择Content->Form，就能看到这个接口的数据请求与返回。

<img src="https://user-images.githubusercontent.com/85099657/121151390-e34b6f80-c876-11eb-8c2f-9bb456cf02fc.png" alt="img" />