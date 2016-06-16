Welcome to the IOS_M_SDK_1.3.0 wiki!
###Mobvista SDk M

###V1.3.0

The "M" version of MobvistaSDK.
    
## SDK功能简介
* 1.Native接入形式，即通过sdk的接口获取数据并且由开发者自行选择如何显示广告
* 2.Appwall接入形式，开发者不用关心如何展示广告，只需要提供appwall的入口，点击之后直接进入广告墙的展示
* 3.聚合FaceBook的native广告
* 4.聚合Applovin视频广告，NativeX视频广告
* 5.RewardVideo接入形式,提供激励性的视频展示，会全屏展示视频广告，在播放结束后通知开发者奖励的内容
* **6.sdk最低支持iOS 7**
* 7.经测试，植入我们SDK包大概增加1MB左右的大小。同时植入FBAudienceNetwork SDK和我们SDK，包大概增加1.7MB左右的大小。
* 8.经测试，植入Applovin SDK和我们SDK，包大概增加1.4MB左右的大小,同时植入NativeX SDK和我们SDK，包大概增加1.4MB左右的大小。


## 接入前的准备
* 1.导入MVSDK.framework到项目工程中
* 2.添加依赖的系统库，如下：
* CoreGraphics.framework
* Foundation.framework
* UIKit.framework
* libsqlite3.tbd (在Xccode7以下是libsqlite3.dylib)
* libz.tbd (在Xcode7以下是libz.dylib)
* AdSupport.framwork
* StoreKit.framewrok
* QuartzCore.framework
* CoreLocation.framework
* CoreTelephony.framework
* MobileCoreServices.framework
* Accelerate.framework
* SystemConfiguration.framework
**FaceBook需要特殊添加的**
* FBAudienceNetwork.framework （如果不需要展示Facebook广告可不添加）
* CoreMotion.framework（如果不需要展示Facebook广告可不添加）
* AVFoundation.framework（如果不需要展示Facebook广告可不添加）
* CoreMedia.framework（如果不需要展示Facebook广告可不添加）
**NataiveX需要特殊添加的**
* MediaPlayer.framework（如果不需要展示NativeX广告可不添加）
* MessageUI.framework（如果不需要展示NativeX广告可不添加）
* CoreMedia.framework（如果不需要展示NativeX广告可不添加）
**Applovin需要特殊添加的**

**注：Facebook广告集成教程：https://developers.facebook.com/docs/audience-network/getting-started?locale=zh_CN**

* 3.在工程的Build Settings中，找到Other Linker Flags，增加一个flag：-ObjC，注意大小写。

* 4.由于iOS9的App Transport Security，还需要修改工程的info.plist文件，使其允许http连接。方法如下：
* 在info.plist文件里增加一个NSAPPTransportSecurity的Dictionary，并给这个Dictionary添加一个key为NSAllowArbitraryLoads的布尔值，设置为YES。
    
    
## FaceBook聚合功能特殊说明
**FaceBook 也需要 ios版本在 7以上**

## SDK的初始化
* 1.在AppDelegate里的`- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions`方法中调用初始化方法,例如：
* `[[MVSDK sharedInstance] setAppID:@"appID” ApiKey:@“apiKey”];`传入在后台得到的AppID和ApiKey即可。
* 初始化时，SDK会从服务器拉取配置信息。


## Native数据接口接入方法  
* 1.确保SDK已经初始化。
* 2.`#import <MVSDK/MVNativeAdManager.h>`  
    `#import <MVSDK/MVNativeScrollView.h>`(如果不需要轮播广告可不添加)  
    `#import <MVSDK/MVTemplate.h>`(如果不需要多模板可不添加)
* 3.通过MVNativeAdManager的<br/>
通过MVNativeAdManager的 <br/>
第一种方式：`- (nonnull instancetype)initWithUnitID:(nonnull NSString *)unitId
                         fbPlacementId:(nullable NSString *)fbPlacementId
                    forNumAdsRequested:(NSUInteger)numAdsRequested
              presentingViewController:(nullable UIViewController *)viewController;`<br/>
第二种方式：`- (nonnull instancetype)initWithUnitID:(nonnull NSString *)unitId
                         fbPlacementId:(nullable NSString *)fbPlacementId
                    supportedTemplates:(nullable NSArray *)templates
                        autoCacheImage:(BOOL)autoCacheImage
                            adCategory:(MVAdCategory)adCategory
              presentingViewController:(nullable UIViewController *)viewController
;
;`<br/>
第三种方式：`- (nonnull instancetype)initWithUnitID:(nonnull NSString *)unitId
                         fbPlacementId:(nullable NSString *)fbPlacementId
                              frameNum:(NSUInteger)frameNum
                    supportedTemplates:(nullable NSArray *)templates
                        autoCacheImage:(BOOL)autoCacheImage
                            adCategory:(MVAdCategory)adCategory
              presentingViewController:(nullable UIViewController *)viewController;`<br/>
这三个方式中的其中一个方式初始化，使用第二种和第三种时应增加头文件`#import <MVSDK/MVTemplate.h>`，用类方法创建模板，如果创建多个，可以把所有的模板放在一个数组中，把数组放进对应的参数里面，并设置MVNativeAdManager的delegate,然后通过`- (void)loadAds`加载数据，最后由delegate的回调来得到结果，具体使用请看下面的Sample。
* 4.
通过MVSDK的 <br/>
第一种方式：`- (void)preloadNativeAdsWithUnitId:(nonnull NSString *)unitId fbPlacementId:(nullable NSString *)fbPlacementId forNumAdsRequested:(NSUInteger)numAdsRequested;`<br/>
第二种方式：`- (void)preloadNativeAdsWithUnitId:(nonnull NSString *)unitId
                     fbPlacementId:(nullable NSString *)fbPlacementId
                supportedTemplates:(nullable NSArray *)templates
                    autoCacheImage:(BOOL)autoCacheImage
                        adCategory:(MVAdCategory)adCategory;`<br/>
第三种方式：`- (void)preloadNativeFramesWithUnitId:(nonnull NSString *)unitId
                        fbPlacementId:(nullable NSString *)fbPlacementId
              supportedFrameTemplates:(nullable NSArray *)templates
                       autoCacheImage:(BOOL)autoCacheImage
                           adCategory:(MVAdCategory)adCategory
                             frameNum:(NSUInteger)frameNum;`<br/>
这三个方式中的其中一个方式预加载数据，使用第二种和第三种时应增加头文件`#import <MVSDK/MVTemplate.h>`，用类方法创建模板，如果创建多个，可以把所有的模板放在一个数组中，并把数组放进对应的参数里面，具体使用请看下面的Sample。
* 5.得到广告后，通过`- (void)registerViewForInteraction:(nonnull UIView *)view withCampaign:(nonnull MVCampaign )campaign`方法来注册广告显示的view到SDK，后续用户在点击这个view的时候会直接跳转广告展示。也可以通过`- (void)registerViewForInteraction:(nonnull UIView *)view withClickableViews:(nonnull NSArray *)clickableViews withCampaign:(nonnull MVCampaign *)campaign`绑定多个可点击的view。
* 6.如果需要将view解除和广告的绑定，则调用`- (void)unregisterView:(nonnull UIView *)view`方法
* 7.如果引入了FBAudienceNetwork.framework，SDK将会根据开发者后台配置决定是否请求Facebook广告，如果请求，SDK将会把数据转化成统一的数据结构MVCampaign返回。如果没有引入FBAudienceNetwork.framework，无论后台配置如何，都不会请求Facebook广告。
    
* **Sample：**
```
//初始化MVNativeAdManager方法1    基础用法
MVNativeAdManager *adManager = [[MVNativeAdManager alloc] initWithUnitID:unit_native fbPlacementId:fb_id forNumAdsRequested:num presentingViewController:self];
adManager.delegate = self;

//初始化MVNativeAdManager方法2    在基础用法基础上增加了多模板和是否自动缓存图片的功能
MVTemplate *template1 = [MVTemplate templateWithType:MVAD_TEMPLATE_BIG_IMAGE adsNum:1];
MVTemplate *template2 = [MVTemplate templateWithType:MVAD_TEMPLATE_ONLY_ICON adsNum:10];
NSArray *temArr = @[template1, template2];
MVNativeAdManager *adManager = [[MVNativeAdManager alloc] initWithUnitID:unit_native fbPlacementId:fb_id supportedTemplates:temArr autoCacheImage:YES adCategory:0 presentingViewController:self];
adManager.delegate = self;

//初始化MVNativeAdManager方法3    轮播
MVTemplate *template1 = [MVTemplate templateWithType:MVAD_TEMPLATE_BIG_IMAGE adsNum:1];
MVTemplate *template2 = [MVTemplate templateWithType:MVAD_TEMPLATE_ONLY_ICON adsNum:10];
NSArray *temArr = @[template1, template2];
MVNativeAdManager *adManager = [[MVNativeAdManager alloc] initWithUnitID:unit_native fbPlacementId:fb_id frameNum:2 supportedTemplates:temArr autoCacheImage:YES adCategory:0 presentingViewController:self];
adManager.delegate = self;

//预加载广告方法1    基础用法
[[MVSDK sharedInstance] preloadNativeAdsWithUnitId:unit_native fbPlacementId:fb_id forNumAdsRequested:num];

//预加载广告方法2    在基础用法基础上增加了多模板和是否自动缓存图片的功能
MVTemplate *template1 = [MVTemplate templateWithType:MVAD_TEMPLATE_BIG_IMAGE adsNum:1];
MVTemplate *template2 = [MVTemplate templateWithType:MVAD_TEMPLATE_ONLY_ICON adsNum:10];
NSArray *temArr = @[template1, template2];
[[MVSDK sharedInstance] preloadNativeAdsWithUnitId:unit_native fbPlacementId:fb_id supportedTemplates:temArr autoCacheImage:YES adCategory:0];

//预加载广告方法3    轮播
MVTemplate *template1 = [MVTemplate templateWithType:MVAD_TEMPLATE_BIG_IMAGE adsNum:1];
MVTemplate *template2 = [MVTemplate templateWithType:MVAD_TEMPLATE_ONLY_ICON adsNum:10];
NSArray *temArr = @[template1, template2];
[[MVSDK sharedInstance] preloadNativeFramesWithUnitId:unit_native fbPlacementId:fb_id supportedFrameTemplates:temArr autoCacheImage:YES adCategory:0 frameNum:10];
注意：轮播广告必须实现的代理
1）Native load Frame 成功回调后需要调用setDataList方法(把数据加载到MVNativeScrollView)：
- (void)nativeFramesLoaded:(NSArray *)nativeFrames
{
    [self.nativeScrollView setDataList:nativeFrames];
}
- (void)nativeFramesFailedToLoadWithError:(NSError *)error
{
    [self log:[NSString stringWithFormat:@"Failed to load frame ads, error:%@", error.domain]];
}

2）MVNativeFrameScrollView的delegate(显示轮播广告)：
- (void)customFrameViewWithSuperView:(nonnull UIView *)superView nativeFrame:(nonnull MVFrame *)nativeFrame atIndex:(NSUInteger)index
{
    //将每一帧数据展示在轮播控件上
}


//加载广告
[adManager loadAds];

//将广告注册到View上
[adManager registerViewForInteraction:self.nativeDemoView withCampaign:self.currentAd];

//将广告和View解除注册
[adManager unregisterView:self.nativeDemoView];
```

## AppWall接入方法
* 1.确保SDK已经初始化。
* 2.`#import <MVSDK/MVWallAdManager.h>`
* 3.初始化MVWallAdManager
* 4.可以通过MVSDK的`- (void)preloadAppWallAdsWithUnitId:(nonnull NSString *)unitId`方法来预加载数据，提高数据显示速度。
* 5.通过MVWallAdManager的`- (void)loadWallIconToView:(nonnull UIView *)view withIconImage:(nonnull UIImage *)image`的方法设置广告墙的入口。传过来的view可以是一个空view，由SDK来添加入口图片和小红点。开发者也可以将传过来的view其中的subview指定tag，从而让SDK替换其图片和控制小红点。例如：将view其中一个子subview的tag设置为TAG_IMAGEVIEW，SDK将认为此view为入口图片的view，将在程序运行时替换其图片，如果将view其中另外一个子subview的tag设置为TAG_REDVIEW，SDK将认为此view为小红点的view，将在程序运行时依据小红点的规则控制其显隐。第一种方法较为简单方便，第二种方法更加灵活。
* 6.如果不想通过设置入口图片的方式调appwall，也可以通过`- (void)showAppWall`方法直接调出appwall。
* 7.广告墙的样式可通过一系列API进行一定程度上的定制。
* 8.如果MVWallAdManager在程序中作为临时变量创建，当墙的入口加载到view中之后，当前MVWallAdManager占用的内存将随着view的销毁而销毁。如果MVWallAdManager是作为全局变量创建，墙的入口加载到view中之后，MVWallAdManager的retain count加1，则view销毁后，MVWallAdManager的retain count减1。

* **Sample：**
```
//初始化MVNativeAdManager (用modal的方式展示)
MVWallAdManager *adManager = [[MVWallAdManager alloc] initWithUnitID:unitid_wall presentingViewController:self];

//初始化MVNativeAdManager (用push的方式展示)
MVWallAdManager *adManager = [[MVWallAdManager alloc] initWithUnitID:unitid_wall withNavigationController:self];

//预加载广告
[[MVSDK sharedInstance] preloadAppWallAdsWithUnitId:unitid_wall];

//将view设置为App Wall入口
[adManager loadWallIconToView:self.appWallView withDefaultIconImage:[UIImage imageNamed:@"appwall-icon.jpg"]];

//定制化App Wall界面
[adManager setAppWallTitle:@"YOYOYO" titleColor:customWhiteColor];
[adManager setAppWallNavBarTintColor:ColorFromRGB(121, 112, 206)];
```
**## 返回的数据格式 MVCampaign**
* @property (nonatomic, copy  ) NSString       *adId;//广告id
* @property (nonatomic, copy  ) NSString       *packageName;//软件appstore的appid
* @property (nonatomic, copy  ) NSString       *appName;//app的名字
* @property (nonatomic, copy  ) NSString       *appDesc;//app的描述
* @property (nonatomic, copy  ) NSString       *appSize;//app的大小
* @property (nonatomic, copy  ) NSString       *iconUrl;//广告app的logo地址
* @property (nonatomic, copy  ) NSString       *imageUrl;//广告的大图地址
* @property (nonatomic, copy  ) NSString       *adCall;//广告点击按钮的描述文字
* @property (nonatomic, assign) MVAdSourceType type;//广告来源
* @property (nonatomic, assign) double      timestamp;//时间戳
* @property (nonatomic,assign) MVAdTemplateType dataTemplate;//广告的模板信息

## RewardVideo接入方法
* 1.确保SDK已经初始化。
* 2.`#import <MVSDK/MVRewardAdManager.h> #import <MVSDK/MVRewardAdInfo.h>`
* 3.初始化MVRewardAdManager,使用`+ (nonnull instancetype)sharedInstance`
* 4.可以通过MVRewardAdManager的`- (void)loadVideo:(nonnull NSString *)unitId delegate:(nullable id <MVRewardAdLoadDelegate>)delegate;`方法来请求视频广告。
* 5.通过MVRewardAdManager的`- (BOOL)isVideoReadyToPlay:(nonnull NSString *)unitId;`的方法去判断视频广告是否已经下载成功，如果返回成功，请使用`- (void)showVideo:(nonnull NSString *)unitId withRewardId:(nonnull NSString *)rewardId delegate:(nullable id <MVRewardAdShowDelegate>)delegate viewController:(nonnull UIViewController*)viewController;`展示视频广告，如果返回失败，就放弃这次视频展示机会。
* 6.可以通过MVRewardAdShowDelegate来得到激励信息（MVRewardAdInfo），可以通过`- (void)onVideoAdDismissed:(nullable NSString *)unitId withConverted:(BOOL)converted withRewardInfo:(nullable MVRewardAdInfo *)rewardInfo;`中的MVRewardAdInfo来奖励用户

* **Sample：**
```
//Load Video
- (IBAction)loadVideoButtonAction:(id)sender
{
    [self log:@"Reward video is loading"];
    
    [[MVRewardAdManager sharedInstance] loadVideo:KRewardUnitID delegate:self];
}

//Check isReady before you show a reward video
    if ([[MVRewardAdManager sharedInstance] isVideoReadyToPlay:KRewardUnitID]) {
        [self log:@"Show reward video ad"];
        
//Show Video
        [[MVRewardAdManager sharedInstance] showVideo:KRewardUnitID withRewardId:KRewardID delegate:self viewController:self];
    }
    else {
        //We will help you to load automatically when isReady is NO
        
        [self log:[NSString stringWithFormat:@"No ad to show"]];
    }

```