# NINA 极轴对齐插件架构设计文档

## 概述

NINA 极轴对齐插件是一个为天文摄影应用N.I.N.A.（Nighttime Imaging 'N' Astronomy）开发的专业极轴校准插件。该插件实现了三点极轴对齐（Three Point Polar Alignment, TPPA）算法，能够在天空中的任何位置进行精确的极轴校准，而无需指向极点附近。

### 核心功能特性
- 三点极轴对齐算法实现
- 支持自动化和手动模式
- 集成Avalon通用极轴对齐系统（UPA）支持
- 实时误差可视化和校正指导
- 大气折射补偿
- 南北半球兼容
- 序列化集成和独立面板操作

## 技术栈与依赖

### 核心框架
- **.NET Framework**: WPF桌面应用程序框架
- **MVVM模式**: 使用CommunityToolkit.Mvvm
- **依赖注入**: MEF (Managed Extensibility Framework)
- **序列化**: Newtonsoft.Json

### 外部依赖
- **NINA.Plugin**: 插件基础框架
- **Accord.NET**: 数学计算和几何运算
- **Serilog**: 日志记录
- **FluentAssertions**: 单元测试断言库

### 数据存储
- **SQLite**: 天体数据库存储（外部依赖）
- **应用程序设置**: .NET Configuration

## 组件架构

### 插件主体层

```mermaid
graph TB
    A[PolarAlignmentPlugin] --> B[UniversalPolarAlignmentVM]
    A --> C[DockablePolarAlignmentVM]
    A --> D[PolarAlignment序列指令]
    
    C --> E[TPAPAVM]
    D --> E
    
    E --> F[PolarErrorDetermination]
    E --> G[Vector3数学运算]
    E --> H[RefractionParameters]
```

#### PolarAlignmentPlugin (主插件类)
- **文件**: `PolarAlignmentPlugin.cs`
- **职责**: 插件生命周期管理、设置管理、依赖注入容器初始化
- **接口**: `IPluginManifest`, `INotifyPropertyChanged`
- **关键功能**:
  - 设置升级管理 (`Properties.Settings.Default.UpdateSettings`)
  - UniversalPolarAlignmentVM单例管理
  - 插件配置属性管理（方向、移动速率、搜索半径等）
  - 颜色配置（高度角误差、方位角误差、总误差等）

#### DockablePolarAlignmentVM (可停靠面板)
- **文件**: `Dockables/DockablePolarAlignmentVM.cs`
- **职责**: 成像界面中的独立极轴对齐面板
- **接口**: `IDockableVM`, `ICameraConsumer`, `ISubscriber`
- **关键功能**:
  - 实时相机控制和图像获取
  - 板解算集成
  - 消息代理通信 (`StartAlignmentTopic`, `StopAlignmentTopic`)
  - 参数配置通过消息传递

#### PolarAlignment (序列指令)
- **文件**: `Instructions/PolarAlignment.cs`
- **职责**: 高级序列中的极轴对齐指令
- **接口**: `ISequenceItem`, `IValidatable`, `ISubscriber`
- **关键功能**:
  - 序列执行生命周期管理
  - 参数验证和配置
  - 步骤进度跟踪
  - 暂停/恢复功能
  - 自动化和手动模式支持

### 核心算法层

#### TPAPAVM (三点极轴对齐视图模型)
- **文件**: `TPAPAVM.cs`
- **职责**: 极轴对齐的核心业务逻辑控制器

**核心流程**:
1. **ActivateFirstStep()**: 初始化第一测量点
2. **ActivateSecondStep()**: 沿赤经轴移动到第二点
3. **ActivateThirdStep()**: 继续移动到第三点  
4. **ActivateFourthStep()**: 计算误差并提供校正指导

**关键方法**:
- `UpdateDetails()`: 更新板解算结果和误差计算
- `SelectNewReferenceStar()`: 手动选择参考星
- `MoveCloser()`: UPA自动校正移动
- `CalculateErrorDetails()`: 误差细节可视化计算

#### PolarErrorDetermination (极轴误差计算)
- **文件**: `TPAPAVM.cs` (内部类)
- **职责**: 三点极轴对齐的数学核心

**输入参数**:
- 三个测量位置的板解算结果
- 观测地理位置（纬度、经度、海拔）
- 大气折射参数
- 折射校正开关

**计算算法**:
```
1. 通过三点确定望远镜轴向量
   平面法向量 = Vector3.DeterminePlaneVector(位置1, 位置2, 位置3)
   
2. 将轴向量转换为地平坐标
   实际极轴 = 轴向量.ToTopocentric()
   
3. 计算与理论极轴的偏差
   理论极轴 = (方位角=0°, 高度角=纬度)
   
4. 输出校正量
   高度角误差 = 实际高度 - 理论高度
   方位角误差 = 实际方位 - 理论方位
```

### 数学运算层

#### Vector3 (三维向量运算)
- **文件**: `Vector3.cs`
- **职责**: 专门的三维向量数学库

**核心功能**:
- 球面坐标与直角坐标转换
- 罗德里格斯旋转公式实现 (`RotateByRodrigues`)
- 向量叉积、点积运算
- 平面法向量计算

**关键方法**:
- `CoordinatesToUnitVector()`: 天球坐标转单位向量
- `DeterminePlaneVector()`: 三点确定平面法向量
- `RotateByRodrigues()`: 绕轴旋转变换
- `ToTopocentric()`: 向量转地平坐标

#### RefractionParameters (大气折射参数)
- **文件**: `RefractionParameters.cs`
- **职责**: 大气折射修正计算

**参数来源**:
- 气象设备实时数据（压强、温度、湿度）
- 标准大气参数fallback
- 波长设定（默认0.55μm）

### 设备集成层

#### UniversalPolarAlignmentVM (UPA系统集成)
- **文件**: `Avalon/UniversalPolarAlignmentVM.cs`
- **职责**: Avalon通用极轴对齐系统的集成控制

**通信协议**:
- 串口通信（通过UniversalPolarAlignment类）
- 自动端口检测和连接
- 位置反馈和运动控制

**自动校正算法**:
```
1. 误差评估: 比较高度角与方位角误差大小
2. 轴向选择: 优先校正较大误差轴向
3. 运动量计算: 误差角分 × 0.75倍衰减系数
4. 方向检测: 根据校正效果自动反转运动方向
5. 迭代校正: 直到误差小于设定阈值
```

#### UniversalPolarAlignment (硬件通信)
- **文件**: `Avalon/UniversalPolarAlignment.cs`
- **职责**: 与Avalon UPA硬件的直接通信

### 用户界面层

#### 数据转换器 (Converters)
WPF数据绑定的专用转换器：

- **AddToDoubleConverter**: 数值加法运算
- **ClipToScaleConverter**: 缩放裁剪转换  
- **ErrorDetailToClipPathSegmentCollectionConverter**: 误差细节转路径分段
- **InvertCanvasBoundsConverter**: 画布边界反转
- **PointToCircleParameterConverter**: 点到圆形参数转换

#### 错误可视化
实时误差指示系统：

**可视化元素**:
- 30角秒、1角分、5角分同心圆
- 实时误差向量显示
- 颜色编码误差等级
- 交互式参考星选择

**相关类**:
- `ErrorDetail`: 误差详细信息可视化
- `ErrorLines`: 误差线条显示

### 配置管理

#### 应用程序设置
- **文件**: `Properties/Settings.Designer.cs`
- **层次化管理**:

**设置类别**:
- **默认运动参数**: 速率、距离、方向
- **UI配置**: 颜色、超时因子
- **硬件集成设置**: UPA配置
- **日志和调试选项**: 误差记录、自动暂停

## 核心算法流程

### 三点极轴对齐算法

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as PolarAlignment
    participant T as TPAPAVM
    participant M as 望远镜
    participant C as 相机
    participant S as 板解算
    participant E as PolarErrorDetermination

    U->>P: 启动极轴对齐
    P->>M: 指向起始位置
    P->>C: 拍摄第一张图像
    C->>S: 板解算
    S->>P: 返回坐标1
    
    P->>M: 沿赤经轴移动
    P->>C: 拍摄第二张图像  
    C->>S: 板解算
    S->>P: 返回坐标2
    
    P->>M: 继续沿赤经轴移动
    P->>C: 拍摄第三张图像
    C->>S: 板解算  
    S->>P: 返回坐标3
    
    P->>E: 计算极轴误差(坐标1,2,3)
    E->>P: 返回误差量和方向
    P->>T: 显示校正界面
    T->>U: 实时误差更新和校正指导
```

### 误差计算数学模型

**基本原理**: 
通过三个不同位置的板解算结果，利用向量几何确定望远镜的实际旋转轴，然后与理论极轴比较得出校正量。

**数学步骤**:
1. **向量化**: 将三个天球坐标转换为三维单位向量
2. **平面拟合**: 通过叉积运算确定三点所在平面的法向量
3. **轴向确定**: 平面法向量即为望远镜实际旋转轴
4. **误差计算**: 实际轴与理论极轴的角度差
5. **分量分解**: 将总误差分解为高度角和方位角分量

### 大气折射补偿算法

**物理背景**: 
大气折射会使天体的视位置偏离真实位置，影响极轴对齐精度。

**补偿策略**:
- **真极点模式**: 计算大气折射后的真实极点位置
- **视极点模式**: 使用未经折射校正的视极点位置
- **参数获取**: 实时气象数据或标准大气参数
- **计算模型**: 基于温度、压强、湿度的折射公式

## 单元测试架构

### 测试策略
- **文件**: `NINA.Plugins.PolarAlignment.Test/PolarErrorDeterminationTest.cs`
- **重点**: 验证极轴误差计算算法的准确性

**测试用例设计**:
- **零误差验证**: 理想对齐情况下误差应为零
- **已知误差测试**: 人工设置误差的精度验证
- **半球一致性**: 南北半球计算结果一致性
- **折射影响测试**: 有/无折射补偿的结果对比
- **外部验证**: 与Astropy天文计算库的结果对比

**测试数据来源**:
- 模拟的完美对齐场景
- 已知偏差的测试案例
- 外部天文软件生成的参考数据

## 部署架构

### 插件集成模式
作为NINA插件的标准MEF集成：

**导出接口**:
- `IPluginManifest`: 插件清单
- `IDockableVM`: 可停靠面板
- `ISequenceItem`: 序列指令
- `ResourceDictionary`: UI资源

**生命周期管理**:
- 插件加载时的依赖注入
- 设置升级和迁移
- 清理和资源释放

### 配置文件结构
```
PolarAlignment/
├── Properties/
│   ├── Settings.settings        # 用户配置
│   └── AssemblyInfo.cs         # 程序集信息
├── Locale/                     # 多语言资源
├── Options.xaml               # 配置界面
├── Avalon/                    # UPA集成
├── Converters/                # UI转换器
├── Dockables/                 # 可停靠面板
└── Instructions/              # 序列指令
```

### 日志和诊断
**日志层次**:
- Info: 操作流程记录
- Warning: 异常情况提醒  
- Error: 错误和异常捕获
- Debug: 详细的调试信息

**输出位置**:
- NINA主日志系统集成
- 可选的独立极轴对齐日志文件
- 错误调整过程的详细记录

## 性能考虑

### 计算优化
- **向量运算**: 使用单位向量减少计算量
- **板解算缓存**: 避免重复解算同一图像
- **UI响应性**: 长时间操作使用异步模式
- **内存管理**: 大图像的及时释放

### 并发处理
- **设备访问同步**: 相机和望远镜的互斥访问
- **UI线程安全**: 跨线程的属性更新保护
- **取消机制**: 长时间操作的中断支持

### 错误恢复
- **设备断线重连**: 自动重试机制
- **板解算失败**: 自动调整参数重试
- **移动超时**: 备用策略和用户提示
- **状态恢复**: 意外中断后的状态恢复

## 代码质量

### 代码组织
- **职责分离**: 每个类都有明确的单一职责
- **接口驱动**: 大量使用接口进行解耦
- **依赖注入**: MEF框架提供的松耦合
- **异步模式**: 广泛使用async/await模式

### 错误处理
- **统一异常处理**: 在关键位置进行异常捕获
- **操作取消**: 支持CancellationToken的标准模式
- **资源清理**: 实现IDisposable接口进行资源管理
- **用户友好**: 异常转换为用户可理解的提示

### 可维护性
- **配置外置**: 大量参数可通过设置调整
- **可扩展**: 基于接口的设计便于扩展
- **测试覆盖**: 核心算法有完整的单元测试
- **文档完善**: 关键方法有详细的注释说明

这个架构设计体现了现代.NET应用程序的最佳实践，具有良好的可维护性、可扩展性和可测试性。