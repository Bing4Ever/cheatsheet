# 🚀 Finnhub 使用示例

下面展示如何使用 `FINNHUB_API_KEY` 调用 Finnhub API。

---

## Python 示例
```python
import requests

api_key = "你的_Finnhub_API_KEY"
url = f"https://finnhub.io/api/v1/quote?symbol=AAPL&token={api_key}"

response = requests.get(url)
print(response.json())
```

### 结果示例
```json
{
  "c": 177.64,  # 当前价格 (current)
  "h": 179.23,  # 当日最高价 (high)
  "l": 176.12,  # 当日最低价 (low)
  "o": 177.00,  # 开盘价 (open)
  "pc": 176.89  # 前一日收盘价 (previous close)
}
```

---

## Curl 示例
```bash
curl -X GET "https://finnhub.io/api/v1/quote?symbol=AAPL&token=你的_Finnhub_API_KEY"
```

---

## ⚠️ 注意
- 免费版有调用频率限制，每分钟 60 次。  
- 过度调用会返回 `429 Too Many Requests` 错误。  
