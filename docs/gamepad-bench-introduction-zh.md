# Gamepad Bench：无需安装软件的在线手柄测试工具

手柄出现摇杆漂移、按键失灵或扳机键行程异常时，不一定要立刻拆机或更换设备。先用浏览器读取手柄当前输出，往往就能判断问题是否稳定存在，以及它更可能来自手柄、连接方式还是游戏设置。

[Gamepad Bench](https://gamepadbench.com/) 是一个免费的在线手柄测试工具。连接手柄后，用户可以直接在网页中查看摇杆、按键、扳机键、死区和输入更新情况，无需安装客户端，也不需要注册账号。

![Gamepad Bench 在线手柄测试界面](../assets/gamepad-bench-hero.png)

## Gamepad Bench 能检查什么？

### 1. 摇杆漂移

摇杆漂移通常表现为：手没有碰摇杆，游戏角色或镜头却仍在缓慢移动。打开 [Stick Drift Test](https://gamepadbench.com/stick-drift-test)，保持左右摇杆静止几秒，就能观察它们是否持续偏离中心、偏移方向是否固定，以及松手后能否稳定回中。

一次轻微偏移并不能自动证明手柄已经损坏。不同手柄、浏览器和连接模式可能产生少量静止噪声。更有参考价值的做法，是在相同条件下重复测试，并比较 USB 与蓝牙连接的结果。

### 2. 死区范围

死区用于忽略摇杆中心附近的小幅输入。死区太小，轻微噪声可能触发移动；死区太大，又会影响细微操作。

[Controller Deadzone Test](https://gamepadbench.com/controller-deadzone-test) 可以直观比较摇杆静止位置与死区阈值。测试结果适合帮助你寻找能够覆盖静止噪声的起始值，再回到游戏中根据实际手感微调，而不是把某个固定数值当成所有手柄都适用的答案。

### 3. 按键和扳机键

在 [Gamepad Tester](https://gamepadbench.com/) 主界面中，可以逐个按下方向键、肩键、摇杆按键和功能键，确认浏览器是否能识别按下与释放。对于支持模拟输入的扳机键，还可以缓慢按压，检查数值是否连续变化、能否接近完整行程。

如果某个按键完全没有响应，建议先更换 USB 端口或数据线，再关闭 Steam Input、映射工具和可能占用手柄的游戏，然后重新测试。

### 4. 浏览器观测到的输入更新率

[Controller Polling Rate Test](https://gamepadbench.com/controller-polling-rate-test) 会估算浏览器接收到手柄状态更新的频率。它适合在同一台电脑上比较不同连接方式、端口或设置，但它不是 USB 硬件轮询率测试，也不等同于游戏中的端到端输入延迟。

因此，比较结果时应保持浏览器、设备和测试方法一致，并把数值当作浏览器环境下的参考，而不是硬件性能认证。

## 如何使用 Gamepad Bench？

1. 使用桌面版 Chrome 或 Edge 打开 [gamepadbench.com](https://gamepadbench.com/)。
2. 通过支持数据传输的 USB 线或蓝牙连接一个手柄。
3. 保持页面处于当前窗口，并按下任意手柄按键，让浏览器识别设备。
4. 先让左右摇杆静止数秒，再分别推向各个方向并松手。
5. 逐个测试按键与扳机键，观察是否存在不响应、连按或行程不完整。
6. 如需比较连接差异，每次只改变一个条件，例如数据线、USB 端口或蓝牙模式。

![Gamepad Bench 实时输入诊断](../assets/live-diagnostics.png)

## Xbox、PS5 和其他手柄能用吗？

Gamepad Bench 基于浏览器的 [Gamepad API](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API) 读取输入。Xbox、DualSense、Switch Pro 和部分通用手柄都有可能使用，但具体的按键映射、震动和连接表现取决于手柄型号、操作系统、浏览器以及 USB 或蓝牙模式。

针对常见设备，可以直接使用以下页面：

- [Xbox Controller Test](https://gamepadbench.com/xbox-controller-test)：检查 Xbox 手柄的按键、扳机键、摇杆和震动支持。
- [PS5 Controller Drift Test](https://gamepadbench.com/ps5-controller-drift-test)：检查 DualSense 摇杆回中和输入状态。

如果网页没有识别到手柄，可以尝试升级浏览器、重新连接设备、只保留一个手柄，或关闭可能截获输入的游戏平台和映射程序。

## 测试结果应该怎样理解？

Gamepad Bench 是诊断工具，不会自动修复漂移、修改固件或校准手柄。比较测试结果时，建议关注以下几点：

- 静止偏移是否持续出现，而不是偶发一次。
- 问题是否只出现在某种连接方式、端口或浏览器中。
- 按键是否能稳定完成“按下—释放”，而不只是亮起一次。
- 扳机键数值是否连续变化，是否存在明显跳变或无法回零。
- 改变游戏死区后，实际操作问题是否仍然存在。

网页测试可以帮助缩小问题范围，但最终是否维修或退换，还应结合游戏内表现、设备保修状态和厂商的官方诊断方法决定。

## 隐私与数据处理

手柄轴、按键和时间戳会在本地浏览器中处理，Gamepad Bench 不上传原始手柄输入。网站不要求账号或付款。更详细的说明可以查看 [Gamepad Bench Privacy](https://gamepadbench.com/privacy)。

## 开始测试

如果你正在排查摇杆漂移、按键失灵、死区或连接差异，可以直接打开 [Gamepad Bench 在线手柄测试工具](https://gamepadbench.com/) 开始检查。

如果发现某款手柄映射不正确，也可以提交 [兼容性或问题报告](https://github.com/windyund/gamepad-bench/issues/new/choose)，并附上手柄型号、操作系统、浏览器版本和连接方式。
