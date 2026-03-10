```mermaid
flowchart LR
  subgraph UI["WPF UI 层 (JiXingCloudControl)"]
    View["View/XAML"]
    VM["ViewModel (MVVM + CommunityToolkit.Mvvm)"]
    OM["ObservableModel"]
    HC["HandyControl 组件/弹窗/通知"]
    MSG["WeakReferenceMessenger"]
  end

  subgraph Core["业务服务层 (JiXingCloudControl.Service)"]
    DS["DeviceService\n设备扫描/监控/连接"]
    SCM["ScreenCastManageService\n投屏任务调度"]
    SCS["ScreenCastService\n视频流接收/渲染"]
    PM["ProxyManage\n代理生命周期管理"]
    PST["ProxyService\n设备代理任务"]
    SQL["SQLService\nSQLite/SQLCipher"]
    AG["AppGlobal\n全局配置与事件"]
  end

  subgraph Lib["能力库层"]
    ADB["JiXingAdb\nADB Client/Monitor/Socket"]
    AUTO["JXMobileAutoCore\n自动化动作+图像识别(OpenCV)"]
    SCRIPT["ScriptCollection\n脚本模型/流程/资源"]
  end

  subgraph External["外部资源"]
    DEV["Android Devices"]
    BIN["adb/xray/hysteria/aapt/脚本文件"]
    DB["db.sqlite3"]
  end

  View --> VM
  VM --> OM
  VM --> HC
  VM --> MSG

  VM --> DS
  VM --> SCM
  VM --> PM
  VM --> SQL
  VM --> AG

  DS --> ADB
  SCM --> SCS
  SCM --> DS
  PM --> PST
  PM --> SQL

  VM --> AUTO
  VM --> SCRIPT
  SCRIPT --> AUTO
  SCRIPT --> ADB

  DS --> DEV
  SCS --> DEV
  PST --> DEV

  SQL --> DB
  DS --> BIN
  SCS --> BIN
  PST --> BIN

```
```mermaid
sequenceDiagram
  participant App as App(App.xaml.cs)
  participant MW as MainWindowModel
  participant SQL as SQLService
  participant AG as AppGlobal
  participant ADB as AdbService/JiXingAdb
  participant DS as DeviceService
  participant SCM as ScreenCastManageService
  participant SCS as ScreenCastService
  participant PM as ProxyManage
  participant PST as ProxyService
  participant UI as ScreenList/GroupList ViewModel
  participant DB as SQLite

  App->>AG: LoadAppConfig()
  App->>SQL: Init() / CreateTable()
  SQL->>DB: 打开并准备表结构

  MW->>ADB: StartService(adbPath)
  MW->>SCM: Start() 启动投屏任务线程
  MW->>DS: StartDeviceMonitor(monitor)
  DS->>DS: Init() 读取扫描网段配置
  DS->>DB: 读 EthernetScanModel
  DS->>ADB: monitor.Start()

  MW->>PM: Start()
  PM->>SCM: 订阅 ScreenCastSuccessEventHandler

  DS-->>SCM: DeviceConnected 事件
  SCM->>SCM: AddTask(device) 入队
  SCM->>SCS: StartScreenCastConnect + StartReceiveStream()
  SCS-->>SCM: 投屏成功
  SCM-->>UI: ScreenCastSuccessEventHandler(新增 DeviceListOM)
  UI->>UI: 刷新分组/列表/控制区绑定

  SCM-->>PM: ScreenCastSuccessEventHandler
  PM->>SQL: 查询 ProxyModel by RoSerialNo
  SQL->>DB: 读代理配置
  PM->>PST: new ProxyService(...).Start()
  PST->>PST: 下发/启动代理任务到设备

```