# AirSIM MU300 社区源码归档

本仓库保存先前公开的 AirSIM MU300 网关源码及 Git 历史，供按原许可证继续研究、非商业使用和维护。来源为 hanxi-p/f50-airsim-gateway；原 kai-wu-cortex/airsim-mu300 地址在本次检查时返回 404，无法仅据此判断删除、转为私有或迁移的原因。

原作者和版权归属见 LICENSE、NOTICE、THIRD_PARTY_NOTICES.md、licenses/ 以及原始提交。原项目采用 PolyForm Noncommercial 1.0.0，第三方组件保留各自许可。商业用途按相应许可证另行处理。本归档是社区维护副本。

## 保存范围

- 已保留来源 Fork 的全部 6 个分支及 7 个版本标签，原始提交未重写。
- 另保存 preserved/r21-32c3cd1 标签，指向 F50 本地已校验发布源码对应的 32c3cd1b6ab5ebcfd8f4c8deeb53b8c0456907c5。它与来源 Fork 现有 v0.1.0-r21 标签不同，因此单独标注。
- AirSIM 客户端及 Relay 的源码 Fork 位于 https://github.com/hanxi-p/AirSIM 。
- F50 已验证部署、构建步骤和社区修改位于 https://github.com/hanxi-p/f50-airsim 。
- Git 标签保存源码版本。旧 GitHub Releases 的附件和原下载端点可用性应另行核对。

## 复现条件

本地维护档案包含参考内核、固定 Git 源码归档、工具链版本、模块构建日志、两个 Module.symvers、24 个音频模块和发布包签名清单。输入仍需与目标设备实际配置和 ABI 核对。

DSP 固件具有独立的来源和许可边界，不能由本仓库的源码许可证推断其分发许可。设备配对数据、推送凭据、用户备份和厂商固件不随本归档公开。

普通用户可以继续安装并使用 App Store 正式版 iOS 客户端，无需自行签名。只有修改或自行构建 iOS 客户端时，才需要相应开发者签名、Bundle ID 和扩展配置。锁屏来电的 APNs 授权和推送服务是独立依赖，需按实际部署验证。

原 README 和安装器保留历史说明。执行前检查下载 URL 是否仍可访问、文件哈希和许可证是否完整，避免把失效的旧发布链接当作现成安装包。
