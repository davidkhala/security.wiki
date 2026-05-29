# Architecture
在 CyberArk 平台上绝对不可以直接部署、托管或运行用户的业务代码
- CyberArk的核心是一个Vault
- Solution: 在CPM上部署 Custom Plugins
  - 将executable部署在CPM制定的插件bin目录里，由CPM来调用执行(e.g. 改密逻辑)
- Solution for web portal without API：在PSM上部署Custom Connection Components
  - 用Autolt script写一段自动化点击代填代码，部署在PSM上
- 它的核心架构是 2000s 的“规则引擎 + 配置驱动”模型，XML 是它的基础语言 (Platform XML)。
  - 一个Platform就是一种系统的 Password Rotation Template
# PVWA
CyberArk 的 Web 界面

Bulk Rotation 的触发方式 在PVWA UI 
1. 在 Accounts 页面，勾选多个账号
2. 点击 Change，CPM 会把这些账号加入队列并发执行。

## Central Policy Manager (CPM)

## Terminal Plugin Controller (TPC)
The terminal agent framework
- based on State Machine
- 是一个`TPC.exe` 位于CPM服务器的bin目录下
  - 像Custom Plugins，只不过TPC.exe 是官方标准binary
- 声明式: `Prompts.ini`, `Process.ini`
- 依赖terminal session
  - 遇到需要reboot的改密：`ExpectDisconnect` + 设置`PostChangeDelay`（如300秒）+ `Verify`

### How to Configure
Step 1：上传State‑machine scripts到 CyberArk 密码库
1. 登录 CyberArk PVWA 网页端。
2. 进入 Administration（管理）-> Platform Management（平台管理）。
3. 随便找一个现有的基于 TPC 的平台（比如 Cisco via SSH），点击 Duplicate（克隆），起个新名字叫 My-GeekFirewall-Platform。
4. 在页面上方找到 Import/Export，或者通过 CPM 服务器的存储库，把你的 GeekFirewallProcess.ini 和 GeekFirewallPrompts.ini 上传进去。

Step 2：在策略里指定调用 TPC
1. 编辑你刚刚克隆出来的 My-GeekFirewall-Platform。
2. 展开左侧树状菜单：Automatic Password Management -> Additional Policy Settings。
3. 在这里你会看到两个关键的控制参数：
  - SupportedEngine：确保填的是 TPC（这告诉 CPM：请调用最新的 TPC 引擎，而不是旧的 PMR 引擎）。
  - DllName：填入调用该引擎的连接器组件名。
4. 修改平台属性里的文件名参数，将流程和提示符指向你刚刚上传的 GeekFirewallProcess 和 GeekFirewallPrompts。

Step 3：绑定账号，测试效果
1. 去 Accounts（账号）页面，添加你那台设备的账号。
2. 在 Platform（平台）下拉菜单中，选择你刚刚注册的 My-GeekFirewall-Platform。
3. 点击 Change（立即改密）。此时后面的发生的事情就是： CPM 服务被触发 -> 发现该平台指定了 TPC 引擎 -> CPM 启动 TPC.exe -> TPC.exe 加载你的 GeekFirewallProcess.ini -> 完成改密。

## Privileged Session Manager (PSM)
the bastion
- 本质上是一个被高度锁定的 Windows Server
- 内置了AutoIt runtime


# Pricing Opacity
