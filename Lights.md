
# 光照

### 简单光照模型

* ####  环境光(ambient))

>  __环境光__ ：环境光不来自任何特定的方向，它来自某个光源，但是光线却是在场景中四处反射，没有方向可言。环境光照射的物体表面都是均匀照亮的。

1. __没有特定方向__
2. __没有方向可言__
3. __表面均匀加亮__


* ####  散射光(diffuse)

>  __散射光__ ：散射光具有方向性，来自于一个特定的方向。它根据入射光线的角度在表面均匀地反射开来。因此，如果光线直接指向物体表面，它看上去更明亮一些。如果光线是从一个较大的角度照射到物体表面，那么它看上去显得暗一些。

1.  __具有方向性__
2.  __均匀反射__
3.  __和法线光系产生明暗__


* ####  镜面光(specular)


>  __镜面光__ ：和散射光一样，镜面光也具有很强的方向性，但是它的反射角度很锐利，只有沿着一个特定的方向反射。高强度的镜面光倾向于在它照射物体的表面形成一个亮点。由于高度方向性的特点，能否被看到取决于观察者的位置。


1. __有方向性__
2. __只沿着一个特定的方向反射__
3. __形成一个亮点__


    ![效果](https://img-blog.csdn.net/20161125182546626)


* #### 物体的材质(Material)

> 我们并不把物体描述为具有一种特定的颜色,而是认为他由一些具有某种反射属性的材料所组成.指定反射属性的时候,同样指定这种材料对于环境光,散射光,以及镜面光的反射属性.


* #### 光照计算公式
    *  ##### 环境光计算公式
    > 光源的环境光与材质的环境光相乘后计算得到.
    
    ```
    光(R,G,B) x 材质(R',G',B') = (RxR', GxG', BxB')
    ```
    
    *  ##### 散射光计算
    
    ```
    C = max(N*L , 0)*Cmat * Cli 
    ```
    
    * ##### 镜面光计算公式
        1. 计算入射光方向
        2. 计算反射光方向
        3. 计算顶点到相机的方向
        4. 计算反射光与顶点-相机方向的夹角
       
    ``` GLSL
    //计算入射光方向
    vec3 incidenceVector = -surfaceToLight; //a unit vector
    //计算反射光方向（根据入射光方向和法线方向）
    vec3 reflectionVector = reflect(incidenceVector, normal); //also a unit vector
    //计算顶点到相机的方向
    vec3 surfaceToCamera = normalize(cameraPosition - surfacePosition); //also a unit vector
    //计算顶点-相机方向与反射光方向夹角的余弦值
    float cosAngle = max(0.0, dot(surfaceToCamera, reflectionVector));
    //引用镜面光的指数（shinness）
    float specularCoefficient = pow(cosAngle, materialShininess);
    //计算镜面光成分
    vec3 specularComponent = specularCoefficient * materialSpecularColor * light.intensities;
    ```
    
 
 * #### 光的衰减

    > 光线的衰减和光源到物体便面的距离的二次方成反比 
 
    ```GLSL
    a = 1/1+pow(d,2)   
    //k为衰减系数
    a = 1/(1+k*power(d,2))
    ```
    
    
  * #### 平行光
    > 平行光可理解为光源在无穷远的点光源,在OpenGL中平行光不考虑衰减



 * #### 聚光灯
 > 聚光灯和点光源类似,只是聚光灯光照被限制在一个圆锥形状内.相比点光源多出圆锥中线方向,圆锥角度,计算的过程只需要得到聚光灯到顶点与圆锥中线方向的夹角小于ConeAngle，就可以使用点光源的计算方法，否则就让让衰减量最大。

```glsl
// 1. 获取圆锥中心线的方向
vec3 coneDirection = normalize(light.coneDirection);

// 2. 获取顶点到聚光灯灯源的方向
vec3 rayDirection = -surfaceToLight;

// 3.计算二者的角度
float lightToSurfaceAngle = degrees(acos(dot(rayDirection, coneDirection)))

// 4. 判断是否在聚光灯照射下，如果超出，那么衰减最大
if(lightToSurfaceAngle > light.coneAngle){
  attenuation = 0.0;
}
```



    

   

