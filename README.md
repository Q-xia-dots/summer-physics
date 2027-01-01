# summer物理

一个静态的交互物理模型网站，视觉与交互遵循 `../物理模型风格规范.md`。

## 打开

直接双击 `index.html`，或把它拖进浏览器。

## 页面

- `index.html`：首页，包含实时单摆预览、“力学、电磁学、光学、热学、近代物理”五大板块入口与右上角背景音乐开关；点击板块后才进入对应模型列表。
- `models/pendulum.html`：站内单摆模型，来自单文件交互模型，保留了完整物理与控件。
- `models/spring-oscillator.html` 弹簧振子的简谐运动（力学），支持水平、竖直和斜面放置，拖动振子可对照位移、速度、加速度及能量图像。
- `models/linked-balls.html` 轻杆双球与速度关联（力学），支持匀转投影、小角度摆动和大角度摆动，比较两球沿杆的速度分量及位置、速度图像。
- `models/orbit.html`：站内天体轨道模型，包含可拖动小球、圆轨道、转移椭圆、A、B 切点与 a、v、ω 推导。
- `models/electrostatics.html`：静电场的三维视图与正视图，包含点电荷、异种电荷、同种电荷、电极板、Q₁/Q₂ 独立调节、探针与可拖动试探电荷。
- `models/projectile.html`：平抛与斜抛三维模型，包含三维轨迹、立体/正视/俯视视角、速度分解、等时点、地面投影与两种运动的特征；可拖动小球沿轨迹移动；平抛以抛出点为坐标原点（竖直向上为正）；公开参数变化时保持发射塔底/斜抛抛出点锚定，轨迹随初速度明显伸缩，柱高随抛出高度明显变化；公式区含位移之比与速度之比关系。
- `models/collision.html`：站内动量守恒模型，包含弹性、非弹性、完全非弹性碰撞与动量/动能对比。
- `models/incline.html`：站内木块斜面模型，包含倾角、摩擦因数、初速度与三种运动情况。
- `models/concurrent-forces.html`：站内共点力模型，包含活结/死结切换、滑轮绕绳、可旋转杆、共点力与平行四边形矢量关系。
- `models/connected-bodies.html`：站内连接体模型，包含物块质量、平面摩擦因数、滑轮恒定阻力、实时加减速和不可伸长绳约束。
- `models/single-rod.html`：站内单杆运动模型，包含无电源阻尼/电源驱动切换、电动势、磁场、电阻、摩擦、矢量与 v-t / F安-t 图像。
- `models/capacitor-rod-initial-velocity.html`：初速度金属杆电容充电，金属杆具有初速度并向电容充电。
- `models/charged-capacitor-rod.html`：电容放电单杆，金属杆静止释放，电容放电驱动金属杆，达到匀速后继续运动到轨道末端停止。
- `models/constant-force-capacitor-rod.html`：恒力牵引电容充电，电容从零开始充电，杆在恒定外力下趋近匀加速。
- `models/double-rod.html`：双杆运动，包含等距/不等距初速度模型及光滑/有摩擦恒力模型。
- `models/dynamic-circle.html`：动态圆与磁聚焦，包含平移圆、旋转圆、放缩圆、磁聚焦、磁发散和对应例题。
- `models/particle-devices.html`：质谱仪与回旋加速器，包含质谱仪三区联动模型和可旋转视角的三维回旋加速器。
- `models/cycloid.html`：配速法与摆线，包含磁场与重力、磁场与电场、三场叠加及有初速度四种复合场模型。
- `models/generator.html` 交流发电机，支持三维转动、实时调参和交变电流波形对照。
- `models/transformer.html` 变压器（电磁学），通过匝数、串联电阻与并联负载的变化，分析电压、电流和功率。可比较双副线圈的输出。
- `models/power-transmission.html` 远距离输电（电磁学），可比较升压输电、用户增减、线路调压和从用户端反推四种情境，观察线路损耗及输电效率。
- `models/current-magnetic-field.html`：电流的磁场——右手螺旋定则的应用，包含直导线、通电螺线管、环形电流三个立体模型与正/俯/侧三视图。
- `models/left-right-hand-rules.html`：左手定则与右手定则，包含安培力、洛伦兹力、动生电动势、感生电动势四个立体动态模型与正/俯/侧三视图。
- `models/waves.html`：振动与波，包含单点振动、波的形成和波的叠加。
- `models/optics.html`：光的干涉与衍射，包含双缝干涉、劈尖干涉、牛顿环、单缝衍射和圆孔衍射。
- `models/geometric-optics.html`：光的折射、反射与全反射，包含三种实验模式、正视/立体视角、可拖动光源、介质折射率、临界角、光速与波长、波前演示和公式区。
- `models/molecular-kinetic-theory.html` 分子动理论（热学），支持扩散、布朗运动、分子力与势能。
- `models/ideal-gas.html` 理想气体的状态变化（热学），支持等温变化、等压变化、等容变化。
- `models/bohr-levels.html` 玻尔能级图（近代物理），支持发射光子、吸收与电离、谱线计数。
- `models/photoelectric-effect.html` 光电效应（近代物理），支持光电管、伏安特性、能量与频率。
- `models/blackbody-radiation.html` 黑体辐射与能量量子化（近代物理），支持空腔吸收、光谱对照、能量交换与实验数据导出。
- `models/radioactive-decay.html` 放射性元素的衰变（近代物理），支持衰变演示、半衰期统计、射线偏转与连续衰变次数推演。
- `models/nuclear-fission-fusion.html` 核裂变与核聚变（近代物理），支持链式反应、聚变通道对比、质量亏损计算和比结合能曲线点选。
- `models/vertical-circle.html` 竖直圆周运动（力学），支持轻绳、轻杆、同速对照。
- `models/emf-internal-resistance.html` 测电源电动势和内阻（电磁学），支持伏安法测量、甲乙图线、误差与修正。
- `models/resistance-resistivity.html` 测电阻和电阻率（电磁学），支持伏安法测阻、分压与限流、测电阻率。
- `models/precision-measurement.html` 螺旋测微器与游标卡尺（力学），支持螺旋测微器、游标卡尺、读数训练。
- `assets/`：共享样式、首页实时预览脚本、图标与模型预览图。

## 目录

```text
summer-physics/
├── index.html
├── models/
│   ├── pendulum.html
│   ├── spring-oscillator.html
│   ├── linked-balls.html
│   ├── orbit.html
│   ├── electrostatics.html
│   ├── collision.html
│   ├── incline.html
│   ├── concurrent-forces.html
│   ├── connected-bodies.html
│   ├── projectile.html
│   ├── single-rod.html
│   ├── capacitor-rod-initial-velocity.html
│   ├── charged-capacitor-rod.html
│   ├── constant-force-capacitor-rod.html
│   ├── double-rod.html
│   ├── dynamic-circle.html
│   ├── particle-devices.html
│   ├── cycloid.html
│   ├── generator.html
│   ├── transformer.html
│   ├── power-transmission.html
│   ├── current-magnetic-field.html
│   ├── left-right-hand-rules.html
│   ├── waves.html
│   ├── optics.html
│   ├── geometric-optics.html
│   ├── molecular-kinetic-theory.html
│   ├── ideal-gas.html
│   ├── bohr-levels.html
│   ├── photoelectric-effect.html
│   ├── blackbody-radiation.html
│   ├── radioactive-decay.html
│   ├── nuclear-fission-fusion.html
│   ├── vertical-circle.html
│   ├── emf-internal-resistance.html
│   ├── resistance-resistivity.html
│   └── precision-measurement.html
├── assets/
│   ├── site.css
│   ├── site.js
│   ├── favicon.svg
│   ├── pendulum-preview.png
│   ├── spring-oscillator-preview.webp
│   ├── linked-balls-preview.webp
│   ├── orbit-preview.png
│   ├── electrostatics-preview.webp
│   ├── collision-preview.png
│   ├── incline-preview.png
│   ├── concurrent-forces-preview.png / .webp
│   ├── connected-bodies-preview.png / .webp
│   ├── single-rod-preview.webp
│   ├── double-rod-preview.webp
│   ├── dynamic-circle-preview.webp
│   ├── particle-devices-preview.webp
│   ├── cycloid-preview.webp
│   ├── generator-preview.webp
│   ├── transformer-preview.webp
│   ├── power-transmission-preview.webp
│   ├── current-magnetic-field-preview.webp
│   ├── left-right-hand-rules-preview.webp
│   ├── waves-preview.webp
│   ├── optics-preview.webp
│   ├── geometric-optics-preview.webp
│   ├── molecular-kinetic-theory-preview.webp
│   ├── ideal-gas-preview.webp
│   ├── bohr-levels-preview.webp
│   ├── photoelectric-effect-preview.webp
│   ├── blackbody-radiation-preview.webp
│   ├── radioactive-decay-preview.webp
│   ├── nuclear-fission-fusion-preview.webp
│   ├── vertical-circle-preview.webp
│   ├── emf-internal-resistance-preview.webp
│   ├── resistance-resistivity-preview.webp
│   ├── precision-measurement-preview.webp
│   └── rough-double-rod-reference.png
└── README.md
```

## 夏老师寄语

首页寄语位于 `index.html` 的 `TEACHER MESSAGE START` 与 `TEACHER MESSAGE END` 注释之间。以后只需修改 `id="teacherMessage"` 的 `<p>` 标签内文字，不必改动其他页面结构。

## 背景音乐

首页进入时默认静音，不自动播放。访客想听时点击页面右上角音乐按钮，手动播放或暂停网易云音乐曲目《莫扎特 - 小步舞曲》（id `495823193`）。

音乐通过网易云音乐官方外链地址流式播放，不把音频文件打包进站点；无网络或曲目下架时无法播放。

## 管理后台

- 后台地址：`admin.html`，页面带 `noindex`，不从前台导航公开链接。
- 仅 GitHub 账号 `Q-xia-dots` 可使用带仓库 Contents 读写权限的令牌进入；勾选“记住这台设备”后令牌保存在该设备浏览器的 `localStorage`，关闭页面仍可进入，点击“退出登录”会清除；不写入网站源码。
- 全站浏览次数使用 Abacus 共享计数器：`summer-physics-q-xia-dots / homepage-views`。普通访客每个浏览器标签会话首次进入首页计 1 次，刷新不重复计数；站长成功登录一次后台后，该浏览器会保存非敏感的排除标记，以后本人访问首页均只读取计数、不再增加浏览次数。
- 寄语历史保存在 `data/teacher-message-history.json`；后台修改寄语时会同时更新首页 `index.html` 和历史文件并提交到 GitHub `main`，随后自动等待 GitHub Pages 构建并提示发布结果。

## 部署

这是一个纯静态站点，没有构建步骤。把 `summer-physics` 整个目录放到任意静态服务器根目录即可；保持目录内相对路径不变。

## 说明

首页的摆球是实时 Canvas 预览；点击预览卡或模型库中的卡片进入完整的可交互模型页。模型页左上角的 `← summer物理` 返回首页。

首页模型库有 34 个入口，力学 12 个、电磁学 13 个、光学 2 个、热学 2 个、近代物理 5 个。单杆运动内的 3 个电容实验仍从单杆模型进入。

首页按每张模型卡片的 `data-category` 属性分组，取值与板块按钮的 `data-category-entry` 对应。添加模型时一并更新静态计数、预览图、模式链接和页脚。浏览器会按卡片数量校准计数。

### 力学、热学与近代物理基础模型

每个模型独立运行。页面右上角可返回所属板块，切换实验时网址中的 `?mode=` 参数同步更新，便于分享课堂演示。

| 板块 | 页面 | 可直达的实验模式 |
| --- | --- | --- |
| 热学 | [分子动理论](models/molecular-kinetic-theory.html) | [扩散](models/molecular-kinetic-theory.html?mode=diffusion) · [布朗运动](models/molecular-kinetic-theory.html?mode=brown) · [分子力与势能](models/molecular-kinetic-theory.html?mode=force) |
| 热学 | [理想气体的状态变化](models/ideal-gas.html) | [等温变化](models/ideal-gas.html?mode=isothermal) · [等压变化](models/ideal-gas.html?mode=isobaric) · [等容变化](models/ideal-gas.html?mode=isochoric) |
| 近代物理 | [玻尔能级图](models/bohr-levels.html) | [发射光子](models/bohr-levels.html?mode=emit) · [吸收与电离](models/bohr-levels.html?mode=absorb) · [谱线计数](models/bohr-levels.html?mode=series) |
| 近代物理 | [光电效应](models/photoelectric-effect.html) | [光电管](models/photoelectric-effect.html?mode=tube) · [伏安特性](models/photoelectric-effect.html?mode=voltage) · [能量与频率](models/photoelectric-effect.html?mode=energy) |
| 近代物理 | [黑体辐射与能量量子化](models/blackbody-radiation.html) | [小孔黑体](models/blackbody-radiation.html?mode=cavity) · [温度与光谱](models/blackbody-radiation.html?mode=spectra) · [能量子](models/blackbody-radiation.html?mode=quantum) |
| 近代物理 | [放射性元素的衰变](models/radioactive-decay.html) | [衰变过程](models/radioactive-decay.html?mode=decay) · [半衰期](models/radioactive-decay.html?mode=half) · [射线偏转](models/radioactive-decay.html?mode=rays) |
| 近代物理 | [核裂变与核聚变](models/nuclear-fission-fusion.html) | [重核裂变](models/nuclear-fission-fusion.html?mode=fission) · [轻核聚变](models/nuclear-fission-fusion.html?mode=fusion) · [比结合能](models/nuclear-fission-fusion.html?mode=binding) |
| 力学 | [竖直圆周运动](models/vertical-circle.html) | [轻绳](models/vertical-circle.html?mode=string) · [轻杆](models/vertical-circle.html?mode=rod) · [同速对照](models/vertical-circle.html?mode=compare) |
| 力学 | [弹簧振子的简谐运动](models/spring-oscillator.html) | [水平面](models/spring-oscillator.html?mode=horizontal) · [竖直方向](models/spring-oscillator.html?mode=vertical) · [光滑斜面](models/spring-oscillator.html?mode=incline) |
| 力学 | [轻杆双球与速度关联](models/linked-balls.html) | [匀转投影](models/linked-balls.html?mode=uniform) · [小角度摆动](models/linked-balls.html?mode=small) · [大角度摆动](models/linked-balls.html?mode=large) |

### 变压器与远距离输电

从[交流发电机](models/generator.html)出发，观察变压器如何改变电压，再比较相同送端功率下的线路损耗。

| 板块 | 页面 | 可直达的实验模式 |
| --- | --- | --- |
| 电磁学 | [变压器](models/transformer.html) | [理想变压](models/transformer.html?mode=ratio) · [并联负载](models/transformer.html?mode=load) · [原边串阻](models/transformer.html?mode=series) · [双副线圈](models/transformer.html?mode=multiple) |
| 电磁学 | [远距离输电](models/power-transmission.html) | [升压输电](models/power-transmission.html?mode=power) · [用户增减](models/power-transmission.html?mode=load) · [线路调压](models/power-transmission.html?mode=line) · [用户端反推](models/power-transmission.html?mode=demand) |

两页均提供实物图、电路图、变化曲线、交流波形和动态电路分析。“固定参照”可对照多次调参，“课堂实验记录”可重现实验或导出 CSV。记录只在当前页面保留，切换网页或刷新前请先导出。

### 电学实验与基础测量

| 板块 | 页面 | 可直达的实验模式 |
| --- | --- | --- |
| 电磁学 | [测电源电动势和内阻](models/emf-internal-resistance.html) | [伏安法测量](models/emf-internal-resistance.html?mode=measure) · [甲乙图线](models/emf-internal-resistance.html?mode=lines) · [误差与修正](models/emf-internal-resistance.html?mode=error) |
| 电磁学 | [测电阻和电阻率](models/resistance-resistivity.html) | [伏安法测阻](models/resistance-resistivity.html?mode=ohm) · [分压与限流](models/resistance-resistivity.html?mode=rheo) · [测电阻率](models/resistance-resistivity.html?mode=rho) |
| 力学 | [螺旋测微器与游标卡尺](models/precision-measurement.html) | [螺旋测微器](models/precision-measurement.html?mode=micro) · [游标卡尺](models/precision-measurement.html?mode=caliper) · [读数训练](models/precision-measurement.html?mode=practice) |

在「测电阻率」中选择「打开量具」，用螺旋测微器记录直径，再用游标卡尺记录长度。选择「代入电阻率」即可带着读数和原电路设置返回。也可从力学板块直接打开量具。直径按毫米、长度按厘米传递，计算时统一换算成米。

### 模型导航

模型页顶部的 summer物理 标志可返回首页。选择「返回力学」或「返回电磁学」等板块链接，会直接打开对应分类的模型列表。

## 新模型验收流程

新模型先作为独立文件验收，**通过后才加入网站**：

1. 先在 `physics-anim/` 生成独立模型并测试。
2. 用户验收通过前，不加入首页模型库、导航、页脚或 `models/`。
3. 通过后复制到 `models/`，补 `← summer物理` 返回入口，生成预览图并更新首页卡片。
4. 同步更新独立模型、站内模型页和预览图，避免版本分叉。

## 修改模型时

每个模型都有独立版本与站内版本，修改时必须同步，不能只改其中一个。

### 单摆

1. 独立模型：`../physics-anim/单摆-可操控模型.html`
2. 站内模型页：`models/pendulum.html`（保留顶部的 `← summer物理` 返回链接）
3. 首页预览图：`assets/pendulum-preview.png`（重新截取最新界面）
4. 如果功能或文案变化，同步更新 `index.html` 中的模型卡片说明

### 天体轨道

1. 独立模型：`../physics-anim/天体轨道-开普勒模型.html`
2. 站内模型页：`models/orbit.html`（保留顶部的 `← summer物理` 返回链接）
3. 首页预览图：`assets/orbit-preview.png`（重新截取最新界面）
4. 如果功能或文案变化，同步更新 `index.html` 中的天体轨道卡片

### 静电场

1. 拖动空白区域旋转三维视角，滚轮或双指缩放。正视图显示 xOy 中心截面。切换视图时保留金球位置和场源参数。
2. 站内模型页：`models/electrostatics.html`（保留顶部的 `← summer物理` 返回链接）
3. 首页预览图：`assets/electrostatics-preview.webp`（重新截取最新界面）
4. 金球与探针都位于 xOy 截面。移动鼠标或轻触可测量场强和电势，方向键移动金球，Shift 加方向键旋转视角。圆形极板用同轴圆盘电势叠加近似求解。点击“方向演示”可观察箭头沿电场线移动，暂停可观察箭头所在处的场强方向。
5. 两点电荷的等势面按合电势绘制。移动探针可预览试探电荷移到该处的受力，金球处的场强和力单独显示。试探电荷大小可在 0.5 至 5 nC 间调节，箭头及色条采用非线性刻度。

### 动量守恒

1. 独立模型：`../physics-anim/动量守恒-两球碰撞.html`
2. 站内模型页：`models/collision.html`（保留顶部的 `← summer物理` 返回链接）
3. 首页预览图：`assets/collision-preview.png`（重新截取最新界面）
4. 如果功能或文案变化，同步更新 `index.html` 中的动量守恒卡片

### 木块斜面

1. 独立模型：`../木块斜面模型.html`
2. 站内模型页：`models/incline.html`（单文件，保留顶部的 `← summer物理` 返回链接）
3. 首页预览图：`assets/incline-preview.png`（重新截取最新界面）
4. 如果功能或文案变化，同步更新 `index.html` 中的木块斜面卡片

### 共点力

1. 站内模型页：`models/concurrent-forces.html`
2. 首页预览图：`assets/concurrent-forces-preview.webp`（同时保留 PNG 源图）
3. 首页模型卡片与页脚导航中的“共点力”
4. 活结与死结共用角度、质量和力矢量开关，修改时需同时验证两种模型。

### 连接体

1. 站内模型页：`models/connected-bodies.html`
2. 首页预览图：`assets/connected-bodies-preview.webp`（同时保留 PNG 源图）
3. 首页模型卡片与页脚导航中的“连接体”
4. 保持不可伸长绳约束：两物块位移大小相同，速度与加速度大小始终一致。

### 单杆运动

1. 独立模型：`../../../outputs/powered-single-rod-lab/index.html`
2. 站内模型页：`models/single-rod.html`（保留顶部返回首页入口）
3. 首页预览图：`assets/single-rod-preview.webp`
4. 首页模型卡片与页脚导航中的“单杆运动”
5. 模型包含无电源阻尼与电源驱动两种模式，切换按钮位于实验参数上方。
6. 单杆运动系列另有三种电容情形：`capacitor-rod-initial-velocity.html`、`charged-capacitor-rod.html`、`constant-force-capacitor-rod.html`，通过模型切换区和首页单杆卡片进入。

### 双杆运动

1. 站内模型页：`models/double-rod.html`
2. 四个模式通过 `?mode=equal`、`?mode=unequal`、`?mode=smooth-force`、`?mode=rough-force` 直达。
3. 首页预览图：`assets/double-rod-preview.webp`
4. 有摩擦模式的讲义图示：`assets/rough-double-rod-reference.png`

### 动态圆与磁聚焦

1. 站内模型页：`models/dynamic-circle.html`
2. 五个模式通过 `?mode=translate`、`?mode=rotate`、`?mode=scale`、`?mode=focus`、`?mode=diverge` 直达。
3. 首页预览图：`assets/dynamic-circle-preview.webp`
4. 旋转圆与磁聚焦模式分别包含一道例题；磁场边界固定，轨迹半径按 `r=mv/(qB)` 更新。

### 质谱仪与回旋加速器

1. 站内模型页：`models/particle-devices.html`
2. 质谱仪通过 `?mode=mass`、回旋加速器通过 `?mode=cyclotron` 直达。
3. 首页预览图：`assets/particle-devices-preview.webp`
4. 质谱仪包含加速、速度选择、磁偏转分离和电荷正负切换；回旋加速器采用三维 D 形盒、交流电源及可旋转视角。

### 配速法与摆线

1. 站内模型页：`models/cycloid.html`
2. 四种模式通过 `?mode=bg`、`?mode=be`、`?mode=beg`、`?mode=bgv` 直达。
3. 首页预览图：`assets/cycloid-preview.webp`
4. 模型包含三维复合场轨迹、速度配分、恒力合成、图表、模型读数与分步推导。

### 交流发电机

1. 站内模型页为 `models/generator.html`，嵌入时可使用 `?embed=1`。
2. 首页预览图为 `assets/generator-preview.webp`。
3. 可拖动线圈或波形定位转角，切换三维视图和轴视图，观察中性面和峰值位置。
4. 在固定 1 秒或单周期视图中调节磁感应强度、匝数、面积、转动频率和内外电阻，对照磁通量、感应电动势、电流与负载电压。

### 电流的磁场——右手螺旋定则的应用

1. 独立模型：`../physics-anim/电流的磁场-三维三视图.html`
2. 站内模型页：`models/current-magnetic-field.html`（保留顶部“← 返回电磁学板块”与“summer物理 首页”入口）
3. 首页预览图：`assets/current-magnetic-field-preview.webp`（通电螺线管界面）
4. 三幅图通过 `#fig=1`（直导线）、`#fig=2`（通电螺线管）、`#fig=3`（环形电流）直达。
5. 共享一套三维相机 + 正/俯/侧三视图引擎，可切斜视/正视/俯视/侧视、旋转缩放、暂停与调速。

### 左手定则与右手定则

1. 独立模型：`../physics-anim/左手定则与右手定则-三维三视图.html`
2. 站内模型页：`models/left-right-hand-rules.html`（保留顶部“← 返回电磁学板块”与“summer物理 首页”入口）
3. 首页预览图：`assets/left-right-hand-rules-preview.webp`（安培力界面）
4. 四幅图通过 `#fig=1`（安培力）、`#fig=2`（洛伦兹力）、`#fig=3`（动生电动势）、`#fig=4`（感生电动势）直达；`#mode=2` 可直达反向情形。
5. 可切换电流方向、电荷正负、运动方向、原磁场变化方向；匀强磁场区域用虚线框与等间距磁感线表示，力矢量统一为红色。

### 平抛与斜抛

1. 站内模型页：`models/projectile.html`
2. 两种模式通过 `?mode=flat`（平抛）、`?mode=oblique`（斜抛）直达。
3. 首页预览图：`assets/projectile-preview.webp`
4. 三维空间中的运动平面、地面投影与等时点；可切换立体/正视/俯视，拖动旋转、滚轮缩放。拖动小球可沿轨迹定位运动时刻。平抛调节抛出高度时，塔底位置与塔身屏幕宽度固定，只改变柱子高度；平抛调节初速度时抛出位置固定、轨迹跨度随初速度变化；斜抛调节初速度时抛出点固定、抛物线随初速度明显伸缩。
5. 平抛可调初速度 `v₀`、抛出高度 `h`；斜抛可调 `v₀`、抛射角 `θ`。支持滑块和数字输入；重力加速度取 9.8 m/s²，忽略空气阻力。两种运动均以抛出点为坐标原点、竖直向上为正：平抛 `y = −½gt²`、`v_y = −gt`，落地时 `y = −h`；读数中的 `y` 为竖直位移。
6. 实时显示 `x、y、vₓ、v_y、v、α` 与总时间、射程、最大高度；含可展开的轨迹方程/等时规律，以及平抛/斜抛运动公式。
7. 共用公式区含位移之比 `tanβ = Δy/x`、速度之比 `tanα = v_y/v_x`，以及 `tanα = 2tanβ − tanθ`；平抛（θ=0）时 `tanα = 2tanβ`，且 `|Δy|/x = gt/(2v₀)`、`|v_y|/v_x = gt/v₀`，相邻等时段竖直位移之比为 1∶3∶5∶…。

### 振动与波

1. 站内模型页：`models/waves.html`
2. 三种模式通过 `?mode=single`、`?mode=wave`、`?mode=sum` 直达。
3. 首页预览图：`assets/waves-preview.webp`
4. 模型包含三维弹簧振子、绳波传播、波的叠加、振动/波动图像与公式推导。

### 光的干涉与衍射

1. 站内模型页：`models/optics.html`
2. 五种模式通过 `?mode=double`、`?mode=wedge`、`?mode=newton`、`?mode=single`、`?mode=circle` 直达。
3. 首页预览图：`assets/optics-preview.webp`
4. 模型包含三维光学装置、光路原理、图样探针、光强曲线、波长测量与公式推导。

### 光的折射、反射与全反射

1. 独立模型：`../physics-anim/光的折射反射与全反射-交互模型.html`
2. 站内模型页：`models/geometric-optics.html`
3. 三种模式通过 `?mode=refraction`、`?mode=reflection`、`?mode=total` 直达。
4. 首页预览图：`assets/geometric-optics-preview.webp`
5. 模型包含折射/反射/全反射动态光路、正视与立体视角、介质折射率、临界角、光速与波长、波前演示和公式区。

修改后检查：独立模型可操作、站内模型可操作、首页链接可达、Console 无错误。
