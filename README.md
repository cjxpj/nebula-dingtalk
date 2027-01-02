# 钉钉机器人

钉钉 Stream 模式长连接 → 消息分发 → 执行账号词库 → 回复；支持扫码一键创建应用、多账号与面板管理。

- 版本：1.0.13
- 适配：星云引擎适配版本 8（引擎词库 API 代次；不一致会提示更新库或引擎）
- 地址：`github.com/cjxpj/nebula-dingtalk`
- 许可：MIT

## 功能特性

- **Stream 长连接**：钉钉 Stream 模式收消息 → 消息分发 → 执行账号词库 → 回复
- **扫码一键创建**：面板扫码申请设备码与授权二维码，自动回填 `ClientID` / `ClientSecret` 并启用
- **多账号即时生效**：改凭据自动重连、关启用立即断开、只改备注不打断连接
- **群 / 用户双列表**：记录群聊与单聊用户，逐个或一键启停，新记录默认开关可配
- **词库热管理**：`dic/*.n` 列表、右键编辑删除、开关即时生效
- **骨架自愈**：账号配了词库后自动补齐 `dic/` 与 `admin.txt`，已存在目录不碰

## 安装

面板「库管理」搜索安装本库，然后在词库中引入：

```n
$引入 钉钉机器人$
```

库 `[f]初始化` 时按配置注册面板事件并启动各账号的 Stream 长连接；安装或运行期引入后即时生效。

## 配置

账号节名是 `钉钉` / `钉钉2` / `钉钉3` / …，位于 `private/system/config/钉钉.yaml`：

```yaml
钉钉:
  启用: true
  词库: private/bot/dingtalk
  ClientID: <ClientID>
  ClientSecret: <ClientSecret>
  备注: 我的机器人
  调试打印: false
  默认群启用: true
  默认用户启用: true
```

| 键 | 含义 |
| --- | --- |
| `启用` | `true` 才建立 Stream 连接并处理消息 |
| `词库` | 账号词库目录：执行 `dic/**.n`，并遍历宿主下发的外部词库 |
| `ClientID` / `ClientSecret` | 钉钉开放平台企业内部应用凭据（旧称 AppKey / AppSecret） |
| `备注` | 面板展示名称（留空显示 ClientID） |
| `调试打印` | 输出收发报文与连接明细 |
| `默认群启用` | 新记录到的群聊默认是否启用（默认 `true`） |
| `默认用户启用` | 新记录到的单聊用户默认是否启用（默认 `true`） |

账号配了 `词库` 后，服务启动 / 面板保存时会补齐骨架：`<词库>/dic` 不存在时创建并写入 `资源/钉钉默认词库.n`；词库根目录原本不存在时补空 `admin.txt`。已存在的目录完全不碰。

面板左侧「设置 → 对接机器人 → 钉钉」支持多账号管理与即时生效：修改 `ClientID` / `ClientSecret` 会重新申请连接凭证并重连；关闭「启用」立即断开 Stream 连接；只改备注不会打断连接。

点击右上角「添加」可在「手动填写 / 扫码一键添加」间切换：「扫码一键添加」会向钉钉申请设备码与授权二维码，用手机钉钉扫码并在钉钉页面创建或绑定机器人后，自动回填 `ClientID` / `ClientSecret`、创建账号并自动启用。

面板内可在「机器人 / 词库 / 群列表 / 用户列表」标签间切换，右上角下拉框可指定当前查看的机器人：
- 「词库」：列出 `<词库>/dic` 下 `.n` 文件，右键（手机长按）可编辑或删除；开关即时生效，状态存 `<词库>/词库开关.json`。
- 「群列表」：记录收到消息的群聊（`conversationId` / 群名），可手动添加 / 删除、逐个或一键启用 / 关闭，状态存 `<词库>/群开关.json`。
- 「用户列表」：记录单聊用户（staffId / 昵称），可手动添加 / 删除、逐个或一键启用 / 关闭，状态存 `<词库>/用户开关.json`。

## 用户词库变量

```n
%来源%                    // 群聊 / 私聊
%群号%                    // 群聊会话 ID（conversationId）
%会话ID% %会话名%
%用户% %用户ID% %QQ% %qq% // 发送者 staffId（取不到回退 senderId）
%昵称%                    // 发送者昵称
%主人%                    // admin.txt 命中，否则 null
%robot% %robot_appid%     // robotCode / ClientID
%机器人%                  // robotCode
%MsgId% %消息ID%          // 当前消息 ID
%消息类型%                // text / richText / picture / audio / video / file 等
%附件%                    // 附件下载码数组 JSON（图片 / 富文本图片）
%图片下载码% %媒体下载码% %文件名% %语音识别%
%isAdmin% %会话Webhook% %事件类型%
%钉钉当前节% %钉钉当前词库%
```

群聊触发前会自动去掉开头连续的 `@提及`。完整触发词与变量见本库 `管理面板/文档/变量.md`。

## 回复与主动发送

正文直接输出会自动作为回复；需要 Markdown 或主动发送时使用裸名函数：

```n
$发送文本 你好$
$发送MD "# 标题\n内容"$
$群单发 钉钉 <conversationId> 主动消息$
$私聊 钉钉 <staffId> 主动消息$
$群单发MD 钉钉 <conversationId> "# 标题\n内容" 标题$
$私聊MD 钉钉 <staffId> "# 标题\n内容" 标题$
$调用 3000 延迟触发词$
```

被动回复优先走消息附带的 `sessionWebhook`；Webhook 过期或失败时回退钉钉开放平台主动发送接口（需要应用已发布且具备对应权限）。主动发送需应用具备机器人消息权限，群聊目标为 `conversationId`，单聊目标为 `staffId`。

## 面板事件

| 事件 | 说明 |
| --- | --- |
| `dingtalk_status` | 各账号启用、连接、词库、最近事件与错误 |
| `dingtalk_sandbox_run` | 合成消息执行词库，捕获回复内容 |
| `dingtalk_reload` | 按新配置重载账号 |
| `dingtalk_funcs` | 列出词库触发词 / 函数清单 |
| `dingtalk_dic_list` / `dingtalk_dic_toggle` / `dingtalk_dic_delete` | 账号词库文件列表、启停与删除 |
| `dingtalk_group_list` / `dingtalk_group_toggle` / `dingtalk_group_toggle_all` / `dingtalk_group_add` / `dingtalk_group_del` / `dingtalk_group_default_set` | 群聊列表与开关 |
| `dingtalk_user_list` / `dingtalk_user_toggle` / `dingtalk_user_toggle_all` / `dingtalk_user_add` / `dingtalk_user_del` / `dingtalk_user_default_set` | 单聊用户列表与开关 |
| `dingtalk_qr_create` | 申请扫码创建应用任务，返回 `device_code` / `qrcode` / `matrix` / `interval` |
| `dingtalk_qr_poll` | 轮询扫码结果（`{"device_code":"…"}`），返回 `pending` / `expired` / `created`，`created` 时带 `client_id` / `client_secret` |

## 数据目录

```text
private/bot/dingtalk/                     # 默认账号词库目录
private/bot/dingtalk/dic/                 # 账号词库文件（*.n）
private/bot/dingtalk/词库开关.json        # 词库启用开关表
private/bot/dingtalk/群开关.json          # 群聊启用开关表
private/bot/dingtalk/群信息.json          # 群名称缓存
private/bot/dingtalk/用户开关.json        # 单聊用户启用开关表
private/bot/dingtalk/用户信息.json        # 用户昵称缓存
private/system/config/钉钉.yaml           # 钉钉 / 钉钉2 / … 账号配置
```

## 子包 / 模块

| 路径 | 说明 |
| --- | --- |
| `配置/入口.n` | 数据根、配置读取、默认词库目录 |
| `协议/入口.n` | Stream 连接、ACK 回执、消息分发、回复与主动发送 |
| `令牌.n` | accessToken 获取与缓存 |
| `状态.n` | 模块状态表与账号实例表（`上线` / `下线` / `机器人键`） |
| `接口/入口.n` | 类 `钉钉官方` 的构造、账号查询、发送函数 |
| `机器人函数.n` | 带 `@$机器人函数$` 的账号词库裸名函数（分发链路自动注入） |
| `回调.n` | 延迟回调执行 |
| `入口.n` / `注册管理面板.n` | 账号应用 / 重载 / 停止与面板事件入口 |

## 许可

MIT，详见 [LICENSE](LICENSE)。
