# Architecture
在 CyberArk 平台上绝对不可以直接部署、托管或运行用户的业务代码
- CyberArk的核心是一个Vault
- Solution: 在CPM上部署 Custom Plugins
  - 将executable部署在CPM制定的插件bin目录里，由CPM来调用执行(e.g. 改密逻辑)
- Solution for web portal without API：在PSM上部署Custom Connection Components
  - 用Autolt script写一段自动化点击代填代码，部署在PSM上

## Central Policy Manager (CPM)

## Terminal Plugin Controller (TPC)
The terminal agent framework
- based on State Machine
- 声明式: `Prompts.ini`, `Process.ini`
- 依赖terminal session
  - 遇到需要reboot的改密：`ExpectDisconnect` + 设置`PostChangeDelay`（如300秒）+ `Verify`
## Privileged Session Manager (PSM)
the bastion
- 本质上是一个被高度锁定的 Windows Server
- 内置了AutoIt runtime


# Pricing Opacity
