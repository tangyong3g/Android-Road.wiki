

[ ]怎么样定义一个设备。
[ ]处理样处理高于Android M的机器，并且不要搞那么多的权限。


Determine the device your instance is running on

In this case, you need a unique identifier to determine which device the instance of your app is running on.
Applications may have device-specific preferences or messaging (e.g., saving a device-specific playlist for a user in the cloud so that they can have a different playlist for their car and at home). A common solution is to leverage device identifiers such as Device IMEI, but this requires the Device ID and call information permission group (PHONE in M+). It also uses an identifier which cannot be reset and is shared across all apps.
There are two alternatives to using these types of identifiers:

	1. Use the com.google.android.gms.iid InstanceID API. getInstance(Context context).getID() will return a unique device identifier for your application instance. The result is an app instance scoped identifier that can be used as a key when storing information about the app and is reset if the user re-installs the app.
	2. Create your own identifier that’s scoped to your app’s storage using basic system functions like randomUUID().




Create a unique identifier for advertising or user analyticsIn this case, you need a unique identifier for building a profile for users who are not signed in to your app (e.g., for ads targeting or measuring conversions).
Building a profile for advertising and user analytics sometimes requires an identifier that is shared across other applications. Common solutions for this involve leveraging device identifiers such as Device IMEI, which requires the Device ID and call information permission group (PHONE in API level 23+) and cannot be reset by the user. In any of these cases, in addition to using a non-resettable identifier and requesting a permission that might seem unusual to users, you will also be in violation of the Play Developer Program Policies.
Unfortunately, in these cases using the com.google.android.gms.iid InstanceID API or system functions to create an app-scoped ID are not appropriate solutions because the ID may need to be shared across apps. An alternative solution is to use the Advertising Identifier available from the AdvertisingIdClient.Info class via the getId() method. You can create an AdvertisingIdClient.Info object using thegetAdvertisingIdInfo(Context) method and call the getId() method to use the identifier. Note that this method is blocking, so you should not call it from the main thread; a detailed explanation of this method is available here.






	* AndroidID
	* 
		* 定义
		* 
			* A 64-bit number (as a hex string) that is randomly.generated when the user first sets up the device and should remain,constant for the lifetime of the user's device. 
			* 一个64位的 16进制的随机字符串，在第一次设置机器的时候生成的。一直会持续到用户设备的生命周期。除非去重置出厂。刷机器等。

		* 获取方法
		* 
			* Settings.Secure.getString(context.getContentResolver(), Settings.Secure.ANDROID_ID);  
			* 在数据库中获取出来。

		* 权限
		* 
			* 无

		* 其它 
		* 
			* /

		* 缺点
		* 
			* 用户刷机后会重新生成，毕竟概率低现在多数统计是用AndroidID来做用户去重的。 9f9872908893379


	* MacAddress
	* 
		* 定义
		* 
			* WIFI Mac地址。
			* Default MAC address reported to a client that does not have the android.permission.LOCAL_MAC_ADDRESS permission. 

		* 获取方法
		* 
			* WifiManager得到连接-到到wifiInfo --得到Address

		* 权限
		* 
			* android.permission.LOCAL_MAC_ADDRESS

		* 其它 
		* 
			* 默认值  02:00:00:00:00:00


	* IMEI
	* 
		* 定义
		* 
			*  IMEI（International Mobile Equipment Identity）是国际移动设备标识的缩写，IMEI由15位数字(英文字母)组成。
			*  Returns the unique device ID, for example, the IMEI for GSM and the MEID or ESN for CDMA phones. Return null if device ID is not available.

		* 获取方法
		* 
			* TelePhoneManager.getDeviceId(); 

		* 权限
		* 
			* android.Manifest.permission#READ_PHONE_STATE READ_PHONE_STATE

		* 其它 
		* 
			* 在6.0和以上的机器时，需要申请权限。


	* InstanceId
	* 
		* 定义
		* 
			* a unique device identifier for your application instance. The result is an app instance scoped identifier that can be used as a key when storing information about the app and is reset if the user re-installs the app.
			* 一个程序范围内的唯一值，重新安装后会生成新的。

		* 获取方法
		* 
			* com.google.android.gms.iid InstanceID

		* 权限
		* 
			* 无

		* 其它 
		* 
			* https://developers.google.com/instance-id/#instance_id_lifecycle
			* 在以下情况会发生变化
			* 
				* App deletes Instance ID
				* Device is factory reset
				* User uninstalls the app
				* User clears app data



	* RandomID
	* 
		* 定义
		* 
			* 


		* 获取方法
		* 
			* 


		* 权限
		* 
			* 


		* 其它 
		* 
			* 



	* AdvertisingId
	* 
		* 定义
		* 
			* It is intended that the advertising ID completely replace existing usage of other identifiers for ads purposes (such as use of ANDROID_ID in Settings.Secure) when Google Play Services is available

		* 获取方法
		* 
			*  AdvertisingIdClient.getAdvertisingIdInfo(getApplicationContext());

		* 权限
		* 
			* 无

		* 其它 
		* 
			* 在google服务可用的情况下才能生效。





     




参考资料: 




https://developer.android.com/training/articles/user-data-permissions.html#version_specific_details_permissions_in_m


