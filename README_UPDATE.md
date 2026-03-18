# Dashboard 周更说明

## 当前数据结构

这个项目现在改成了“Excel 驱动静态网页”的结构：

- `券商宏观高频指标3.0.xlsx`
  原始指标清单，只把 `Sheet2` 当作有效来源，`Sheet1` 和 `Sheet3` 忽略。
- `data.xlsx`
  后续每周维护的数据工作文件。
- `generate_dashboard.py`
  从 `data.xlsx` 读取数据并重新生成 `index.html`。
- `index.html`
  最终发布文件，可直接放到 GitHub Pages。
- `update.bat`
  Windows 下一键更新入口。

## 原始清单与周更文件

`券商宏观高频指标3.0.xlsx` 是“原始指标清单”来源，脚本初始化时会读取其中 `Sheet2` 的以下字段：

- `系列`
- `高频指标名称`
- `频率`
- `来源`
- `Wind是否有`

其中 `系列` 会自动向下填充，整理成指标主清单。

`data.xlsx` 是后续周更用的数据文件，包含两个 sheet：

### 1. `meta`

至少包含这些列：

- `category`：分类，对应原始清单里的“系列”
- `order`：同类内顺序
- `name`：指标名称
- `series_key`：`series` sheet 实际列名，等于 Wind 代码或 `TEMP_001` 这类占位名
- `code`：Wind 代码，可先为空
- `unit`：单位，可先为空
- `source`：来源
- `frequency`：频率
- `wind_available`：Wind 是否有
- `enabled`：是否启用，`1` 为启用

### 2. `series`

- 第一列固定为 `date`
- 后面每一列对应一个 `series_key`
- 如果已有 Wind 代码，建议 `series_key` 与 `code` 保持一致
- 如果暂时没有代码，会先使用 `TEMP_001`、`TEMP_002` 这类稳定占位列

## 每周怎么操作

1. 从 Wind 导出你要更新的指标时间序列。
2. 打开 `data.xlsx`。
3. 在 `meta` sheet 中补充或修正 `code`、`unit`、`source`、`enabled`。
4. 在 `series` sheet 中按列覆盖数据：
   - 第一列是 `date`
   - 其余列与 `series_key` 一一对应
5. 双击运行 `update.bat`。
6. 生成成功后，会更新当前目录下的 `index.html`。
7. 把新的 `index.html` 推到 GitHub Pages。

## 如何补充 Wind code

如果某个指标已经确认了 Wind 代码：

1. 在 `meta` sheet 里把该行的 `code` 填上。
2. 建议把同一行的 `series_key` 也改成同样的代码。
3. 在 `series` sheet 中把原来的占位列表头一起改名。
4. 把对应历史数据粘贴到这列下面。
5. 再运行 `update.bat`。

## TEMP 占位列如何替换

初始化时，如果某个指标还没有代码，就会得到类似 `TEMP_001` 的占位列。

后续替换方式：

1. 在 `meta` 中找到对应指标。
2. 把 `code` 填成真实 Wind 代码。
3. 把 `series_key` 从 `TEMP_001` 改成真实代码。
4. 在 `series` 中把同名列表头也一起改掉。
5. 重新运行 `update.bat`。

只改 `code` 不改 `series` 列名也可以继续运行，但网页会仍然按 `series_key` 去读数据，因此推荐两边同步修改。

## 常见报错处理

### 1. `未找到原始指标清单 Excel`

- 确认 `券商宏观高频指标3.0.xlsx` 在当前目录。
- 不要把文件改成临时锁文件名（例如 `~$...xlsx`）。

### 2. `Sheet2 缺少必要字段`

- 检查 `券商宏观高频指标3.0.xlsx` 的 `Sheet2` 是否仍保留原始字段名。

### 3. 页面打开后显示“当前指标还没有写入历史序列”

- 说明 `series` sheet 对应列还没有有效数值，或者 `date` / 数值列为空。
- 补上数据后重新运行脚本即可。

### 4. 某个指标不显示

- 检查 `meta.enabled` 是否为 `1`
- 检查 `series_key` 是否和 `series` sheet 列名一致

### 5. 日期显示不对

- 建议把 `series.date` 写成 Excel 日期或 `YYYY-MM-DD`
- 脚本会自动格式化为网页展示用日期

## 当前限制说明

- 当前工作区里没有找到你提到的 `macro_dashboard.html`，所以这次无法继承旧 HTML 中的样式、代码、单位和样例数据。
- 当前已经完成的状态：
  - 指标主清单完全来自 `券商宏观高频指标3.0.xlsx` 的 `Sheet2`
  - 已补入 47 个 Wind code，并已批量拉取历史序列写入 `data.xlsx`
  - 仍保留 3 个 `TEMP_` 占位列，分别是北京、上海、广州的拥堵延时指数
  - 其中 2 个已填 code 暂未通过当前脚本拉回有效序列：`S9916329`、`G4000893`
- 对于已填 code，脚本现在会优先使用 `series_key` 对应的真实 code 列；对于未填 code 的指标，则继续保留 `TEMP_XXX` 列名，不会阻塞整页生成。

如果之后把原始 `macro_dashboard.html` 放回当前目录，再补一个提取脚本也很容易继续接上。
