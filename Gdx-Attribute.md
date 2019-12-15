### Default.Shader

### 顶点着色器

#### Flag
- ##### diffuseTextureFlag
    1.  ######  散射纹理
    2.  ######  置散射纹理后成立 
    3.  ######     new TextureAttribute(TextureAttribute.Diffuse, texture);
- ##### speculateTextureFlag
    1. ###### 镜面纹理
    2. ###### 设置镜面纹理后成立
    3. ######    new TextureAttribute(TextureAttribute.Specular,texture)
- ##### emissveTextureFlag
    1. ###### 自发光纹理
    2. ###### 材质添加自发光纹理后成立
- ##### specularFlag
    1. ###### 镜面标记
    2. ###### 只要有镜面纹理,镜面颜色均成立
   
- #####  fogFlag
    1. ###### 雾
    2. ###### 环境种添加雾后成立
- ##### colorFlag
    1. ###### 颜色
    2. ###### 顶点含有颜色属性成立
- ##### normalFlag
    1. ###### 顶点法线
    2. ###### 包含法线是成立
- ##### textureFlag
    1. ###### 纹理标记
    2. ###### 含有纹理就成立
- ##### shininessFlag
    1. ###### 关泽度
    2. ###### 材质添加了光择度后成立
    3. ###### 计算镜面光时有用
- ##### blendedFlag
    1. ###### 混合
    2. ###### 材质添加了混合属性时成立
- ##### alpTestFlag
    1. ######  undefine
- ##### lightingFlag
    1. ###### 环境中有光就成立
- ##### ambientLightFlag
    1. ###### 环境中有环境光成立
- ##### ambientCubemapFlag
    1. ###### unknow
- ##### sphericalHarmonicsFlag
    1. ###### unknkow
- ##### cameraPositionFlag
- ##### shadowMapFlag
#### 属性变量
>  -属性变量- 对于每一个顶点都有不同的值.

-  ##### a_position
    1. ###### 顶点位置
    2. ###### 含3个分量为 x,y,z,最终用来投影后形成gl_Position 
-  ##### a_color
    1. ###### 点颜色
    2. ###### 有4个分量 vec4(r,g,b,a) 分别为 红,绿,蓝,透明度
-  ##### a_normal
    1. ###### 顶点法线
    2. ###### 法线为垂直于平面的向量.通常用来做光照,或者边缘衰减计算.
-  ##### a_texCoord0
    1. ######纹理坐标
    2. ######纹理坐标含有两个分量 u,v,用来做纹理贴图
#### 统一变量
> ###### 对于所有顶点值都是一样的,如camera_positoin
- ##### u_projViewTrans
    1.  ###### 投影矩阵
    2.  ###### 完成3D坐标系中投影到2D屏幕.
- ##### u_normalMatrix
    1. ###### 法线的变换矩阵
    2. ###### 等同于物体的变化矩阵,如缩放,平移,旋转.
- ##### u_diffuseUVTransForm
- ##### u_emissiveUVTransForm
- ##### u_specularUVTransform
- ##### u_worldTrans
    1. ######  物体变化矩阵
    2. ######  用来描述物体的变化.,如缩放,平移,旋转.
- ##### u_opacity
    1. ###### 混合alp因子
    2. ###### 用来做混合计算 (0,1) 0 为完全透明 1完全不透明

- ##### u_ambientLight
    1.  ###### 环境光颜色
    2.  ###### 做计算时只会用加法,而不会使用材质的abientLight
#### 易变变量
- ##### v_color
- ##### v_normal
- ##### v_diffuseUV
- ##### v_emissiveUV
- ##### v_specularUV
- ##### v_opacity
- ##### v_alphaTest
- ##### v_lightDiffuse
    1. ###### 散射光
    2. ###### 在顶点着色其中做了光照的计算
- ##### v_lihgtSpecular
- ##### v_fog
- ##### u_specularUV
