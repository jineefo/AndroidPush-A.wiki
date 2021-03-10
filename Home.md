**简介：**
集成了华为、小米、oppo、vivo 、魅族和个推的统一推送组件。
统一处理Push远程通知，提供前台及后台及用户点击和收到通知的功能

**集成方式**
gradle集成

在项目中的app.gradle中添加
 implementation(name:'AndroidPush-A', ext:'aar')

**接入说明**

1.在app.gradle配置

    android {
    ...
    defaultConfig {
    ...
    manifestPlaceholders =[
                 GETUI_APP_ID : "xxxxx",
                GETUI_APP_KEY : "xxxx",
                GETUI_APP_SECRET: "xxxxxx",
                XIAOMI_APP_ID:"xxxxx",
                XIAOMI_APP_KEY:"xxxxxx",
                MEIZU_APP_ID:"xxxxxx",
                MEIZU_APP_KEY:"xxxxxxx",
                OPPO_APP_ID:"xxxxxx",
                OPPO_APP_KEY:"xxxxxx",
                OPPO_APP_SECRET:"xxxxxxx",
                HUAWEI_APP_ID:"xxxxxxx",
                PACKAGE_NAME : 'xxxxxxx'
        ]
        //End
     }



2.在项目的build.gradle目录下

    allprojects {
      repositories {
       maven { url "http://mvn.gt.igexin.com/nexus/content/repositories/releases/" }
       maven { url 'http://developer.huawei.com/repo/' }
     }
    }

3.在Application的oncreate方法里面初始化和设置监听

     private void initPush() {
       LPPush.pushInterface.init(context);
       LPPush.pushInterface.setPushListener(new IPushListener() {
       @Override
       public void onPushMessageReceive(MessageBean data, PushType type) {
               接收到push消息。可以根据需求来对push 消息做处理 
       }
       @Override
       public void onPushTokenReceive(String token, PlatStatus platStatus) {
       //回调token和推送渠道
        //校验token是否已经上传服务端。
                //如果位上传，则调用PushInterface的sendTokenToServer方法上传到服务端
      }
      @Override
      public void isOnline(boolean online) {
          回调push是否在线，无特殊需求可以不处理
      }
      @Override
      public void onPushToggle(boolean b) {
           回调push开关变化，在调用PushInterface.switchPush()方法后才有回调
      }
      @Override
      public void onPushRegister(String token,PlatStatus status, boolean b) {
        //true表示注册到push平台成功，false表示注册到push平台失败
        //注册失败可以考虑在特定条件下重新注册平台，比如无网变有网
                //注册成功后，可以考虑将token缓存,用于校验重复上传
      }
     })；
    }



 4.调用登方法登录push

    //注意各平台的appId，appKey、appSecret等要以自己业务端申请的为标准。
    public void loginPush() {
    try {
    //以下登录调用
     GetuiAppModel gtModel = new GetuiAppModel("UAEFupQwaE9Z4CX8Nc3SX8", "DIihtUA8pp7XrS6dFIFSd3", "G6GqWf7nLw9yJlX9vscQU1");
     HuaWeiAppModel huaWeiAppModel = new HuaWeiAppModel("1093533");
     MiAppModel miAppModel = new MiAppModel("2882303761517142746", "5781714226746");
     OppoAppModel oppoAppModel = new OppoAppModel("203685", "6nV4ny5m5ROccko4888OOgoow", "df3e4Fc65A17e8a6c3e5c174c24a57f3");
     MZAppModel mzAppModel = new MZAppModel("118505", "74637a80bca64166b56c4f63e1185856");
     VivoAppModel vivoAppModel = new VivoAppModel("12735", "2e44288b-3466-49fb-a226-46642195130d");
     LPPush.pushInterface.loginPushPlatform(mContext.getApplicationContext(), gtModel, miAppModel, huaWeiAppModel, oppoAppModel, 
    mzAppModel, vivoAppModel);
     } catch (Exception e) {
        LPLog.d("push", e.getMessage());
     }
    }

5.平台注册

  注意：凡是包含：packageName的地方都需要修改为自己应用的包名

  小米平台注册，小米平台注册严格按照如下方式注册：

     /**
      * 踩坑：1、路径必须是：包名.activity.push.MiPushActivity 类似：WXEntryActivity
      * 2、必须finish
      * 华为push类似
      */
    public class MiPushActivity extends BaseMiPushActivity {
    @Override
     protected void onCreate(Bundle savedInstanceState) {
     super.onCreate(savedInstanceState);
     finish();
    }
    }
    <!--MiPushActivity 继承自BaseMiPushActivity-->
    <activity
     android:name=".activity.push.MiPushActivity"
     android:launchMode="singleTask"
     android:screenOrientation="portrait"
     android:theme="@android:style/Theme.Translucent.NoTitleBar" />
    <permission
     android:name="packageName.permission.MIPUSH_RECEIVE"
     android:protectionLevel="signature" />
    <uses-permission android:name="packageName.permission.MIPUSH_RECEIVE" />

华为平台注册，华为平台注册严格按照以下方式注册
    <!--华为push start-->
    <activity
     android:name="com.huawei.hms.activity.BridgeActivity"
     android:configChanges="orientation|locale|screenSize|layoutDirection|fontScale"
     android:excludeFromRecents="true"
     android:exported="false"
     android:hardwareAccelerated="true"
     android:theme="@android:style/Theme.Translucent">
     <meta-data
      android:name="hwc-theme"
      android:value="androidhwext:style/Theme.Emui.Translucent" />
    </activity>
    <!---HuaWeiPushActivity 继承自 BaseHuaweiPushActivity-->
    <activity
     android:name=".activity.push.HuaWeiPushActivity"
     android:launchMode="singleTask"
     android:screenOrientation="portrait"
     android:theme="@android:style/Theme.Translucent.NoTitleBar">
     <intent-filter>
      <action android:name="android.intent.action.VIEW" />
      <category android:name="android.intent.category.DEFAULT" />
     <data
      android:host="yourHost"
      android:path="youPath"
      android:scheme="yourScheme" />
     </intent-filter>
    </activity>

    <meta-data
      android:name="com.huawei.hms.client.appid"
      android:value="1093533" /><!---修改为自己端的华为appid-->
    <provider
     android:name="com.huawei.hms.update.provider.UpdateProvider"
     android:authorities="packageName.hms.update.provider"
     android:exported="false"
     android:grantUriPermissions="true" />
    <!--华为push end-->
    注：HuaWeiPushActivity在注册时候的scheme、host、path预定义：
    关于scheme、host、path预定义：可以由push平台提供。
    public class HuaWeiPushActivity extends BaseHuaweiPushActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState){
     super.onCreate(savedInstanceState);
     finish();
    }
    }

魅族平台注册

    <uses-permission android:name="com.meizu.flyme.push.permission.RECEIVE"/>
    <!-- 兼容flyme3.0配置权限-->
    <uses-permission android:name="com.meizu.c2dm.permission.RECEIVE"/>
    <receiver android:name="com.jf.swift.push.inter.impl.UpsPushReceiver">
    <intent-filter>
    <!-- 接收push消息 -->
    <action android:name="com.meizu.flyme.push.intent.MESSAGE"/>
    <!-- 接收register消息 -->
    <action android:name="com.meizu.flyme.push.intent.REGISTER.FEEDBACK"/>
    <!-- 接收unregister消息-->
    <action android:name="com.meizu.flyme.push.intent.UNREGISTER.FEEDBACK"/>
    <!-- 兼容低版本Flyme3推送服务配置 -->
    <action android:name="com.meizu.c2dm.intent.REGISTRATION"/>
    <action android:name="com.meizu.c2dm.intent.RECEIVE"/>
    </intent-filter>
    </receiver>
    <!--MzPushActivity继承自BaseMZPushActivity-->
    <activity android:name=".activity.push.MzPushActivity" />
    /**
     * 踩坑：1、路径必须是：包名.activity.push.MzPushActivity
     * 2、必须finish
     */
    public class MzPushActivity extends BaseMZPushActivity {
    @Override
     protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        finish();
     }
    }


oppo平台注注册

     <!--OppoPushActivity 继承自BaseOppoPushActivity-->
     <activity
     android:name=".activity.push.OppoPushActivity"
     android:launchMode="singleTask"
     android:screenOrientation="portrait"
     android:theme="@android:style/Theme.Translucent.NoTitleBar" />
     /**
     * 踩坑：1、路径必须是：包名.activity.push.OppoPushActivity
     * 2、必须finish
     */
     public class OppoPushActivity extends BaseOppoPushActivity {
     @Override
     protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        finish();
     }
    }

vivo平台注册

    <meta-data
     android:name="com.vivo.push.api_key"
     android:value="xxxkey" /><!---修改为自己端的vivo api_key-->
    <meta-data
     android:name="com.vivo.push.app_id"
     android:value="xxxappid" /><!---修改为自己端的vivo app_id-->
    个推平台注册
    <!-- 个推SDK权限配置开始 -->
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <!-- 支持iBeancon 需要蓝牙权限 -->
    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
    <!-- 自定义权限 -->
    <uses-permission android:name="getui.permission.GetuiService.packageName" />
    <permission
     android:name="getui.permission.GetuiService.packageName"
     android:protectionLevel="normal" />
    
5.用户退出或者切换用户时候需要调用退出登录方法

    LPPush.pushInterface.logoutPushPlatform(context,true);
     
6.代码混淆

    **华为：**
    -ignorewarning -keepattributes *Annotation*
    -keepattributes Exceptions -keepattributes InnerClasses
    -keepattributes Signature
    -keep class * extends com.huawei.hms.core.aidl.IMessageEntity
    { \*; }
    -keepclasseswithmembers class * implements com.huawei.hms.support.api.transport.DatagramTransport
    {<init>(...); }
    -keep public class com.huawei.hms.update.provider.UpdateProvider
    { public \*; protected \*; }

    小米：
    -keep class com.jf.swift.push.inter.impl.MiMessageReceiver {*;}

    push框架
    -keep class com.jf.swift.push.** {
    *;
    }

魅族：

    -dontwarn com.meizu.cloud.pushsdk.**
    -keep class com.meizu.cloud.pushsdk.**{*;}
    opp
    -keep public class * extends android.app.Service
    -keep class com.heytap.msp.** { *;}

API详细说明

**1.PushInterface**

    /**
    * @param context 初始化context，使用Application上下文，在Application onCreate初始化
    */
     public static boolean  init(Context context)；
    /**
     * @param context
     * @param getuiAppModel 个推appmoedl必须传的，如果不传需要在后面appModel里面加上个推的model否则抛出异常
     * @param appModel 除个推平台，其他平台的pushmodel参数
     * @throws PushPlatformRegisterException
     */
    public void loginPushPlatform(Context context, GetuiAppModel getuiAppModel, AppModel... appModel) throws                 PushPlatformRegisterException;
    
    /**
     * 退出push,1.本地的push长链接断开，2.token缓存清除,3.可以通知服务端退出token。
     */
    public abstract void logoutPushPlatform();

    /**
     * 设置push监听
     *
     * @param iPushListener
     */
    public void setPushListener(IPushListener iPushListener);
    
    /**
     * 获取pushToken
     * @return
     */
    public String getPushToken();
    
**2.IPushListener**

    /**
     * 获取push返回的数据
     * @param data
     * @param pushType 代表推送消息的类型，
     * PushType：1. 为CMD时，消息为透传消息，消息并未展示在通知栏
     * 2. 为NOTIFIY时，消息已经显示在通知栏了，业务端不用在通知栏展示消息了
     */
    public void onPushMessageReceive(MessageBean data,PushType pushType);
    
    /**
     * 返回推送是否在线，在线才能收到推送，否则收不到
     * 如果无其他需求可以不处理
     *
     * @param online
     */
    public void isOnline(boolean online);
    
    /**
     * 返回推送是开启还是关闭，当业务端设置推送开启/关闭成功时会调用
     * 设置推送的开启/关闭参考{@PushInterface#switchPush(boolean)}
     *
     * @param toggle 开启或者关闭push的回调
     */
    public void onPushToggle(boolean toggle);
    
    /**
     *
     * @param token 可以注册到服务端token
     * @param status 可以注册到服务端的 platStatus
     * @param success true 注册push成功，false 注册失败
     */
    public void onPushRegister(String token,PlatStatus status,boolean success);


    /**
     * 将注册的push token 和push 渠道返回给业务端
     * @param token
     * @param status
     */
    public void onPushTokenReceive(String token,PlatStatus status);

**3.推送平台model**

    1）GetuiAppModel
    2）HuaWeiAppModel
    3）MiAppModel
    4）MZAppModel
    5）OppoAppModel
    6）VivoAppModel

初始化modle所需的appid、appkey、appSecret等需要去各自对应的平台申请，比如小米、华为魅族。

**4.推送消息MessageBean**

    public String getTaskId() 任务id
    public String getMessageId() 消息Id
    public String getPayload()消息体
 
**影响点说明**
无

**版本记录**
版本号：1.0

**常见问题**
1.华为平台推送必须满足一下两个条件：

1）EMUI版本>=4.1即emuiApiLevel>=9。
2）华为移动服务版本>=2.4.1.300。
当在某些华为手机上无法使用华为推送时，应该优先考虑上面两个条件是否满足。

　