# 📘 CPPRush 项目介绍

::: tip
👉 CPPRush 归属于 [As2zk](https://github.com/As2zk) 名下的 [cppticket](https://github.com/cppticket)，旨在帮助用户更高效地购买到心仪的票务。

🔗 项目地址：[As2zk/CPPRush](https://github.com/As2zk/CPPRush)

CPPRush 当前为闭源软件，仅公开发布[发行版](https://github.com/As2zk/CPPRush/releases)，不公开提供源代码。
:::


## 同类项目

- 小芒平台脚本（抢 CP，作者本人）：[XM_Ticket](https://github.com/cppticket/XM_Ticket)
- 奇谷米脚本（抢 CP，作者本人）：[qigumi-ticket](https://github.com/cppticket/qigumi-ticket)
- B站脚本：[BiliRush](https://github.com/As2zk/BiliRush)

CPPRush、XM_Ticket、qigumi-ticket 和 BiliRush 均已统一接入云控与数据上报功能，并共同适用 cppticket 的[用户协议](/privacy/eula)、[隐私政策](/privacy/policy)、[隐私与安全规范](/useguide/privacy-security)及[注意事项](/other/warning)。请在下载、安装或使用任一项目之前阅读相关条款。

## 🔍 项目背景

CPPRush是一款专为AllCPP票务平台设计的抢票工具，旨在帮助用户更高效地购买到心仪的票务。在票务资源紧张的情况下，手动抢票往往面临系统拥堵、页面加载缓慢、抢票时间紧迫等问题，CPPRush通过自动化技术解决这些痛点。

## ✨ 主要功能

CPPRush提供以下主要功能：

| 功能 | 描述 |
|------|------|
| **账号管理** | 支持登录AllCPP账号，管理登录状态和cookie信息 |
| **抢票配置** | 可配置票种信息、购买人信息和抢票策略 |
| **自动抢票** | 支持定时抢票、高频率请求和自动重试 |
| **订单查询** | 查看已抢到的票务订单 |
| **支付管理** | 生成支付二维码，完成订单支付 |
| **消息通知** | 支持Server酱和PushPlus消息推送，及时获取抢票结果 |

## 🛠️ 技术特点

- **⏱️ 时间同步**：通过NTP服务器同步时间，确保抢票时机精准
- **🤖 自动化操作**：自动完成登录、选票、下单等流程
- **⚙️ 灵活配置**：可自定义抢票频率、模式和尝试次数
- **云控与数据上报**：程序会接收云端控制信息并向服务端上报数据，使用前请阅读[隐私政策](/privacy/policy)

## 🎯 适用场景

CPPRush适用于以下场景：

- 热门活动票务抢购
- 限量票种快速购买
- 开售即抢的稀缺票务
- 需要同时抢多张票的团体购票

---

## 📝 使用须知

CPPRush是一个辅助工具，使用时请遵守以下原则：

- ✅ 遵守AllCPP平台的用户协议和规则
- ✅ 合理使用，不要过于频繁请求以免影响服务器
- ✅ 仅用于个人正常购票，不得用于商业牟利
- ✅ 使用前请详细阅读使用文档和用户协议

<div class="features">
  <div class="feature">
    <h3>💡 智能抢票</h3>
    <p>智能识别票种信息，自动化完成抢票流程</p>
  </div>
  <div class="feature">
    <h3>🔔 实时通知</h3>
    <p>多种消息推送方式，第一时间获知抢票结果</p>
  </div>
  <div class="feature">
    <h3>📊 数据分析</h3>
    <p>记录抢票过程数据，助您分析最佳抢票策略</p>
  </div>
</div>

<style scoped>
.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(240px, 100%), 1fr));
  gap: 16px;
  margin: 2rem 0;
}

.feature {
  padding: 20px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 8px;
}

.feature h3 {
  margin: 0 0 12px;
  font-size: 16px;
}

.feature p {
  margin: 0;
  color: var(--vp-c-text-2);
}
</style>
