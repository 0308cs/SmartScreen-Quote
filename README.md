# SmartScreen Quote

一个可配置的**纱门纱窗内部报价工具**（纯前端），支持：
- 选择**材料系列** → 选择**开合方式** → 输入尺寸/数量/颜色 → 自动计算材料用量与报价；
- 所有选项、材料清单、单价与公式均由 JSON 配置；
- 内置**配置中心（Admin）**：可在浏览器内直接编辑 JSON、导入/导出配置，并测试计算；
- 支持导出 PDF 报价单（jsPDF）。

> 版本：1.0.0 · 更新：2025-11-03

## 快速使用
1. 用浏览器直接打开 `index.html` 即可（推荐 Live Server 方式以便加载 JSON）。
2. 切换到“配置中心”可编辑配置（JSON），点击“验证并应用”后即刻生效。
3. 点击“保存（本地）”会把当前配置写入 `localStorage`，重新打开页面仍然有效。
4. “导出配置”会下载当前 JSON；“导入配置”可加载你或同事提供的 JSON。

## 目录结构
```
/index.html
/assets/styles.css
/assets/app.js
/data/catalog.json   ← 默认配置（可用 Admin 导入/覆盖）
```

## 配置说明
- `series[].code`：系列唯一编号（例如 S14、T77）
- `fields`：渲染在表单上的输入项（number/integer/select）
- `derivedBase`：基础派生量（表达式字符串，使用 `expr-eval` 计算）
- `materialsBase`：基础材料清单（`qty` 为表达式字符串）
- `modes[]`：开合方式；提供 `derivedPatch`、`materialsPatch`、`pricingPatch`
  - `materialsPatch` 的 `op`：
    - `set` 新增/覆盖一条材料；
    - `mul` 对目标材料的 `qty` 公式乘以 `factor`；
    - `del` 删除目标材料。

> 计算时会将订单 `qty` 乘到所有材料上；若某材料应按“每单 1 套”，请在该材料的 `qty` 里写死 `1`（或自定义规则）。

## 常见问题
**Q1: 打不开 /data/catalog.json？**  
用 Live Server 方式运行（`http://localhost...`），或在 VSCode/Cursor 右键 `index.html → Open with Live Server`。

**Q2: 公式写错了怎么办？**  
在配置中心里点击“验证并应用”，或用右侧测试器输入示例尺寸运行；计算页也会在顶部给出黄色警示。

**Q3: 如何回滚到默认配置？**  
配置中心点击“重置为默认”。

## License
MIT
