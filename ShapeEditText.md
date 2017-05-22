## 可定制属性
```
    app:stroke :细线宽度(不设置时，背景色会铺满按钮)
    app:radius :拐角半径
    app:buttonColor: 按钮颜色（支持Color style）
```

## Color style
```xml
    <selector xmlns:android="http://schemas.android.com/apk/res/android">
        <!--pressed-->
        <item android:color="#CC3835" android:state_pressed="true" />
        
        <!--disable-->
        <item android:color="#1ACC3835" android:state_enabled="false" />
        
        <!--normal-->
        <item android:color="#EE2420"/>
    </selector>
```