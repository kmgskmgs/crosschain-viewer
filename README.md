# CrossChain Viewer

纯前端单页跨链与闪兑交易核查工具（零后端、零第三方前端 CDN 依赖）。

## 功能特点

- **自动识别输入**：粘贴 64 位波场交易哈希、`0x` 66 位 EVM 交易哈希、TRON/EVM 钱包地址或 Bridgers 订单号即可自动匹配查询流程。
- **波场出桥与同链闪兑双向核验**：完整支持 Bridgers 合约 `swap`（TRC20 转出）、`swapEth`（原生 TRX 转出）、`withdraw`（TRC20 到账）、`withdrawETH`（原生 TRX 到账）及内嵌 `Swap`/`SwapEth` 事件解码；自动联动 Bridgers 公开文档接口匹配 `orderId` 与 `toHash`，当公开接口因随机设备号 `equipmentNo` 未命中时，自动通过波场公开节点完成双端链上配对与一键站内钻取。
- **EVM 跨链解析**：支持 Ethereum / BSC / Base / Arbitrum / Polygon / Optimism 六条主流 EVM 链的 Bridgers `swap` / `swapEth` 参数与 `Swap` / `SwapEth` 事件日志解码；目标地址为波场时同步自动联查波场链上到账交易。
- **零后端隐私边界**：所有请求均由用户当前浏览器直接发起，不经过任何自建中转服务器，不落盘、不记录查询历史；支持 `?q=<哈希或地址>` 链接直达、一键导出 UTF-8 BOM CSV 与 JSON。
