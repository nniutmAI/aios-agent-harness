# Project_AI · 汽车焊装与数字化工艺工程能力包（11 项）

本仓库收录面向汽车白车身（BIW）焊装工程与数字化工艺设计的 **11 项 WorkBuddy 工程能力包**（8 项基础工程能力 + 3 项新增能力），覆盖从 **三维数模解析、工艺信息提取、二维出图、机器人选型、工位节拍与容量估算** 到 **产线布局资源审计** 的全链路自动化工程计算与交付。

> 说明：本仓库中的能力包为本地测试/集成候选版本，各包内含独立执行适配层、原计算引擎及模板文件；实际运行部分能力需配合本地 Python 3.12 x64、CATIA、AutoCAD、Excel 等工程环境及对应软件许可。

---

## 能力清单总览（共 11 项）

### 一、三维数模解析与 CAD 自动化（5 项）

| 序号 | 能力名称 | 能力包文件 | 版本 | 核心输入 → 输出 | 主要作用 |
|---:|---|---|---|---|---|
| 1 | **3DXML 焊点提取** | `cad-3dxml-spotweld-extraction-workbuddy-1.0.0.zip` | 1.0.0 | 1–50 个 `.3dxml` → 焊点表、审核文件 | 自动解析 3DXML 装配数模中的焊点几何与属性信息，生成标准化焊点清单与复核文件。 |
| 2 | **CSV 焊点转 CATPart** | `csv-to-catpart-workbuddy-1.0.0.zip` | 1.0.0 | `.csv` 焊点坐标表 → `.CATPart`、核对报告 | 根据 CSV 焊点数据自动在 CATIA 中批量生成三维焊点 `.CATPart` 模型并输出核对报告。 |
| 3 | **工艺信息提取** | `process-info-extraction-workbuddy-1.0.0.zip` | 1.0.0 | 1–50 个 `.CATPart` → 14 表工艺模板 Excel / CSV / 派生几何 | 从 CATPart 零件数模中提取工艺特征（含弧焊、螺柱、激光焊等），自动回填标准 14 工作表工艺模板。 |
| 4 | **CATIA 三维转二维** | `catia-drawing-generation-workbuddy-1.0.0.zip` | 1.0.0 | `.CATPart` / 三维数模 → 二维工程图、PDF | 自动驱动 CATIA 生成标准三视图与尺寸标注（支持工程图 PDF 渲染与复核）。 |
| 5 | **CATPart 质量属性** | `catpart-props-workbuddy-1.0.2.zip` | 1.0.2 | `.CATPart` → 质量属性 CSV、模型参数 CSV | 提取 CATPart 零件的体积、质量、重心、惯量等物理属性与模型参数（支持 `mm³`/`m³` 交叉验证）。 |

### 二、装配投影与定柜 BOM（2 项）

| 序号 | 能力名称 | 能力包文件 | 版本 | 核心输入 → 输出 | 主要作用 |
|---:|---|---|---|---|---|
| 6 | **装配分层投影** | `assembly-layer-projection-workbuddy-1.0.2.zip` | 1.0.2 | 1–50 个 `.3dxml` → 俯视投影 PDF、1:1 DWG、检查报告 | 解析装配体多层 VRML 网格并自动生成 1:1 毫米坐标俯视简图/详图（支持拟合补角与 AutoCAD Core Console 输出 DWG）。 |
| 7 | **装配定柜 BOM** | `assembly-container-bom-workbuddy-1.0.0.zip` | 1.0.0 | `.3dxml` + 配套 `.xlsx` → 定柜 BOM Excel | 结合三维装配结构与配套表格，自动核算并生成标准化装配定柜物料清单（BOM）。 |

### 三、机器人选型与焊装产线规划（4 项）

| 序号 | 能力名称 | 能力包文件 | 版本 | 核心输入 → 输出 | 主要作用 |
|---:|---|---|---|---|---|
| 8 | **机器人负载核算与选型** | `robot-payload-selection-workbuddy-1.1.0.zip` | 1.1.0 | 质量、重心、惯量、管线包类型 JSON → 选型核算 Excel | 基于法兰坐标系与管线包（焊接/搬运/铝点焊等）参数，对 KUKA/FANUC/ABB 候选机型进行负载初筛及 A3/A6 联合校核。 |
| 9 | **焊装工位容量估算** | `weld-ct-capacity-workbuddy-1.0.0.zip` | 1.0.0 | 工艺说明 / 时序图 / 标准工时 → 工位容量 Excel 表 | 按「资源链」法在目标节拍（如 50s）下反算工位最大工艺容量、余量及机器人配置合理性。 |
| 10 | **焊装布局资源审计** | `weld-layout-audit-workbuddy-1.0.0.zip` | 1.0.0 | 车间布局 `.dxf` → 「岗位 → 机器人/人员/夹具」清单 Excel | 按工程硬口径（`-JIG` 夹具、人形图标定员等）解析焊装平面布局图，输出可核对的产线资源台账。 |
| 11 | **P0 焊装工位节拍表** | `p0-weld-station-takt-table-generator-workbuddy-1.0.2.zip` | 1.0.2 | 布局 DWG/DXF + 工艺资料 + 标准工时 + XLSM 模板 → 审核节拍工作簿 | 通过模型桥接协议整合布局、工艺与工时基准，自动生成可追溯的 P0 焊装工位节拍表审核稿。 |

---

## 仓库文件说明

- `*.zip`：11 项独立 WorkBuddy 工程能力包（通过 Git LFS 管理大文件）。
- `SHA256校验清单.csv`：各能力包 ZIP 的 SHA256 完整性校验清单。
- `参考_原8项导入与测试说明.md`：原 8 项能力包的导入方法、运行条件与测试范围说明。
- `参考_新增3项部署说明.md`：新增 3 项能力包的部署流程、执行入口与验收边界说明。

## 快速校验

```powershell
# 校验本地 ZIP 文件 SHA256
Get-FileHash *.zip -Algorithm SHA256
```

单个能力包内部均包含 `compatibility.json`、`README.md`、`skills/engineering-workflow/SKILL.md` 及 `bin/run.py`（支持 `doctor` 环境自检与 `run` 任务执行）。
