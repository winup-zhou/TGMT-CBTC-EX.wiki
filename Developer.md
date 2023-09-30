# 开发者

## 车辆配置方式
1. 参照AtsEX示例车辆进行AtsEX.Caller的配置。
2. 设置车辆面板的对应值并调整好用于被替换的材质文件的角度。
3. 写一个TGMTConfig.txt放在dll的旁边，示例见下。
4. 配置线路的应答器。
5. 试运行。

## 驾驶台面板概述
当前仅保留了以下bve原版输出，其它面板值已由DXDynamicTecture处理
### 编号及描述
    编号    描述
    36      ACK按钮(0~1)
    40      ATO启动按钮(0~1)

## 应答器
### 级别相关应答器编号及描述
默认进入游戏是 AM-C SM CTC, 可以用Beacon修改 

    编号        描述                更多描述, Optional描述
    96811       线路设备能力        0: 无ITC及CTC, 1: 有ITC无CTC, 2: 正常运行  
    96812       AM门模式            0: MM, 1:AM  
    96813       预选及信号级别      预选(0:RM,1:SM-I,2:SM-C,3:AM-I,4:AM-C,5:XAM*,6:不显示)*100
                                    +信号(0:IXL,1:ITC,2:CTC)*10
    
### 限速相关应答器编号及描述
所有限速要在最开始处预先注册 

    编号        描述                更多描述, Optional描述
    96810       设置限速            开始距离*1000+限速 (放在线路最开始)  
    
### 前车相关应答器编号及描述
在CTC级别下提供移动闭塞功能，直接转写PreTrain指令即可  
同样要在最开始处预先注册，PreTrain写得越符合实际轨迹效果越好

    编号        描述                更多描述, Optional描述            
    96828       前车位置            PreTrain指令里的位置 (移动闭塞, 放在线路最开始)  
    96829       前车通过时间        PreTrain指令里的时间  
    
### 车站相关应答器编号及描述
以下是每站前放置，除96820, 96821外都是可放可不放的  

    编号        描述                更多描述, Optional描述 
    96820 	    下站停车位置        停车位置 (96820-96823放在车站停止位置前约300m或更靠前)  
                                        (但是,第一站放停止位置跟前就行)  
                                        (跳停时请将可选内容改为负值)  
    96821       开门方向            1: 左门, 2: 右门, 3: 两侧先开左门, 
                                    4: 两侧先开右门, 5: 两侧开门, 
                                    影响车门使能的显示  
    96822       进路开放时间        HHMMSS, 放置后延迟CTC到下一站的进路的开放以及显示扣车  
    96823       开点                HHMMSS, 放置后启用TDT及发车请求功能 

以下是线路开始处放置  

    编号        描述                更多描述, Optional描述 
    96825       终点站站号          输入终点站站号（最高3位）  
    96826       列车编号            输入列车服务号（最高5位）  
    
    
### 信号相关应答器编号及描述
在信号机前放置，来模拟ITC级别的固定闭塞功能  
**（根据西门子的描述，每个LEU最多可以控制三个可变应答器，所以两个信号机之间最多具有1个TGMT主应答器和3个TGMT填充应答器）**

    编号        描述                更多描述, Optional描述 
    96801       TGMT主应答器        填入下一个信号机的位置前5m的位置，
                                    用于延长ITC移动授权终点  
                                    (放在信号机前5m, 和ATS-S即时停止用法差不多)  
    96802       TGMT填充            与96801用法一致，现实中多只在区间中信号机使用  
                                    (放在信号前更远位置, 和ATS-P发生更新差不多)  
    96803       TGMT定位            为CTC提供定位信息，现实中设置较密集(每200m)  

## 声音
### 编号及描述
文件请见存储库的Sounds文件夹

    编号        描述
    0           超出紧急制动速度（10s）         Overspeed.wav
    1           门关闭请求（2s）                DoorCloseRequest.wav
    2           超出推荐速度（1s）              Warning.wav


## 插件配置文件
### 描述
    格式示例:

    Debug                   = False   # 设为True可显示调试窗口

    MaxSpeed                = 80      # 最高设计速度
    RecommendSpeedOffset    = 5       # 紧急制动干预速度与推荐速度的差值
    RMSpeed                 = 25      # RM模式下的限速
    ReleaseSpeed            = 25      # 释放速度后的限速

    # 各速度下最大级位的加速度(用于ATO计算所需牵引级位)(用BvetsStatusWindow+录屏来测比较方便)
    Acceleration            = 10:3.25,38:3.218,40:3.053,45:2.697,50:2.446,55:2.252,60:2.069,65:1.856,70:1.696,75:1.505,80:1.337

    RecommendDeceleration   = -2.5    # 用于推算推荐速度曲线的减速度(负数)
    EbPatternDeceleration   = -3.4    # 用于推算干预速度曲线的减速度(负数)
    MaxServiceDeceleration  = -3.7    # 最大常用制动减速度(用于ATO计算所需制动级位)(负数)

    ReverseStepDistance     = 1       # 每次退行的最长距离，之后会触发一次紧急制动
    DoorEnableWindow        = 1       # 给出车门使能的范围(如1: +-1m)
    ReleaseSpeedDistance    = 200     # 接近移动授权终点到这一距离时提供释放速度程序
    StationStartDistance    = 100     # 停车点前这一距离视为车站开始(小车图标显示,ATO不能启动)
    StationEndDistance      = 10      # 停车点后这一距离视为车站结束(小车图标消失)
    StationMotionEndpoint   = 5       # CTC模式下进路未开放时移动授权终点距离停车点的距离
    TDTFreezeDistance       = 5       # 超出停车点这一距离后TDT变红并不再变化
    CTCSafetyDistance       = 30      # CTC模式下与前车最小距离
    CloseRequestShowTime    = 5       # 开门几秒后显示关门请求

    DepartRequestTime       = 10      # CTC模式下在距离发车时间这一秒数时显示发车请求(上箭头)图标
    ModeSelectTimeout       = 5       # 确认模式升降级的时间

    ImageAssetPath          = ..\TGMT               # 到HMI等各图片资源所在文件夹的路径

    HmiImageSuffix          = dkz9_tgmt_hmi.png     # 进入游戏时，这一材质就会被换成HMI屏，且会自动更新
    TDTImageSuffix          = TDT.png     # 进入游戏时，这一材质就会被换成TDT，且会自动更新
    
## 常见错误
### ...  参数不正确，在TGMTAts.Load()  ...（后略）
请检查ImageAssetPath，HmiImageSuffix，TDTImageSuffix的配置是否正确