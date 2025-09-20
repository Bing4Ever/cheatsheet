# 🔑 Finnhub API Key 是什么

`FINNHUB_API_KEY` 是 **Finnhub API 的访问密钥**（API Key），用于调用 [Finnhub](https://finnhub.io/) 提供的金融数据接口。  
Finnhub 是一个金融数据平台，提供 **股票、期权、加密货币、外汇、基金、宏观经济数据** 等实时和历史数据。

---

## 📌 用途
- 调用 Finnhub API 时用于身份验证。  
- 没有 API Key 或 Key 错误时，请求会返回 `401 Unauthorized`。  

---

## 🛠️ 如何获取
1. 注册账号：[https://finnhub.io](https://finnhub.io)  
2. 登录后进入 **API Keys** 页面  
3. 复制你的 API Key（例如 `cd9xxx3adfxxxxxxxxx`）  

---

## ⚠️ 注意事项
- 免费用户有调用频率限制（每分钟 60 次）。  
- 高频请求需要升级到付费计划。  
- 建议将 Key 存储在环境变量中，而不是直接写在代码里：

```powershell
# Windows PowerShell
$env:FINNHUB_API_KEY="你的Key"

# Linux / macOS
export FINNHUB_API_KEY="你的Key"
```
