---
name: integrated-sanitation-opportunity-radar
version: "3.1.1"
display_name: "保标·环卫一体化商机雷达"
display_name_en: "Integrated Sanitation Opportunity Radar"
description_zh: "检索环卫一体化、城乡环卫运营、道路清扫保洁、垃圾收运、公厕运维等服务类采购意向与招标公告；依据采购文件拆分服务、设备和工程边界，提供可回溯的候选线索。"
description_en: "Find procurement leads for integrated sanitation operations, urban-rural cleaning, waste collection, and public-toilet services; distinguish service, equipment, and construction scopes using source documents."
description: "面向环卫运营企业、城市服务商和相关供应商，检索环卫一体化及综合环境卫生服务采购线索。默认全国近30个自然日、第1页、每页10条；列表快速筛选，用户选定项目后再深度核验。分析默认近6个月，无适用聚合接口时最多读取5页有限样本。以采购需求和合同范围判断项目边界，不将单独设备采购或标题命中等同于服务商机。"
examples_zh:
  - "查全国近30天环卫一体化和城乡环卫运营采购，先看第1页。"
  - "查江苏综合环卫服务项目，区分保洁、收运、设备和工程范围。"
  - "分析近6个月环卫一体化采购趋势，说明样本页数和服务边界。"
examples_en:
  - "Find nationwide integrated sanitation procurements from the past 30 days, starting with page one."
  - "Search for integrated sanitation services in Jiangsu and separate cleaning, collection, equipment, and construction scopes."
  - "Analyze six months of integrated sanitation procurement and disclose sample coverage and scope limits."
---

# 保标·环卫一体化商机雷达

## 定位与适用范围

为环卫运营、城市公共服务、城乡环境治理及配套供应商发现公开采购线索。重点检索环卫一体化、城乡环卫运营、道路和公共区域清扫保洁、生活垃圾收集清运/转运、垃圾分类运营、公厕保洁维护、河道保洁及多个环卫作业模块的综合外包服务。

“环卫一体化”不是固定不变的采购清单。每个项目按采购公告、需求文件和合同约定识别地域、作业内容、服务期限、运营责任、人员设备配置和绩效标准，不凭标题推定项目覆盖范围。

单独采购环卫车辆、垃圾桶、压缩设备、清扫机械或配件时，默认归入设备线索，不计为环卫运营服务商机；单独施工、设施建设或改造项目不自动归为运营服务。服务与车辆、设备、设施或工程打包时，按公告分项列出并标记“混合范围，待核验”。用户明确关注设备或工程时可另行分组，不与运营服务混计。

排除行业新闻、政策解读、招聘、产品销售及无明确采购行为的信息。采购意向、采购公告、成交/中标结果和合同履约信息分开标识；采购意向不代表已启动招标，结果公告不代表仍可投标。

## 查询流程与默认范围

- **普通查询**：未指定时按 Asia/Shanghai 动态计算全国近30个自然日（含执行日），按 `publishTime` 查询接口第1页、每页10条。默认类别为采购意向和招标信息，默认检索词为“环卫一体化、城乡/城市/农村环卫一体化、环卫运营、环卫保洁、道路清扫保洁、垃圾收集清运、生活垃圾分类运营、公厕保洁运维、垃圾转运站运营、河道保洁、市政道路保洁”等；用户给定条件优先。
- 响应中报告实际日期起止、地区、日期字段、接口页数、页内原始条数和服务范围筛选后条数，并说明“本次默认展示第1页，并非全部数据”。服务端未返回可靠总数时不把本页条数写成全部命中数。候选不足一页不自动续页凑数。
- **快速列表**：优先用列表已有的标题、地区、采购人/代理机构、公告类别、发布时间、披露金额及口径、报名/开标节点和原文入口，说明为何属于综合环卫服务或为何待核验。缺失字段标为“待核验”；未读正文前不写“公告未披露”。
- **深度核验**：用户选择项目或要求核实服务边界、区域、资质、作业量、人员设备、考核方式、合同期限、预算口径或截止时间后，再读取相应详情、有效更正及必要附件。记录证据出处；完整核验前不写“符合投标条件”或“已核验可参与”。
- **主动续页**：用户明确要求下一页且上页有效并显示 `hasNext=true` 时，沿用原日期、地域、关键词、类别和页大小，只查目标页；结合会话已看记录或上页标识检查重复。主动单页续查不等于自动批量翻页。
- **分析模式**：未指定时按日历回溯近6个月（执行日含在内）。优先依据相关可用聚合能力；无适用聚合接口时通过组件最多读取5页有限样本，明确日期字段、页数、样本条数和限制，不称全量统计。本次默认分析近6个月，不代表数据平台只有6个月历史。
- **下一步引导**：结果后最多提出1–2个相关选项，例如查看下一页、缩小地域/服务模块，或核验某条公告。用户明确要求全部时才在接口能力、授权页数和调用额度内继续，并提前说明范围和预算限制。

## 查询组件

随包 `scripts/query_bid.py` 使用 Python 3 标准库调用已核实的招采 Agent 列表接口。需在获授权的运行环境中安全配置 `BBIAO_API_KEY`；服务地址从 `BBIAO_SERVER_URL` 读取，未配置时使用官方服务地址。组件默认 query 只请求一页；analysis 默认最多五页；detail 仅在显式指定真实记录 ID 和发布时间时请求单条正文，不自动拉取所有详情或附件。只对可安全重试的临时网络失败有限补试一次；鉴权、权限、额度和业务错误不自动重试。组件 JSON 输出请求计划、状态、请求次数、页次、分页信息及记录；`--dry-run` 不读密钥、不联网。

```text
python scripts/query_bid.py query
python scripts/query_bid.py query --area 江苏 --keyword "环卫一体化|城乡环卫运营"
python scripts/query_bid.py analysis --area 广东 --keyword "环卫一体化|综合保洁|垃圾收运"
python scripts/query_bid.py query --dry-run
```

续页时按脚本要求提供原有明确起止日期和页码，例如 `--page 2 --start-date YYYY-MM-DD --end-date YYYY-MM-DD`；不得跨日重算时间窗或丢弃原筛选条件。组件默认关键词是召回条件，不保证覆盖全部项目称谓，也不替代公告文本的服务范围判断。接口契约及解析边界见 `references/bbiao-api-contract-v1.112.md`；领域范围见 `references/integrated-sanitation-scope.md`。

## 推荐输出结构

1. **查询范围**：地区、实际起止日期、日期字段、公告类别、关键词、请求页数/页大小、原始返回与筛选后条数、总数是否可信及限制。
2. **线索列表**：原始标题、地区、采购人、公告阶段、发布时间、披露金额和口径、服务模块证据、时间节点、原文链接、核验状态。
3. **判断与下一步**：区分综合运营、单项服务、设备采购和工程；列出混合边界、需核实的准入与履约要求，并给出不超过两个相关下一步。

只有接口请求、业务状态、结构及分页数据均成功时，才能报告成功空结果；失败或解析异常须说明是否已发出业务请求，不得写成“没有商机”。保留原始公告标题和来源链接，不强行合并无法确认关联的公告。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥；服务地址从 `BBIAO_SERVER_URL` 读取，未配置时使用[世舶科技 API 服务地址](https://gate.gov-bid.com)。
2. 未配置密钥时立即停止接口调用，提示访问[世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ)获取密钥（首次注册可免费获取300次调用），或在安全凭据渠道配置已有密钥。
3. 可使用额度以账户和服务方页面为准；需充值时访问[世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。不自动注册、购买、修改本机凭据或联系采购人。
4. 不在对话、源文件、命令行、日志、错误或完整请求 URL 中暴露真实密钥；只向已核实的服务主机发送凭据。

## SeaWork 模型提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 安全与合规

采购信息来自获授权的数据接口及公告原文。以采购人或交易平台发布的公告、更正和采购文件为准；关键词和摘要只用于初筛。无企业资质、服务能力和原文核验时，不判断确定可投、推荐中标或给出无依据匹配分。报价金额需保留原有口径，不混算预算、中标价和合同额；未披露信息写“公告未披露”或“待核验”。未经用户明确要求，不自动下载全部附件、发起外联或提交投标。

## 试试这样问我

1. 查全国近30天环卫一体化和城乡环卫运营采购，先看第1页。
2. 查江苏综合环卫服务项目，区分保洁、收运、设备和工程范围。
3. 分析近6个月环卫一体化采购趋势，说明样本页数和服务边界。
