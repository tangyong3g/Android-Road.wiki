
## AndroidID

        
	定义
		* A 64-bit number (as a hex string) that is randomly.generated when the user first sets up the device and should remain,constant for the lifetime of the user's device. 
                * 一个64位的 16进制的随机字符串，在第一次设置机器的时候生成的。一直会持续到用户设备的生命周期。除非去重置出厂。刷机器等。

	获取方法 
		* Settings.Secure.getString(context.getContentResolver(), Settings.Secure.ANDROID_ID);  
                * 在数据库中获取出来。

	权限
		* 无

	其它 

	缺点
		* 用户刷机后会重新生成，毕竟概率低现在多数统计是用AndroidID来做用户去重的。 9f9872908893379



## MacAddress

		定义
			WIFI Mac地址。
			Default MAC address reported to a client that does not have the android.permission.LOCAL_MAC_ADDRESS permission. 

		获取方法
			WifiManager得到连接-到到wifiInfo --得到Address

		权限
			android.permission.ACCESS_WIFI_STATE

		其它 
			 默认值  02:00:00:00:00:00
                         并不是所有的6.0+都无法访问，micaddress，华为,OK,Google原生的不行会是默认值。和权限无关。



## IMEI
		定义
			IMEI（International Mobile Equipment Identity）是国际移动设备标识的缩写，IMEI由15位数字(英文字母)组成。
			Returns the unique device ID, for example, the IMEI for GSM and the MEID or ESN for CDMA phones. Return null if device ID is not available.

		获取方法
			TelePhoneManager.getDeviceId(); 
		权限
			android.Manifest.permission#READ_PHONE_STATE READ_PHONE_STATE

		其它 
			在6.0和以上的机器时，需要申请权限。



## InstanceId

		定义
	
			a unique device identifier for your application instance. The result is an app instance scoped identifier that can be used as a key when storing information about the app and is reset if the user re-installs the app.
		 一个程序范围内的唯一值，重新安装后会生成新的。

		获取方法
		
			com.google.android.gms.iid InstanceID

		权限
		
			无

		其它 
			 https://developers.google.com/instance-id/#instance_id_lifecycle
			 在以下情况会发生变化
		
				* App deletes Instance ID
				* Device is factory reset
				* User uninstalls the app
				* User clears app data



## RandomID
	        定义
		获取方法
		权限
		其它 



## AdvertisingId
		定义
			* It is intended that the advertising ID completely replace existing usage of other identifiers for ads purposes (such as use of ANDROID_ID in Settings.Secure) when Google Play Services is available

		获取方法
			*  AdvertisingIdClient.getAdvertisingIdInfo(getApplicationContext());

		权限
			* 无

		其它 
			* 在google服务可用的情况下才能生效。





     




##参考资料: 

https://developer.android.com/training/articles/user-data-permissions.html#version_specific_details_permissions_in_m
https://developers.google.com/instance-id/#instance_id_lifecycle


Demo:
https://github.com/tangyong3g/Android-Road.git  basic-->Unique



