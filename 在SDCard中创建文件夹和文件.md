

[X] 外部存储和内部存储的区别?
[X] 外部存储和内部存储分别用在什么时候?
[X] 在版本上面的处理方法。
[X] 常用的函数。
[X] 在SD卡根目录创建文件夹.



	* 外部存储和内部存储的区别



内部存储

	* 
		*  它始终可用。
		*   默认情况下只有您的应用可以访问此处保存的文件。
		*  当用户卸载您的应用时，系统会从内部存储中删除您的应用的所有文件。
		*  当您希望确保用户或其他应用均无法访问您的文件时，内部存储是最佳选择。




外部存储



	* 
		* 
			* 它并非始终可用，因为用户可采用 USB 存储的形式装载外部存储，并在某些情况下会从设备中将其删除。
			* 它是全局可读的，因此此处保存的文件可能不受您控制地被读取。
			* 当用户卸载您的应用时，只有在您通过getExternalFilesDir() 将您的应用的文件保存在目录中时，系统才会从此处删除您的应用的文件。







	* 使用场景

     
          内部存储


	* 
		* 
			*                     当您希望确保用户或其他应用均无法访问您的文件时，内部存储是最佳选择。




        外部存储 


	* 
		* 
			*                 对于无需访问限制以及您希望与其他应用共享或允许用户使用电脑访问的文件，外部存储是最佳位置。 








	*  在不同版本兼容性问题



	* 
		* 
			*                 在 target设置22以前原来的API可以生效，以后的话会转移到external/ AppFolder下面去。建议这样去做。






	* 常用函数



	* 
		* 
			*       Context.getFilesDir();      内部存储 。                                                             dir/data/user/0/com.sny.tangyong.androiddemo/files
			*       Context.getCacheDir();    内部存储cache文件夹不希望被其它程序访问。 dir/data/user/0/com.sny.tangyong.androiddemo/cache 
			*       Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_DCIM);   外部存储 公共的目录  /storage/emulated/0/DCIM
			*       Context.getExternalFilesDir(null);  外部存储但是会创建和程序名一样的文件夹便于管理     /storage/emulated/0/Android/data/com.sny.tangyong.androiddemo/files 








	* 在SD卡根目录创建文件夹



     note: 

	* 
		* 
			* 当target设置成22的时候可以生效 [在SD卡根目录创建文件夹]。高于22都无法创建。 
			* 当运行版本在6.0以下时都可以。           
			* 在6.0以后，建议用Context.getExternalFilesDir(null);来获取外部文件夹，这样是更方便管理和分类。




     


more detail resource 


      https://developer.android.com/training/basics/data-storage/files.html
        demo:   https://github.com/tangyong3g/Android-Road/   Basic --Other -- FileInfo


     
               

