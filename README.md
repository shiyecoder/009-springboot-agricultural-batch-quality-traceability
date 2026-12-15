# 农产品批次质量溯源管理系统

**项目编号** `009`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 009，农产品批次质量溯源管理系统」。具体材料以回复为准。

## 项目简介

系统以农产品批次为主线，记录种植主体、地块、农事投入、采收、检测、分选包装、出库和流向，为每个批次生成可公开查询的溯源码。

#### 适用角色

- **种植户/基地人员**　维护地块、农事、投入品和采收批次。
- **质检员**　抽样、录入检测指标、结论和报告。
- **加工/仓储人员**　登记分选、包装、批次合并拆分和出库流向。
- **质量管理员**　审核批次、发布溯源信息、召回问题批次和查看统计。
- **公众访客**　无需登录，根据溯源码查看已发布信息。

#### 核心功能

**生产与采收档案**

管理基地、地块、面积、品种、负责人和环境简介。农事记录包含播种、施肥、施药、灌溉和防治，关联投入品、用量、操作人和日期。采收时建立原始批次，记录品种、地块、采收日期、数量、质量等级和现场图片。系统校验农药安全间隔期，未满足时标记风险并禁止发布。

**检测、加工与流向**

质检员从批次发起抽样，录入农残、重金属、外观等指标和检测结论。不合格批次自动锁定，不能进入包装和出库环节。分选包装记录支持原批次拆分为多个包装批次，或合并同条件批次。出库记录包含目的单位、日期、数量、运输方式和司机信息。

**溯源查询与召回**

审核通过后发布批次，公开页面按时间轴显示种植、采收、检测、包装和流向。公开页面隐藏身份证、手机号等敏感信息，仅展示审核后的字段。发现问题时可按批次反向查找来源，正向查找所有去向，建立召回单并跟踪数量。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **农事记录时间轴**　采用状态标签与任务列表组合，待办操作固定在行末，批量操作仅在勾选数据后出现。
- **检测入库工作台**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **扫码溯源页**　单独呈现“一批一码的可信溯源链”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态与规则**

- **批次**　待检测→已合格/已锁定→加工中→待发布→已发布。
- 原批次拆分数量之和不得大于可用数量，每次合并拆分记录父子关系。
- 已发布批次不可直接修改核心数据，只能新建更正记录并展示。
- 召回数量不能超过已流向数量，完成后记录处置方式。

- **主流程**　建档→种植记录→采收→检测→入库→流通→完成。

#### 系统设计

**技术要求**

批次图片、农事照片、检测报告和包装标签使用文件上传。后端生成唯一溯源码和二维码图片，无需接入区块链。

#### 可演示的业务场景

**统计与验收**

统计品种产量、基地批次数、检测合格率、问题类型、流向分布和召回完成率。验收覆盖安全间隔期、检测锁定、批次拆分/合并、二维码查询、敏感字段隐藏、双向溯源和召回数量校验。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/009/10.jpg)

### 功能要点

- 生产与采收档案

- 检测、加工与流向

- 溯源查询与召回

### 演示视频

原项目包含演示视频。联系时发送「领取项目 009」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
