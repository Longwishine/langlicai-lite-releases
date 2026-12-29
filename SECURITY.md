# 安全与校验说明 (Security & Integrity)

## 1. 零后端隐私承诺
- **浪理财 Lite** 为纯本地客户端应用，不包含任何自建业务服务器。
- 用户的交易流水、持仓数量、成本、盈亏与自选股列表全部存储在设备本地 SQLite 数据库中，绝不上传至任何开发方或第三方服务器。
- 行情、快讯、汇率查询仅向公开金融数据源发送标准证券代码。

## 2. 安装包与 `.llpatch` 签名校验
所有通过本仓库发布的正式 APK 与 `.llpatch` 增量补丁均在 GitHub Actions 隔离环境中由原始签名私钥签发：

- **包名**：`com.langlicai.portfolio`
- **签名证书 SHA-256 指纹**：
  ```text
  59a8e3392f4d86337f4433a0b83cc9ca29ce87dfc37a0f851cc383f074957a58
  ```
- 客户端内置更新器在合成新包时，会严格执行三道端侧校验：
  1. 校验 `.llpatch` 签名证书指纹；
  2. 校验当前基准 APK 与补丁头版本及包名匹配；
  3. 合成后逐字节核对目标 APK 的 SHA-256 哈希，不匹配立即中止安装。

## 3. 安全问题反馈
如发现异常更新包、签名不匹配或安全隐患，请通过 [GitHub Issues](https://github.com/Longwishine/langlicai-lite-releases/issues/new/choose) 提交反馈。
