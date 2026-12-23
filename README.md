# CrossChain Viewer

纯前端单页跨链与闪兑交易核查工具（零后端、零第三方前端 CDN 依赖）。

## 功能特点

- **自动识别输入**：粘贴 64 位波场交易哈希、`0x` 66 位 EVM 交易哈希、TRON/EVM 钱包地址或 Bridgers 订单号即可自动匹配查询流程。
- **波场出桥与同链闪兑双向核验**：自动解码 Bridgers 出桥合约 `swap` 参数（目标链、目标资产、渠道标识 `sourceFlag`、收款地址），并联动 Bridgers 公开文档接口匹配 `orderId` 与 `toHash`；对波场出币或直转 `BridgersSwap` 的交易自动双向匹配同链闪兑另一端。
- **EVM 跨链解析**：支持 Ethereum / BSC / Base / Arbitrum / Polygon / Optimism 六条主流 EVM 链的 Bridgers 合约参数与 `Swap` 事件日志解码。
- **零后端隐私边界**：所有请求均由用户当前浏览器直接发起，不经过任何自建中转服务器，不落盘、不记录查询历史；支持一键导出 UTF-8 BOM CSV 与 JSON。
