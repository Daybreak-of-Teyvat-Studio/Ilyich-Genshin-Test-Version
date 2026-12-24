# 项目长期记忆（HOI4 MOD: Daybreak of Teyvat）

- 17 个双轴共振「重要信息公示」看板（`Info_Board`）及推轴/典型特殊决议机制说明的**唯一权威生成器**是：
  `C:\Users\XIANGZIYUAN\.workbuddy\workspace\hoi4lint\build_mechanism_guides.py`（位于 MOD 目录之外，dry-run 自检后加 `--apply` 落盘，字节级幂等）。
  禁止重跑旧生成器 `build_info_boards.py`、`gen_info_boards.py`、`tools/_board.py`（会覆盖新文案与错配共振名）。
- 项目铁律文件在父目录 `.skills/DOT_AI_指令.md`（备份放 MOD 外；yml 必须 UTF-8 BOM + 纯 CRLF + 唯一 `l_simp_chinese:`；禁破折号 `—–―─－`；改文案须同步生成器权威）。
- **2026-12-24 二次重构（作者明确要求）**：四象限交叉共振**已停用**。17 个 `*_RF_Combo` 改为调用本套 `*_None`（清理旧共振 DM 与旗标）+ 两轴各自独立的「极盛(`>75`) / 衰敝(`<25`)」态势 DM 挂载；保留原 34 轴各 5 档档位修正不动。新 68 个 DM 在 3 个 DM 文件末尾 `SingleAxis_Stance_Auto_Begin` 托管块内。
- **作者审美铁律**：决议/类别 `_desc` 是故意模糊的文学散文，严禁加数字清单或「鼠标停灰字」「花政治点 X」式攻略腔（严重破坏代入感）；作者不喜欢两轴交叉共振，喜欢纳塔式单变量各自生效但不要过于单薄。看板也严禁写阈值数字（含汉字「七十五/二十五」）与「互不干涉/独立生效」关系声明；须因地制宜给每势力专属引入、给每条轴单独写含义与功能散文（盛衰各带来何效果），态势名用贴合本轴的专属四字称号。
- 轴显示名约定：KQP 两轴由作者不满意的「变革度/体制惯性」更名为**「新律 / 旧制」**（`PANEL_SPECS` 及 `rename_kqp_axis_text` 统一改写 53 条原 loc；变量 `KQP-Reform-Index`/`KQP-Inertia-Index` 与 loc 键名不变）。看板标题不预设战后开启（`SAN_PW_Info_Board` 标题已去「战后」，为「珊瑚宫重要信息公示」）。
- 17 个看板类别标题已改为角色/势力专属意象名（生成器 `TITLE_FIXES`）：KQP=霆霓快雨、KQP_PW=星斗归位、LYY=天权璇玑、LYY_PW=云帆济海、GYP=甘霖润物、GYP_PW=山泽麟迹、SHP=孤辰茕怀、SHP_PW=大洞弥罗、YLH=鲸波万里、YLH_PW=北溟鲸歌、CYG=沉玉祝珑、CYG_PW=锦落云庭、SUM=摩耶之殿、SGD=赤沙遗梦、SDH=沙海花信、SGS=沙海遗光、SAN=真珠之智。看板引入句禁写「且看公榜/榜上自明/一览便知」等自指收尾。
- **作者文风铁律（分势力）**：璃月（KQP/LYY/GYP/SHP/YLH/CYG 12 块）用《三国演义》半文半白笔法；须弥（SUM/SGD/SDH/SGS 4 块）用《水浒传》白话江湖笔法；珊瑚宫（SAN 1 块）用《红楼梦》婉约笔法；纳塔（若后续改动）用《西游记》笔法。新写看板引入与轴散文须按势力文风撰写。
- 已报告作者待确认的代码隐患：璃月经济与奥赛尔危机 `decision_04` 的 `remove_ideas` 用点号 `LYY_Event.0604_t`/`0606_t` 而非实际下划线 id；`LYY_balance_of_power_category` 为空决议组。
