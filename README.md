# 项目状态说明 / Development Status Notice

**日期 / Date: 2026-12-17**

---

## 中文

**本项目暂时停止开发。**

原因：12.1.7 对 GUID 中的服务器/位面信息进行了混淆，插件赖以工作的位面（分片）检测已无法实现，跨玩家对齐计时与位面显示等核心功能随之失效。同时，12.2 第三赛季测试服提案将战争物资箱的征服点收益限制为每角色每天一次，箱子的重复刷取价值大幅下降。在核心玩法与数据基础同时萎缩的情况下，继续开发的性价比存疑。

插件当前版本（含 PR #8）仍可正常使用空投检测提醒、刷新倒计时与落点轨迹预测等不依赖位面数据的功能，位面相关功能已停用。是否恢复开发将视后续版本变化与社区需求再定。

## English

**Development of this project is on hold.**

Reason: Patch 12.1.7 obfuscated the server/shard information inside GUIDs, which makes the layer (phase) detection this addon was built on impossible. Core features such as cross-player timer alignment and the phase column no longer work. In addition, the 12.2 Season 3 PTR proposal restricts War Supply Crate Conquest to once per character per day, sharply reducing the value of repeated crate farming. With both the core gameplay and its data foundation shrinking, further investment is hard to justify.

The current release (including PR #8) still works fine for features that do not rely on phase data — airdrop detection alerts, refresh countdowns and drop trajectory prediction. Phase-related features have been disabled. Whether development resumes depends on future game changes and community demand.
