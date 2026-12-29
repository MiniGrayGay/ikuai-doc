# iKuai OpenAPI 文档

爱快软路由 v4.0 文档 - v3.x 理论上保持兼容。文档可能存在更新滞后，请以官方最新版本为准。

[English README](README.md)

## 文件说明

- `openapi.json`：完整规格映射，key 为原始 YAML 路径。
- `openapi-catalog.json`：页面中的分类与文件目录。
- `openapi-summary.json`：提取统计信息。
- `openapi_specs/`：按分类拆分后的单份 OpenAPI JSON 文件。

## 统计

- 规格数量：102
- 分类数量：11
- Paths 数量：236
- Schemas 数量：1257

## 说明

所有规格都以 JSON 形式保存，便于 OpenAPI 工具链直接读取。`openapi.json` 保留原始文档路径映射，`openapi_specs/` 则提供每份规格独立的 JSON 文件。
