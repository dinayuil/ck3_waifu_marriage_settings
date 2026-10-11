# 纸片人婚姻设置 / Waifu Marriage Settings

CK3 mod，为纸片人角色定制婚姻行为，并兼容婚舰通用库的誓约系统。

## 前置模组

| 模组 | 必需 |
|------|------|
| 二向箔核心库 / Anime Core Lib | ✅ 必须 |
| 婚舰通用库 / Hunjian Common Lib | ✅ 必须 |
| 幻萌入侵 mod（战舰少女相关扩展包） | ⬜ 可选（功能 10「军团述任法」需要） |

## 功能

### 1. 纸片人婚姻设置（游戏规则，默认开启）
满足 `waifu_portrait_trigger` 的纸片人角色**只能**与同为纸片人的角色结婚或订婚，非纸片人角色无法与其结婚。

同时**禁止混合侧室**（同属本规则控制）：纸片人不能成为非纸片人的侧室，纸片人也不能收非纸片人为侧室。禁令在交互源头生效，覆盖原版全部纳妾入口——直接纳妾（含 AI 自动从廷臣/囚犯纳侧室）、送礼侧室、朝贡索要/索取侧室。可在游戏规则中关闭。

### 2. 纸片人同性婚姻（游戏规则，默认开启）
纸片人**无视宗教教义和性别限制**，可与同性角色结婚；若同时开启“纸片人只能与纸片人结婚”，则仅限纸片人之间。**同性纸片人侧室同样不受性别限制**。AI 不会因为信仰不认可同性婚姻而对已婚同性纸片人夫妻发起离婚。可在游戏规则中关闭。

**AI 接受度豁免**：规则开启且双方都是纸片人时，同性婚配不再被 AI 以“生育顾虑”（-200，仅统治者本人/首要继承人触发）和“高龄新娘按年龄逐岁扣分”两类生育相关负评估压低接受度——同性纸片人夫妻的成婚概率与异性同权重。规则关闭或涉及非纸片人时，原版权重不变。

**AI 自动同性婚配（游戏规则 `waifu_ai_same_sex_marriage`，默认开启）**：原版的 AI 求婚**在代码内评估**（`00_marriage_interactions.txt` 开头的 SPECIAL NOTE），同性候选池只有「游戏规则 `accepted_same_sex_marriage` + 信仰 rite 参数 `homosexuality_accepted`」成立时才会生成——触发器和权重表覆盖都够不到那一层。因此即使开启同性婚姻，AI 纸片人也“会自动纳妾、却从不主动结婚”。本 mod 仿照原版 `ai_make_concubine_interaction` 新增隐藏 AI 交互 `ai_waifu_marry_interaction`：AI 纸片人统治者周期性（公爵级以上每年一次，伯爵级每五年一次）在可婚配的同性 AI 纸片人（自己廷臣、宾客、封臣、同僚封臣、领主、邻国统治者）中挑选对象，用 `marry` 效果直接成婚；好感、吸引、恋人关系越高权重越大。**不触碰玩家控制的角色**：玩家自身的统治者不会被撮合，玩家的廷臣与宾客也不会被其他 AI 抢走；双方都能结婚（`can_marry`）且都会复用同性纸片人专用触发器（近亲、近期离婚、侧室检查照常）。需要「纸片人同性婚姻」规则同时开启。

> 兜底机制：原版少数事件（异国王子求亲、说媒、私通等）绕过交互判定直接结婚，这类婚姻在**落地的瞬间**即被 `on_marriage` 钩子解除；同理还有一条 `on_concubinage` 兜底钩子，防止未来未知路径产生混合侧室。双方都是纸片人时该钩子不做任何处理。

### 3. 誓约关系继承（需要婚舰通用库）
玩家角色死亡、继承人接管后，**原有的所有誓约关系（hunjian/shiyuezhe）自动转移**给继承人。若同时使用 WSG 扩展包，继承人还会获得对应数量的**誓约纪念章（tidu_ring）**特质 XP。

### 4. 拒绝纸片人参战召唤豁免（游戏规则，默认开启）
当纸片人**通过原版召唤交互**（同盟召唤 `call_ally_interaction`、家族召唤、宗族召唤）发起战争并召唤别人参与时，**被召唤者拒绝不会受到任何惩罚**（无名声损失、无负面好感修正）。可在游戏规则中关闭。

> 判定只看「召唤者是纸片人 + 规则开启」，**不区分被召唤者是玩家还是 AI**——AI 之间拒绝纸片人的召唤同样豁免。

> 注：本机制**只作用于原版召唤交互**（通过覆盖 `call_ally.0101` 事件撤销惩罚）。功能 8 的「召唤婚舰参战」是**独立交互**，不经过本机制，它自身就不施加任何拒绝惩罚（两个方向都是）。

### 5. 婚舰姊妹好感（游戏规则，默认开启）
同一玩家的所有「婚舰」（hunjian）角色之间获得**大量好感加成（+100）**，显著降低婚舰互相谋害、结仇或决斗的概率。可在游戏规则中关闭。

### 6. 婚舰主人好感（游戏规则，默认开启）
婚舰与其主人之间获得**大量互惠好感加成（+100）**，方向对称；玩家死亡、继承人接管后也会自动补上，避免继承后好感丢失。可在游戏规则中关闭。

### 7. 拓宽可誓约条件
- **可誓约条件已拓展**：世界上任何地方、符合好感/舰种条件、且**还没被誓约**的纸片人（不管是不是封臣、自己是不是也有婚舰）都**仍然可以手动单个誓约**。
- **批量功能限定领地内**：「统计可誓约数量」的面板/列表、集体誓约决策、以及顶部“誓约一位新的{}”圆圈提醒，只扫描玩家**领地内**（廷臣/宾客+封臣）符合条件的纸片人，避免全图遍历卡顿。
- **顶部圆圈种类已拓展**：顶部“誓约一位新的战舰少女”圆圈提醒的可誓约纸片人种类**不再限于舰娘**，而是覆盖玩家领地内所有符合条件的纸片人。
- **集体誓约新增「其他/杂项」分类**：集体誓约决策除了原有的 6 个舰种外，新增第 7 个「其他」选项，用于收录满足 `waifu_portrait_trigger`、但不属于那 6 类舰种的纸片人（例如绫地宁宁等彩蛋/杂项角色），避免它们出现在顶部圆圈却无法在金框中集体誓约。

### 8. 召唤婚舰参战（游戏规则，默认开启）
新增一个**独立交互**：在战争中直接召唤誓约的婚舰/纸片人参战。**不覆盖任何原版规则**。

- **无视信仰与血缘**：不同于原版的「召唤家族成员」，本交互只认誓约关系（`hunjian`/`shiyuezhe`），异教、异族、非亲非故的婚舰都能召唤。
- **无需结盟**：不依赖同盟关系，直接把参战选项加入战争。
- **零成本**：不消耗威望/虔诚/金币。
- **拒绝无惩罚**：本交互自身的 `on_decline` **不施加任何惩罚**，因此**两个方向**被拒绝都不会有负面好感或名声损失。这与功能 4 的「拒绝纸片人参战召唤豁免」是**两套互相独立的机制**——那个只撤销**原版**召唤交互的惩罚，本交互不读取它，即使把该规则关闭，本交互依然无惩罚。
- **反向可选**：可让婚舰（AI）也召唤你参战。
- **可召唤封臣**：即使是你的**封臣**也能被召唤（这是与原版「召唤家族成员」的一个重要差异——原版会排除自己的封臣）。
- **顶部提醒**：打仗时，顶部「当前局势」列表会出现与「召唤盟友 / 家族成员 / 宗族成员」并列的**「召唤婚舰」**提示，点击即可打开召唤窗口。
- 被召唤者必须是**统治者（有兵）**；你自己必须是**战争领袖**（正在打仗）；不能召唤自己的**领主或更高者**。

游戏规则「召唤婚舰参战」共四档：

| 选项 | 效果 |
|------|------|
| 双向（默认） | 玩家可召唤婚舰，婚舰也可召唤玩家 |
| 仅玩家召唤婚舰 | 只有你能召唤婚舰，婚舰不会召唤你 |
| 仅婚舰召唤玩家 | 只有婚舰能召唤你，你不能召唤婚舰 |
| 关闭 | 关闭该交互 |


### 9. 封地羁绊（游戏规则，**默认关闭**）
把**封地**交到纸片人手上时，她会立刻与你缔结誓约——**这就是我们之间的羁绊**。

游戏规则 `waifu_bond_on_land_grant`（**默认关闭**）：启用后，封地授予与头衔继承都会自动缔结誓约，**不检查年龄**。

触发时机（两者都走 `on_title_gain`，所以只挂一个钩子）：

| 情况 | 说明 |
|------|------|
| **封地授予** | 你把**伯爵及以上**的头衔授予一位纸片人（`scope:transfer_type = flag:granted`） |
| **头衔继承** | 有纸片人在**你的领地内**继承了头衔（`scope:transfer_type = flag:inheritance`） |

生效条件：

- 对方是纸片人（`waifu_portrait_trigger`），且**尚未与任何人缔结誓约**（`NOT = { has_trait_with_flag = oathed }
- 对方处于**某位玩家的领地之内**（领主链上存在玩家）
- 头衔等级 ≥ 伯爵（男爵领、非领地头衔不算「封地」）
- **不检查年龄**：刻意跳过了婚舰通用库的 `hunjian_enough_age`，未成年人受封时也会被自动誓约
- **不检查好感**：`can_be_oath_by_ACTOR` 的「好感 ≥ 80 / 特定舰种资质」门槛也被**刻意跳过**——封地本身就是羁绊的由来，而不是好感的结果。若想恢复该门槛，在 `common/scripted_triggers/waifu_land_bond_triggers.txt` 里把 `waifu_land_bond_target_trigger` 的 `waifu_portrait_trigger = yes` 换成 `can_be_oath_by_ACTOR` 判定即可

> ⚠️ 因为不做年龄校验，誓约链下游的婚礼事件（`HM.0082` / `HM.1315`）对未成年人同样会触发——那些事件自身没有年龄校验。

缔结方式与手动誓约完全一致：调用 `set_relation_hunjian` + `trigger_event = { on_action = on_set_relation_hunjian_explicit }`，因此特质与修正都会照常走一遍——**主人拿到誓约纪念章 `tidu_ring`**（`tidu_ring_on_set_hunjian` 把特质加在 root 上），**被誓约的纸片人拿到誓约之戒 `oath_ring`**（`wsg_on_set_hunjian` 把特质加在 `scope:target` 上），此外还有好感修正与誓约仪式事件（`HM.0003`）。`hunjian` / `shiyuezhe` 是 corresponding 关系，所以只需在主人一侧设置，纸片人一侧会自动获得反向关系。

缔结成功后会给玩家一条顶部提示（「羁绊之约」）。

### 10. 纸片人封臣自动开启「军团述任法」（游戏规则，**默认关闭**）
开启规则 `waifu_vice_right_auto` 后，只要你的**直属封臣**是纸片人，就自动把她的封建契约里的**「军团述任法」（`hm_admin_governor_succession_right`）设为「启用」**，从而让她们能持有**港区总督任命继承法**，进而让舰娘总督法的轮替继承真正生效。

生效范围与时机：

- **受游戏规则 `waifu_vice_right_auto` 控制，默认关闭**，需要在游戏规则里手动开启
- **只作用于玩家的直属封臣**，AI 领地不会被改动
- 头衔需达到**公爵及以上**——「军团述任法」这一契约项自身的显示条件就是 `primary_title.tier >= tier_duchy`（伯爵级对应的是「文武殊途」，不在此列）
- 政体需属于港区系（`government_uses_gangqu_bureaucracy`，前置 mod 1.20 起的拼写）——只有港区系的封建契约组里才有这一项
- 触发时机：领主**获得新封臣**时、直属封臣**获得头衔**时立即处理；另外每年对直属封臣扫一遍（`yearly_playable_pulse`），用于覆盖旧存档里已经存在的封臣
- **每个角色只自动处理一次**（打上 `waifu_vice_right_applied` 旗标）。因此你若之后在封建契约界面**手动关掉**它，本 mod 不会再强行改回去

> ⚠️ 该功能需要**幻萌入侵（HM Invasion）系列 mod**。未加载时，因为没有任何政体带 `government_uses_gangqu_bureaucracy` 旗标，条件不成立，本功能静默跳过（不会报错）。
>
> ⚠️ 「军团述任法」的「启用」档位自带 `subject_opinion = -5`，所以开启后该封臣对你的好感 **-5**。


## 文件结构

```
common/
  game_rules/              游戏规则定义
  character_interactions/  “召唤婚舰参战”交互（新增，不覆盖任何原版交互）
                           + 纸片人 AI 自动同性婚配交互（新增，隐藏、AI 脉冲式）
                           + 覆盖 shiyue_three_party_interaction（婚舰通用库顶部圆圈誓约交互，1.20 起替代旧 hm_set_second_oath_interaction）
  scripted_modifiers/      覆盖 marriage_ai_accept_fertility_modifier（纸片人同性婚配的 AI 接受度豁免，新增）
  scripted_triggers/       覆盖婚姻相关触发器（同性婚姻判定、可誓约范围）+ 召唤方向判定
                           + 封地羁绊 / 军团述任法的判定触发器（新增）
  scripted_effects/        婚舰互惠好感相关脚本效果 + 封地羁绊缔结誓约、开启军团述任法（新增）
  opinion_modifiers/       婚舰姊妹好感修正
  script_values/           覆盖可誓约数量统计（含封臣、自为主人的纸片人）
  decisions/               覆盖集体誓约决策（遍历玩家领地内的纸片人）
  important_actions/       覆盖“誓约一位新的{}”顶部提醒；新增“召唤婚舰”顶部提醒
  on_action/               玩家死亡时的誓约继承钩子，以及婚舰好感维护钩子
                                   + 封地羁绊（on_title_gain）与军团述任法（on_vassal_gained / yearly_playable_pulse）钩子（新增）
                                   + 混合婚姻/侧室保底解散钩子（on_marriage / on_concubinage 追加式，新增）
events/
  waifu_call_to_arms_events.txt   覆盖 call_ally.0101，实现拒绝参战豁免
localization/
  english/                 英文本地化
  simp_chinese/            简体中文本地化
```

## 技术说明

- 覆盖 `marriage_interaction_valid_target_trigger`：添加纸片人婚姻设置检查；已同步 1.20 婚姻判定（神职结婚改用新触发器 `marriage_clergy_can_marry_trigger`，1.20 将其从 faith 教义判定改为 rite/教会局势判定）
- 覆盖 `allowed_to_marry_same_sex_trigger`：为纸片人豁免同性婚姻限制，阻止 AI 发起离婚；1.20 起原版判定改为 `rite_has_parameter = homosexuality_accepted`，本覆盖已同步该语义并保留纸片人豁免分支
- 覆盖 5 个原版纳妾触发器（`can_take_as_concubine_character_trigger` / `can_become_concubine_of_character_trigger` / `can_become_concubine_of_character_valid_trigger` / `can_be_offered_as_concubine_to_character_trigger` / `make_concubine_is_valid_trigger`）：在开头插入「一方是纸片人 → 双方都必须是纸片人」检查，本体照抄原版。覆盖面包含 make_concubine / find_concubine / ai_make_concubine / offer_concubine 四个交互以及 bp2、tgp 朝贡体系的侧室索取——其中 `ai_make_concubine`（AI 自动纳侧室）走的正是 `make_concubine_is_valid_trigger`。同性纸片人侧室依赖 `allowed_to_marry_same_sex_trigger` 覆盖中的豁免，不受性别限制
- 新增 `on_marriage` / `on_concubinage` 兜底钩子：原版少数事件用 `marry` / `marry_matrilineal` 效果**直接成婚**（异国王子求亲 court.0108、court_yearly 说媒、diplomacy_family 恋人成婚、农妇私通等），完全绕过交互判定，无法前置拦截；这些婚姻在落地瞬间被解除混合组合（`divorce` / `remove_concubine`），双方都是纸片人时不做任何处理。钩子按事件触发、无周期扫描，on_actions 注册为追加式，与原版及其他 mod 共存
- 覆盖 `marriage_ai_accept_fertility_modifier`（scripted_modifier，联姻/嫁出两个交互的 `ai_accept` 共用）：为“纸片人同性婚姻”规则开启且双方同性的纸片人组合去除两类生育相关负评估——同性婚姻生育顾虑 -200 与女性新娘按年龄逐岁扣分（`MARRY_AGE` 两处）；用 NAND 做“全部成立才豁免”，规则关闭/非纸片人/异性组合时原版权重不变（异性高龄新娘照常扣分）
- 新增 `waifu_same_sex_can_marry_trigger` / `waifu_same_sex_could_marry_trigger`：专供同性纸片人婚姻使用的触发器
- 新增 `ai_waifu_marry_interaction`（character_interactions，隐藏 AI 交互）：AI 纸片人自动同性婚配。候选来源为 `courtiers` / `guests` / `vassals` / `peer_vassals` / `liege` / `neighboring_rulers`，`ai_frequency_by_tier` 伯爵 60 个月、公爵以上 12 个月（与原版 `ai_make_concubine_interaction` 同款脉冲，含 1.20 必填的 `hegemony` 档）；`auto_accept = yes` 后在 `on_accept` 里直接 `marry = scope:recipient` 成婚。**注意脚本作用域**：`is_valid_showing_failures_only` / `ai_will_do` 的 current scope 是 none（空），角色触发器必须显式挂到 `scope:actor` / `scope:recipient` 下（裸触发器会报 "Wrong scope for trigger: none" 并恒为假）；`is_available` 的 current scope 才是 actor。判定复用同性纸片人专用的 `waifu_same_sex_can_marry_trigger`；另加 AI 敌意信仰屏蔽（非「愤世嫉俗」的 AI 不与 hostile 以上信仰通婚）。受 `waifu_ai_same_sex_marriage` 规则（默认开启）控制，并联动 `waifu_same_sex_marriage_enabled`；玩家自身、玩家廷臣（`court_owner` 为玩家）、玩家宾客（`is_pool_guest`）一律不参与撮合。**验证方法**：用 debug 模式启动游戏（成婚双方均为 AI 时不发任何通知/吐司），快进 1–2 个游戏年后在 `Documents/Paradox Interactive/Crusader Kings III/logs/debug.log` 内搜索打点 `waifu_ai_marry`（成婚时输出 `[名字A] marries [名字B]`）
- 新增 `on_death` 钩子：转移誓约关系及纪念章特质
- 覆盖 `call_ally.0101` 事件：拒绝纸片人参战召唤后，撤销名声损失和好感修正。判定只看「召唤者是纸片人 + 规则开启」，**不区分被召唤者是玩家还是 AI**（AI 之间同样豁免）
- 覆盖 `can_be_oath_by_ACTOR_shown`：拓宽可誓约范围（含封臣、自为主人的纸片人）
- 覆盖 `action_send_shiyue`（Important Action）与 `shiyue_three_party_interaction`：顶部“誓约一位新的{}”圆圈提醒改为覆盖所有纸片人（含封臣、自为主人的），点击后列表也列出全部可誓约纸片人（需你的 mod 在婚舰通用库/HM/WSG 之后加载；不依赖 HM 也能用）。婚舰通用库 1.20 起用 `shiyue_three_party_interaction` 取代了旧的 `hm_set_second_oath_interaction`，本覆盖已同步新名
- 覆盖 `to_*_shiyue_interaction_number` 与 `group_wedding_decision`：统计和集体誓约都改为遍历玩家领地内（廷臣/宾客+封臣）的纸片人
- 新增 `waifu_misc_pledgeable_trigger` 与 `to_other_shiyue_interaction_number`：为集体誓约决策增加「其他/杂项」分类，收录不属于 6 类舰种的纸片人（如绫地宁宁等彩蛋角色）
- 新增 `waifu_hunjian_sibling_opinion` 规则 + `on_set_relation_hunjian` 钩子：婚舰之间互加好感修正
- 新增 `waifu_hunjian_master_opinion` 规则：主人与婚舰互加好感，并在继承时自动补上，避免好感丢失
- 新增 `waifu_call_to_war_interaction`：**全新交互**，通过 `interface = call_ally` + `special_interaction = call_ally_interaction` 复用原版「选择参战战争」界面；在 `on_accept` 里内联执行 `add_attacker` / `add_defender` 参战，**不触发任何 `call_ally.01xx` 事件**，故零覆盖、零冲突
- 新增 `waifu_call_to_war` 游戏规则（双向 / 仅玩家召唤婚舰 / 仅婚舰召唤玩家 / 关闭）+ `waifu_call_to_war_player_direction_trigger` / `waifu_call_to_war_reverse_direction_trigger` 方向判定触发器
- 反向（AI 婚舰召唤玩家）：通过 `ai_targets = { ai_recipients = scripted_relations }` 精确命中誓约对象（`hunjian` / `shiyuezhe` 是 scripted relation），并用 `ai_will_do` 按规则开关及「只召唤玩家」过滤
- 新增 `waifu_action_can_call_waifu`（Important Action）：在顶部「当前局势」列表新增与「召唤盟友 / 家族成员 / 宗族成员」并列的「召唤婚舰」提醒，遍历玩家的 `hunjian` / `shiyuezhe` 关系，并用 `is_character_interaction_valid` + `can_join_war_liege_vassal_check_trigger` 过滤；仅当规则允许「玩家方向」时创建
- **提醒会自动消失**：交互的 `is_valid_showing_failures_only` 里补上了原版同款 `is_already_in_all_wars` 检查（`any_character_war` 中要求「你是攻/守主方」且「她未参战、未被召唤」至少存在一场），Important Action 另加 `NOR = { any_war_attacker/defender = { this = ... } }` 复核。因此她加入所有可参战战争后，顶部提醒与右键菜单都会自动隐藏，与盟友/家族/宗族召唤行为一致
- **刻意允许召唤自己的封臣**：原版 `call_house_member_to_war_interaction` 把 `NOT = { target_is_liege_or_above = scope:actor }` 写在 `scope:recipient` 上，等价于「对方不能是我的封臣」，因此排除自己的封臣；本 mod 把它改写到 `scope:actor` 上（`NOT = { target_is_liege_or_above = scope:recipient }`），只排除自己的**领主或更高者**，所以封臣婚舰同样可以召唤
- 新增 `waifu_bond_on_land_grant` 游戏规则（`default = waifu_bond_on_land_grant_disabled`，**默认关闭**）+ `waifu_land_bond_on_title_gain`（挂在 `on_title_gain`）：`on_title_gain` 在**授予**和**继承**两种情况都会触发（继承时 `scope:transfer_type = flag:inheritance`），因此只挂一个钩子即可覆盖两种需求。用 `any_player = { is_liege_or_above_of = root }` 判断「位于某位玩家的领地内」，再用 `random_player` 取其中一位作为誓约的主人
- **特质归属已核对**：`on_set_relation_hunjian` 的 root 是**主人**、`scope:target` 是**被誓约的纸片人**。幻萌入侵角色包的 `tidu_ring_on_set_hunjian` 把**誓约纪念章 `tidu_ring`** 加在 root 上 → 归**主人**；`wsg_on_set_hunjian` 把**誓约之戒 `oath_ring`**（带 `oathed` 旗标）加在 `scope:target` 上 → 归**被誓约者**。本 mod 不直接操作这两个特质，一律交给 `on_set_relation_hunjian` 走原版链路，因此方向天然正确
- 新增 `waifu_land_bond_target_trigger`：只要求「是纸片人」+「未被誓约」（`NOT = { has_trait_with_flag = oathed }`）。**刻意不检查年龄**（跳过婚舰通用库的 `hunjian_enough_age`）与**好感 / 舰种资质**（`can_be_oath_by_ACTOR`）——封地本身就是羁绊的由来
- 新增 `waifu_land_bond_auto_oath_effect`：完整复刻婚舰通用库 `set_shiyue_interaction` 的收尾动作（`set_relation_hunjian` + `trigger_event = { on_action = on_set_relation_hunjian_explicit }`），并加了「已誓约则跳过」的守卫，保证不会重复缔结或重复弹提示
- 新增 `waifu_vice_right_auto` 游戏规则（`default = waifu_vice_right_auto_disabled`，**默认关闭**）+ `waifu_vice_right_target_trigger` / `waifu_land_bond_apply_vice_right_effect`：自动为纸片人**直属封臣**把「军团述任法」（`hm_admin_governor_succession_right`）设为启用。判定里用 `government_has_flag = government_uses_gangqu_bureaucracy` 作为前置，未加载幻萌入侵时条件自然不成立，静默跳过而不会报错；设置前还会用 `vassal_contract_has_modifiable_obligations` 复核契约可改
- 新增 `waifu_vice_right_applied` 角色旗标：让自动开启**只做一次**，之后玩家手动关掉不会被强行改回，避免自动化与玩家操作互相打架
- 新增 `on_vassal_gained` / `yearly_playable_pulse` 钩子：前者让「新封臣」立刻生效，后者每年对直属封臣补漏一次（覆盖旧存档里已存在的封臣）。两者都以 `is_ai = no` 限定在玩家身上，AI 领地完全不动

## 兼容性

- **已适配 CK3 1.20.0 "Crozier"（By God Alone）**：1.20 将婚姻宗教判定改为 rite 体系（`faith_allows_marriage_consanguinity_trigger` 已移除，原版改用 `rite_allows_marriage_consanguinity_trigger`），本 mod 同步了相关自行实现触发器；婚舰通用库 1.20 更新后政体旗标拼写为 `government_uses_gangqu_bureaucracy`、誓约交互为 `shiyue_three_party_interaction`，均已同步。前置库（二向箔核心库 / 婚舰通用库 / 幻萌入侵）本身已适配 1.20，请保持其为最新版
- 不修改原版婚姻互动本体，兼容性较好
- **「召唤婚舰参战」是全新交互（`waifu_call_to_war_interaction`），不覆盖 `call_ally_interaction` / `call_house_member_to_war_interaction` / `call_dynasty_member_to_war_interaction` 中的任何一个，也复用了原版 UI，与其他 mod 冲突风险极低**
- 「纸片人 AI 同性婚配」同样是**全新交互**（`ai_waifu_marry_interaction`，隐藏、仅 AI 使用），零覆盖、零冲突；被该交互撮合的婚姻完全落在「双方都是纸片人」的范围，因此原版/其他 mod 的婚姻事件链不会对其误判拆解
- 若其他 mod 也覆盖 `marriage_interaction_valid_target_trigger`、`allowed_to_marry_same_sex_trigger`、5 个纳妾触发器（`can_take_as_concubine_character_trigger` / `can_become_concubine_of_character_trigger` / `can_become_concubine_of_character_valid_trigger` / `can_be_offered_as_concubine_to_character_trigger` / `make_concubine_is_valid_trigger`）或 `marriage_ai_accept_fertility_modifier`，需手动合并
- `on_marriage` / `on_concubinage` 保底钩子是追加式注册，与原版及其他 mod 的已婚角色挂钩可以共存
- 后果说明：被兜底钩子解除的混合婚姻走原版 `divorce` 效果，可能短暂产生婚姻相关副作用（记忆、好感修正）后立即清除，属预期行为
- 本 mod 文件名以 `w` 开头，字母序靠后，会覆盖同名触发器的其他定义（如 `free_marriage`）
- 若启用「幻萌入侵」mod，请将本 mod 置于其**下方加载**，否则本 mod 对顶部圆圈/交互的覆盖无效（本 mod 不依赖幻萌入侵，未加载时其余功能照常）
- **功能 9 / 10 的钩子全部是「追加 `on_actions` 列表」**（`on_title_gain` / `on_vassal_gained` / `yearly_playable_pulse`），不覆盖任何 on_action 文件，因此与幻萌入侵及其他 mod 的同类钩子可以共存
- 功能 9 只在**头衔易手的那一瞬间**判断一次，因此不会与其它 mod 的继承逻辑冲突；功能 10 只改封建契约的一个勾选项，且每个角色只自动改一次
