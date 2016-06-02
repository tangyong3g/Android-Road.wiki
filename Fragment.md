

## 创建Fragment
      
      实际上创建一个Fragment相对简单，继承至Framgment即可，然后实现里面的关健的方法 onCreateView。
 
      class HeadFragment extends Fragment{
 
            public View onCreateView(Inflaout inflaout, ViewGroup container ,  Bundle savedInstanceState){
                      return inflat.inflat(R.layout.fragment,container,false);
            }
      }