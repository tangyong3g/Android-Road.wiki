
### 创建Fragment
      
      实际上创建一个Fragment相对简单，继承至Framgment即可，然后实现里面的关健的方法 onCreateView。

      如下:
 
      class HeadFragment extends Fragment{
 
            public View onCreateView(Inflaout inflaout, ViewGroup container ,  Bundle savedInstanceState){
                      return inflat.inflat(R.layout.fragment,container,false);
            }
      }


### 添加Fragment到Activity中去

可以通过XML布局文件来完成
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="horizontal">


    <fragment
        android:id="@+id/fragment_one"
        android:name="com.sny.tangyong.basic.HeadFragment"
        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        android:layout_weight="1">

    </fragment>


    <fragment
        android:id="@+id/fragment_two"
        android:name="com.sny.tangyong.basic.FragmentTwo"
        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        android:layout_weight="2">

    </fragment>

</LinearLayout>


### 实现Fragment和Activity的通信

在Framment中定义好接口，在Activity中去实现，当frament onAttach 拿到Activity里面的接口转化。完成利用接口引用可以完成信息从Fragment到Activity。



