## 一、核心结论
在 URP 中，多相机叠加不再使用内置管线的 Clear Flags: Depth only，而是采用 Base Camera + Overlay Camera + Stack 列表的架构来实现。

## 二、为什么要这么改
### 1. 内置管线的逻辑与痛点
内置管线做法：主相机正常渲染；UI 相机设置更高的 Depth，Clear Flags 设为 Depth only，只清深度不清颜色，再画 UI 叠上去。  
痛点：渲染顺序依赖 Depth 数值和每台相机的 Clear Flags 配合，容易配错；各相机各自清屏容易浪费性能；后处理和抗锯齿难以统一管理。
### 2. URP 的设计思路
URP 引入 Render Type 明确分工：  
Base Camera 负责基础画面，处理环境清除、天空盒/背景色、主后处理流程。  
Overlay Camera 不负责清除整个屏幕颜色，只负责把指定内容叠加绘制到 Base 相机的渲染结果上。  
用 Stack 列表明确谁叠在谁上面，顺序完全可控，不再依赖模糊的 Depth 优先级和 Clear Flags 组合。  
性能更优：在统一渲染流程内管理，避免多台 Base 相机重复清屏和重复渲染。
## 三、实现步骤
### 1. 主相机设置
选中 Main Camera。  
Render Type 设为 Base。  
Culling Mask 勾选场景物体所在层（如 Default、Water 等），一般不要包含 UI 层，避免重复渲染。

### 2. UI 相机设置
选中 UICamera。  
Render Type 设为 Overlay。  
Culling Mask 只勾选 UI 层。  
它不再自己决定覆盖顺序，也不靠 Priority 抢占位置。

### 3. 挂入堆栈
回到 Main Camera。  
找到 Stack 折叠栏（Rendering 下方）。  
点击 +，把 UICamera 拖进去，显示为 UICamera (Overlay)。  
列表顺序即渲染叠加顺序：越靠下的越后画、越在上层。

### 4. Canvas 对应设置
Canvas 的 Render Mode 改为 Screen Space - Camera。  
Render Camera 指定为 UICamera，不要指定 Main Camera。  
如果不需要 3D 物体穿插遮挡 UI，可直接用 Screen Space - Overlay，无需相机堆栈。

## 四、常见坑与原理
1. Overlay 相机不挂进 Stack 就完全不渲染。  
    原因：Overlay 相机自身不启动渲染循环，必须由 Base 相机带动。
    
2. 如果 UICamera 仍是 Base。  
    两台 Base 相机会按 Priority 各自清屏渲染，高 Priority 会直接盖住低 Priority，导致主场景物体消失。
    
3. Culling Mask 划分要清楚。  
    主相机别勾 UI，UI 相机只勾 UI，否则可能重复渲染或浪费性能。
    
4. Clear Depth 选项。  
    Overlay 相机默认勾选 Clear Depth，作用是清掉深度，让叠加 UI 始终画在上层。若需要 3D 物体遮挡 UI，再取消勾选。
    
5. Stack 列表顺序决定叠放，不靠 Priority。  
    改为 Overlay 后，之前 UI 相机 Priority 高于主相机导致遮挡的问题自动消失，因为 Overlay 不会清颜色，只叠加。