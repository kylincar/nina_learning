# NINA极轴对齐插件图像获取与板解算详细说明

## 概述

NINA极轴对齐插件通过三点板解算(Three Point Polar Alignment, TPPA)算法实现精确的极轴对齐。本文档详细描述插件如何获取图像、执行板解算、进行天球坐标解析，以及计算极轴误差的完整工作流程。

## 技术架构

### 核心组件
- **PolarAlignment.cs**: 主要序列执行器，负责图像获取和板解算流程  
- **TPAPAVM.cs**: 三点极轴对齐视图模型，包含误差计算逻辑
- **Vector3.cs**: 三维向量数学库，处理天球坐标转换
- **PolarErrorDetermination**: 极轴误差计算核心类

## 图像获取流程

### 1. 图像采集配置

插件通过以下步骤配置图像采集参数：

```csharp
// PolarAlignment.cs:733-740
var seq = new CaptureSequence() { 
    Binning = Binning,           // 像素合并参数
    Gain = Gain,                 // 增益设置  
    ExposureTime = ExposureTime, // 曝光时间
    Offset = Offset,             // 偏置值
    FilterType = Filter,         // 滤镜选择
    ImageType = ImageTypes.SNAPSHOT  // 快照模式
};
```

**参数详解**:
- `Binning`: 像素合并，提高信噪比，减少读出噪声
- `Gain`: 相机增益，控制信号放大倍数
- `ExposureTime`: 曝光时间，平衡星点亮度和拖尾
- `Offset`: 偏置值，调整ADC基准电平
- `FilterType`: 滤镜类型，影响光谱响应
- `ImageTypes.SNAPSHOT`: 快照模式，优化采集速度

### 2. 图像采集执行

#### 核心采集方法 (PolarAlignment.cs:741-747)

```csharp
IRenderedImage image = null;
try {
    progress.Report(new ApplicationStatus() { Status = $"Capturing new image to solve..." });
    image = await imagingMediator.CaptureAndPrepareImage(seq, new PrepareImageParameters(true, false), token, progress);
} catch (Exception ex) {
    Logger.Error(ex);
}
```

**关键参数说明**:
- `PrepareImageParameters(true, false)`: 启用图像预处理(暗场、平场校正)，禁用自动保存
- 异步执行，支持取消令牌
- 完整的异常处理，记录错误日志

**图像预处理流程**:
1. 原始图像读取
2. 暗场减除(Dark subtraction)
3. 平场校正(Flat fielding)  
4. 热像素修复
5. 图像格式转换

### 3. 板解算器选择与配置

#### 解算器选择逻辑 (PolarAlignment.cs:726-731)

```csharp
var solver = plateSolverFactory.GetPlateSolver(profileService.ActiveProfile.PlateSolveSettings);
IPlateSolver blindSolver = null;
if (ManualMode && !telescopeMediator.GetInfo().Connected) {
    Logger.Debug("Manual mode is enabled and no telescope is connected. Spawning the blind solver");
    blindSolver = plateSolverFactory.GetBlindSolver(profileService.ActiveProfile.PlateSolveSettings);
}
```

**解算器类型**:
- **标准解算器**: 需要望远镜位置提示，搜索范围有限，速度快
- **盲解算器**: 无需位置提示，全天搜索，适用于手动模式

**推荐解算器配置**:
- 主解算器: ASTAP (速度快，精度高)
- 盲解算器: ASTAP或ASTROMETRY_NET 
- 避免使用: ASTROMETRY_NET作为主解算器(太慢)

## 板解算参数配置与执行

### 板解算参数构建 (PolarAlignment.cs:748-759)

```csharp
var parameter = new PlateSolveParameter() {
    Binning = Binning?.X ?? 1,
    Coordinates = telescopeMediator.GetCurrentPosition(),
    DownSampleFactor = profileService.ActiveProfile.PlateSolveSettings.DownSampleFactor,
    FocalLength = profileService.ActiveProfile.TelescopeSettings.FocalLength,
    MaxObjects = profileService.ActiveProfile.PlateSolveSettings.MaxObjects,
    PixelSize = profileService.ActiveProfile.CameraSettings.PixelSize,
    Regions = profileService.ActiveProfile.PlateSolveSettings.Regions,
    SearchRadius = usedSearchRadius,
    DisableNotifications = true
};
```

**参数详解**:
- `Coordinates`: 当前望远镜指向，作为搜索中心
- `SearchRadius`: 搜索半径(度)，失败时自动增加
- `FocalLength` + `PixelSize`: 计算角分辨率(角秒/像素)
- `DownSampleFactor`: 图像降采样因子，提升速度
- `MaxObjects`: 最大检测星点数量
- `Regions`: 搜索区域限制

### 搜索半径自适应机制

```csharp
do {
    result = await imageSolver.Solve(image.RawImageData, parameter, progress, token);
    if (!result.Success) {
        usedSearchRadius += searchRadiusIncrementOnFailure;
        await CoreUtil.Wait(TimeSpan.FromSeconds(1), token, progress, "Plate solve failed. Retrying...");
    }
} while (result.Success == false);
```

解算失败时自动增加搜索半径并重试，确保最终成功率。

### 板解算执行流程

1. **星点检测**: 在图像中识别恒星位置
2. **星表匹配**: 与星表中的已知恒星位置匹配
3. **WCS计算**: 计算世界坐标系变换参数
4. **精度验证**: 验证解算精度是否满足要求

## 天球坐标解析与变换

### 1. 坐标系统变换

#### 天球坐标到三维向量 (Vector3.cs:63-78)

```csharp
public static Vector3 CoordinatesToUnitVector(TopocentricCoordinates topo) {
    var theta = -topo.Azimuth.Radians;           // 方位角(负号处理坐标系差异)
    var phi = (Math.PI / 2d) - topo.Altitude.Radians;  // 极角(90° - 高度角)
    var x = Math.Cos(theta) * Math.Sin(phi);     // 直角坐标X
    var y = Math.Sin(theta) * Math.Sin(phi);     // 直角坐标Y  
    var z = Math.Cos(phi);                       // 直角坐标Z
    return new Vector3(x, y, z);
}
```

**数学原理**:
- 使用球面坐标系转换公式
- 天球坐标系: 地平坐标系(方位角, 高度角)
- 直角坐标系: 右手坐标系，Z轴指向天顶
- 生成单位向量表示天体方向

### 2. 大气折射校正

#### 位置对象构造 (TPAPAVM.cs:690-703)

```csharp
public Position(Coordinates coordinates, double positionAngle, Angle latitude, Angle longitude, double elevation, RefractionParameters refractionParameters) {
    double pressurehPa = refractionParameters.PressureHPa;
    double temperature = refractionParameters.Temperature;
    double relativeHumidity = refractionParameters.RelativeHumidity;
    double wavelength = refractionParameters.Wavelength;
    
    // 应用大气折射校正
    Topocentric = coordinates.Transform(latitude, longitude, elevation, pressurehPa, temperature, relativeHumidity, wavelength, coordinates.DateTime.Now);
    Vector = Vector3.CoordinatesToUnitVector(Topocentric);
    PositionAngle = positionAngle;
}
```

**折射参数获取策略**:
1. **优先级1**: 气象设备实时数据  
2. **优先级2**: 手动设置的气象参数
3. **优先级3**: 标准大气参数
   - 温度: 15°C
   - 气压: 1013.25 hPa  
   - 湿度: 50%
   - 波长: 0.55μm (绿光)

### 3. 坐标变换流程

```mermaid
graph TD
    A[赤道坐标系<br/>J2000.0] --> B[地平坐标系<br/>本地时刻]
    B --> C[大气折射校正]
    C --> D[三维单位向量]
    D --> E[极轴误差计算]
    
    F[气象参数] --> C
    G[观测地点] --> B
    H[观测时间] --> B
```

## 三点极轴对齐算法

### 1. 三点测量流程

#### 测量点获取 (PolarAlignment.cs:464-506)

```csharp
// 第一测量点 - 初始位置
var solve1 = await Solve(TPAPAVM, 5.0, progress, localCTS.Token);
var refractionParameter = RefractionParameters.GetRefractionParameters(weatherDataMediator.GetInfo());
var position1 = new Position(solve1.Coordinates, solve1.PositionAngle, Latitude, Longitude, Elevation, refractionParameter);

// 第二测量点 - 移动后
PlateSolveResult solve2 = null;
if (!ManualMode) {
    solve2 = await AutomatedNextPoint(progress, localCTS.Token);
} else {
    solve2 = await ManualNextPoint(solve1, progress, localCTS.Token);
}
var position2 = new Position(solve2.Coordinates, solve2.PositionAngle, Latitude, Longitude, Elevation, refractionParameter);

// 第三测量点 - 再次移动后  
PlateSolveResult solve3 = null;
if (!ManualMode) {
    solve3 = await AutomatedNextPoint(progress, localCTS.Token);
} else {
    solve3 = await ManualNextPoint(solve2, progress, localCTS.Token);
}
var position3 = new Position(solve3.Coordinates, solve3.PositionAngle, Latitude, Longitude, Elevation, refractionParameter);
```

### 2. 自动移动控制

#### 轴移动算法 (PolarAlignment.cs:771-824)

```csharp
private async Task MoveToNextPoint(double moveDistance, double rate, IProgress<ApplicationStatus> progress, CancellationToken token) {
    var startPosition = telescopeMediator.GetCurrentPosition();
    var rates = telescopeMediator.GetInfo().PrimaryAxisRates;
    
    // 选择合适的移动速率
    var foundRate = rates.OrderBy(x => x.Item2).LastOrDefault(x => x.Item1 <= rate && rate <= x.Item2 || x.Item2 < rate);
    var adjustedRate = Math.Min(rate, foundRate.Item2);
    
    // 开始轴移动
    telescopeMediator.MoveAxis(Core.Enum.TelescopeAxes.Primary, EastDirection ? adjustedRate : -adjustedRate);
    
    // 监控移动距离
    var timeToDestination = TimeSpan.FromSeconds(moveDistance / adjustedRate * Settings.Default.MoveTimeoutFactor);
    using (var cts = CancellationTokenSource.CreateLinkedTokenSource(token)) {
        cts.CancelAfter(timeToDestination);
        while (Distance(currentPosition.RADegrees, startPosition.RADegrees) < moveDistance) {
            await Task.Delay(100, cts.Token);
            currentPosition = telescopeMediator.GetCurrentPosition();
        }
    }
    
    // 停止移动并等待稳定
    telescopeMediator.MoveAxis(Core.Enum.TelescopeAxes.Primary, 0);
    await CoreUtil.Wait(TimeSpan.FromSeconds(profileService.ActiveProfile.TelescopeSettings.SettleTime), token, progress, "Settling");
}
```

**移动参数**:
- `MoveRate`: 移动速率 (°/秒，默认1.0)
- `TargetDistance`: 目标移动距离 (°，默认30)
- `EastDirection`: 移动方向选择  
- `MoveTimeoutFactor`: 移动超时倍数(安全机制)

### 3. 极轴误差计算

#### 平面法向量确定 (Vector3.cs:88-101)

```csharp
public static Vector3 DeterminePlaneVector(Vector3 A, Vector3 B, Vector3 C) {
    // 确定通过三点A, B, C的平面及其法向量
    var v2Minusv1 = B - A;       // 向量AB
    var v3Minusv2 = C - B;       // 向量BC
    
    // 叉积计算平面法向量: (B-A) × (C-B)
    var cross = CrossProduct(v2Minusv1, v3Minusv2);
    
    // 转换为单位向量
    return cross.ToUnitVector();
}
```

**几何原理**:
- 三点确定一个平面(望远镜轴绕行轨迹)
- 平面法向量即为望远镜轴方向
- 与理论极轴方向比较得出误差

#### 误差计算构造器 (TPAPAVM.cs:502-524)

```csharp
public PolarErrorDetermination(PlateSolveResult referenceFrame, Position position1, Position position2, Position position3, 
    Angle latitude, Angle longitude, double elevation, RefractionParameters refractionParameters, bool correctForRefraction, double declinationSpreadArcsec) {
    
    // 通过三点确定望远镜轴向量
    var planeVector = Vector3.DeterminePlaneVector(FirstPosition.Vector, SecondPosition.Vector, ThirdPosition.Vector);
    
    // 检查向量方向(确保指向正确的半球)
    if ((Northern && planeVector.X < 0) || (!Northern && planeVector.X > 0)) {
        planeVector = new Vector3(-planeVector.X, -planeVector.Y, -planeVector.Z);
    }
    
    // 计算实际极轴位置
    InitialMountAxisErrorPosition = new Position(planeVector, Latitude, Longitude, Elevation);
    
    // 执行误差计算
    CalculateMountAxisError(refractionParameters, correctForRefraction);
}
```

#### 误差计算方法 (TPAPAVM.cs:633-677)

```csharp
private void CalculateMountAxisError(RefractionParameters refractionParameters, bool correctForRefraction) {
    var pole = Math.Abs(Latitude.Degree);
    
    // 折射校正处理
    if (!correctForRefraction) {
        pole = AstroUtil.CalculateRefractedAltitude(pole, refractionParameters.PressureHPa, 
            refractionParameters.Temperature, refractionParameters.RelativeHumidity, refractionParameters.Wavelength);
        if(double.IsNaN(pole)) {
            pole = Math.Abs(Latitude.Degree);
            Logger.Error($"Refracted pole could not be calculated. Falling back to non-refracted pole: {pole}");
        }
    }
    
    var actualAxis = InitialMountAxisErrorPosition.Topocentric;
    
    if (Northern) {
        // 北半球: 理论极轴 = 方位角0°, 高度角=纬度
        InitialMountAxisAltitudeError = actualAxis.Altitude - Angle.ByDegree(pole);
        InitialMountAxisAzimuthError = actualAxis.Azimuth;
    } else {
        // 南半球: 理论极轴 = 方位角180°, 高度角=-纬度  
        InitialMountAxisAltitudeError = actualAxis.Altitude + Angle.ByDegree(pole);
        InitialMountAxisAzimuthError = actualAxis.Azimuth + Angle.ByDegree(180);
    }
    
    // 处理方位角范围归一化
    if (InitialMountAxisAzimuthError.Degree > 180) {
        InitialMountAxisAzimuthError = Angle.ByDegree(InitialMountAxisAzimuthError.Degree - 360);
    }
    if (InitialMountAxisAzimuthError.Degree < -180) {
        InitialMountAxisAzimuthError = Angle.ByDegree(InitialMountAxisAzimuthError.Degree + 360);
    }
    
    // 总误差计算(毕达哥拉斯定理)
    InitialMountAxisTotalError = Angle.ByDegree(
        Accord.Math.Tools.Hypotenuse(InitialMountAxisAltitudeError.Degree, InitialMountAxisAzimuthError.Degree)
    );
}
```

## 连续校正与实时反馈

### 1. 连续板解算循环

在三点测量完成后，插件进入连续监控模式：

```csharp
do {
    await WaitIfPaused(localCTS.Token, progress);
    
    // 连续板解算
    var continuousSolve = await Solve(TPAPAVM, 0, progress, localCTS.Token);
    if (continuousSolve.Success) {
        // 更新误差计算
        await TPAPAVM.UpdateDetails(continuousSolve, progress, localCTS.Token);
        
        // 发布误差消息给其他组件
        await messageBroker.Publish(new PolarAlignmentErrorMessage(
            correlatedGuid,
            altitudeError: TPAPAVM.PolarErrorDetermination.CurrentMountAxisAltitudeError.Degree,
            azimuthError: TPAPAVM.PolarErrorDetermination.CurrentMountAxisAzimuthError.Degree,
            totalError: TPAPAVM.PolarErrorDetermination.CurrentMountAxisTotalError.Degree
        ));
        
        // 检查是否达到精度要求
        var totalErrorMinutes = Math.Abs(TPAPAVM.PolarErrorDetermination.CurrentMountAxisTotalError.ArcMinutes);
        if (totalErrorMinutes <= AlignmentTolerance) {
            localCTS.Cancel(); // 自动完成
        }
        
        // UPA自动校正(如果启用)
        await TPAPAVM.MoveCloser(progress, localCTS.Token);
    }
} while (!localCTS.Token.IsCancellationRequested);
```

### 2. 参考星跟踪

#### 参考星选择 (TPAPAVM.cs:86-97)

```csharp
public async Task SelectNewReferenceStar(Point p, CancellationToken token) {
    await selectNewStarLock.WaitAsync();
    try {
        // 在指定位置附近查找最近的星
        ReferenceStar = await GetClosestStarPosition(Image, p, default, token);
        
        // 计算参考星的天球坐标
        ReferenceStarCoordinates = PolarErrorDetermination.CurrentReferenceFrame.Coordinates.Shift(
            ReferenceStar.X - Center.X, ReferenceStar.Y - Center.Y, 
            PolarErrorDetermination.CurrentReferenceFrame.Orientation, ArcsecPerPix, ArcsecPerPix);
        
        // 重新计算误差详情
        CalculateErrorDetails();
    } finally {
        selectNewStarLock.Release();
    }
}
```

#### 误差更新机制 (TPAPAVM.cs:99-117)

```csharp
public async Task UpdateDetails(PlateSolveResult psr, IProgress<ApplicationStatus> progress, CancellationToken token) {
    PolarErrorDetermination.CurrentReferenceFrame = psr;
    
    // 检查坐标偏移是否超过像素分辨率
    if ((psr.Coordinates - CurrentReferenceFrame.Coordinates).Distance.ArcSeconds > ArcsecPerPix) {
        // 重新检测参考星位置(最小化投影误差)
        var p = ReferenceStarCoordinates.XYProjection(psr.Coordinates, Center, ArcsecPerPix, ArcsecPerPix, psr.Orientation);
        await SelectNewReferenceStar(p, token);
    } else {
        // 直接投影更新
        ReferenceStar = ReferenceStarCoordinates.XYProjection(psr.Coordinates, Center, ArcsecPerPix, ArcsecPerPix, psr.Orientation);
        CalculateErrorDetails();
    }
    
    WaitingForUpdate = false;
}
```

### 3. 实时误差可视化

#### 误差详情计算 (TPAPAVM.cs:185-258)

```csharp
private void CalculateErrorDetails() {
    var refractionParams = RefractionParameters.GetRefractionParameters(weatherDataMediator.GetInfo());
    var currentCenter = PolarErrorDetermination.CurrentReferenceFrame;
    
    // 计算原点在当前图像中的投影位置
    var originPixel = PolarErrorDetermination.InitialReferenceFrame.Coordinates.XYProjection(
        currentCenter.Coordinates, Center, ArcsecPerPix, ArcsecPerPix, currentCenter.Orientation);
    
    // 计算目标位置(零误差点)的投影
    var destinationAltAz = PolarErrorDetermination.GetDestinationCoordinates(
        -PolarErrorDetermination.InitialMountAxisAzimuthError.Degree, 
        -PolarErrorDetermination.InitialMountAxisAltitudeError.Degree, refractionParams).Transform(Epoch.J2000);
    var destinationPixel = destinationAltAz.XYProjection(currentCenter.Coordinates, Center, ArcsecPerPix, ArcsecPerPix, currentCenter.Orientation);
    
    // 分别计算方位角和高度角校正向量
    var azimuthCorrectionVector = CalculateAzimuthCorrectionVector(...);
    var altitudeCorrectionVector = CalculateAltitudeCorrectionVector(...);
    
    // 根据运动效果计算当前误差
    PolarErrorDetermination.CurrentMountAxisAzimuthError = CalculateCurrentAzimuthError(...);
    PolarErrorDetermination.CurrentMountAxisAltitudeError = CalculateCurrentAltitudeError(...);
    PolarErrorDetermination.CurrentMountAxisTotalError = CalculateTotalError(...);
    
    // 更新可视化组件
    ErrorDetail = new ErrorDetail(Center, correctedAltitudePixel, correctedAzimuthPixel, destinationPixel);
    ErrorDetail.Shift(new Vector(ReferenceStar.X - Center.X, ReferenceStar.Y - Center.Y));
}
```

## 性能优化与错误处理

### 1. 板解算优化

- **搜索半径策略**: 失败时递增，成功时保持
- **降采样优化**: 减少计算量，保持精度  
- **解算器选择**: ASTAP优于Astrometry.net
- **超时机制**: 避免无限等待

### 2. 并发控制

```csharp
private SemaphoreSlim selectNewStarLock = new SemaphoreSlim(1);
private SemaphoreSlim starDetectionLock = new SemaphoreSlim(1);
```

确保星点检测和参考星选择的线程安全。

### 3. 错误处理与容错

#### 板解算失败恢复

```csharp
do {
    result = await imageSolver.Solve(image.RawImageData, parameter, progress, token);
    if (!result.Success) {
        usedSearchRadius += searchRadiusIncrementOnFailure;
        await CoreUtil.Wait(TimeSpan.FromSeconds(1), token, progress, "Plate solve failed. Retrying...");
    }
} while (result.Success == false);
```

#### 数值计算保护

```csharp
if(double.IsNaN(pole)) {
    pole = Math.Abs(Latitude.Degree);
    Logger.Error($"Refracted pole could not be calculated. Falling back to non-refracted pole: {pole}");
}
```

## 总结

NINA极轴对齐插件通过精密的三点板解算算法，实现了：

1. **自动化图像获取**: 智能参数配置，自适应重试机制
2. **高精度板解算**: 多解算器支持，动态搜索半径调整  
3. **严格的坐标变换**: 大气折射校正，多坐标系转换
4. **实时误差计算**: 三维向量数学，几何投影算法
5. **智能可视化**: 实时误差指示，直观校正引导
6. **硬件集成**: UPA自动校正，串口通信控制

整个系统通过数学建模、天文计算和硬件控制的深度集成，为天文摄影提供了专业级的极轴对齐解决方案。图像获取到天球坐标解析的完整流程确保了极轴误差测量的高精度和可靠性。