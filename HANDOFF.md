# 交接说明：寿星装备终端（生日愿望清单网站）

写给接手这个项目的 agent。先完整读完这份文档，再动代码。

## 这是什么

一个生日愿望清单网站。大约 11 个好朋友打开链接、输入昵称，然后认领想送的礼物，系统会防止两个人送同一件。
- 生日聚会：**12 月 19 日（暂定），地点待定**。网站要在这之前上线。
- 风格：黑客终端 + 游戏装备栏，配色是**蓝色和橙色**。设计已经定稿，不要自己改风格。

## 现在的状态

**已完成**
- `index.html`：整个网站，单文件，没有构建步骤。
- 后端用 **Firebase Firestore + 匿名登录**。代码和安全规则都写好了，在本机用 Firebase 模拟器测试通过。
- 本地 git 仓库已经初始化，有一个初始提交，**还没有推送到 GitHub**。

**还没做（接下来的工作）**
1. Firebase 登录：`firebase login`。**必须由用户本人在浏览器里登录 Google 账号**，agent 不要替他输入密码。
2. 创建 Firebase 项目，并完成配置（命令见下文）。
3. 把 Firebase Web 配置填进 `index.html`。
4. 在用户的 GitHub 账号 **zymzwj** 下建公开仓库，推送代码，开启 GitHub Pages。电脑上的 `gh` 已经登录这个账号。
5. 在线上网站把认领流程完整测一遍。
6. 测试完，清空测试时产生的认领和动态记录，再把链接交给用户。

## 部署步骤

在这个文件夹里执行。Firebase CLI 可以用 `npx firebase-tools`。

```bash
npx firebase-tools login                       # 用户本人操作
npx firebase-tools projects:create bday-loot-<随机后缀> --display-name "Birthday Loot"
npx firebase-tools use <项目ID>
npx firebase-tools apps:create web birthday-loot
npx firebase-tools apps:sdkconfig web <appId>  # 输出 firebaseConfig 对象
npx firebase-tools firestore:databases:create "(default)" --location=nam5
npx firebase-tools deploy --only firestore:rules,auth   # 部署规则，并开启匿名登录
```

拿到配置后，把 `index.html` 里的 `const FIREBASE_CONFIG={/*FIREBASE_CONFIG*/};` 换成上面输出的对象（apiKey、authDomain、projectId、appId 等）。这些是公开的 Web 配置，可以放进公开仓库。

```bash
gh repo create birthday-loot --public --source . --push
gh api -X POST repos/zymzwj/birthday-loot/pages -f "source[branch]=main" -f "source[path]=/"
```

网址会是 `https://zymzwj.github.io/birthday-loot/`，第一次部署要等一两分钟才能打开。

如果匿名登录报错，或者 `deploy --only auth` 没能开启匿名登录：在 Firebase 控制台 → Authentication → Sign-in method 里开启 Anonymous，并在 Settings → Authorized domains 里加上 `zymzwj.github.io`。

## 架构

- 页面用 ES module 从 gstatic CDN 加载 Firebase JS SDK 11.10.0。
- 在 `localhost` 或 `127.0.0.1` 打开时，自动连接本地模拟器：Auth 用 9199 端口，Firestore 用 8089 端口（8080 被这台电脑上别的程序占了）。其他域名连接真实项目。
- 每个访客进来时自动匿名登录，拿到一个设备 uid。昵称只存在浏览器的 localStorage（键名 `bday-nick`）。

### 数据结构

- `claims/{id}`：`{uid, item, owner, ts}`。**昵称就是账号**：`owner` 是去掉首尾空格并转小写的昵称，同一个昵称在任何设备上都能看到并取消自己的认领。卡片上仍然不显示是谁认领的。
  - 单件礼物（buffalo、monkey、glencairn、bartools、ice）：文档 id 就是礼物 id，所以只能有一个人认领。
  - 可多人加入的（claude、mystery 神秘礼物）：文档 id 是 `礼物id__owner`，每个昵称只能加入一次。
- 改昵称：右上角“改昵称”弹窗，提示侮辱性昵称会被封号。改名会把该昵称的认领转到新昵称：单件礼物原地更新 owner，多人礼物删掉旧文档、按新 id 重建；同时写一条 `旧名 改名为 新名` 动态。新昵称不能和现有认领或动态里出现过的昵称重复。规则里 claims 允许 update，但只能改 owner 和 uid。
- `log/{auto}`：`{nick, verb, what, ts}`，底部的动态记录，只能新增，不能修改。

### 安全规则（firestore.rules）

- 创建认领时 uid 必须是自己；删除只要求已登录，因为输入同一个昵称就算同一个人。
- 礼物 id 写死在规则里。**在 `index.html` 的 ITEMS 里增删礼物时，必须同步修改 `firestore.rules` 并重新部署规则**，否则新礼物没法认领。
- 动态记录：昵称 1 到 16 个字；动作只能是固定的几种；礼物名最多 40 个字；时间戳必须是服务器时间。
- 这些规则已在模拟器里测过：抢别人已认领的单件、删除别人的认领、伪造 uid、写入不存在的礼物、超长昵称、修改动态记录，全部被拒绝。

## 用户的偏好（必须遵守）

- 礼物卡片上**不显示是谁认领的**，保持匿名。昵称只出现在底部的动态记录里。
- 朋友登录时输入**昵称，不要真名**。
- 页面上**不写预算**，也**不写参加人数**。
- 金色流光动画只用在库里球衣（超级金色传说）上。
- 登录页背景是蓝色 0/1 数字雨：数字落下后不变化，要密集。
- 寿星模式已按用户要求删除，不要再加回来。

## 礼物清单里还没定的内容

- 库里球衣：款式（主场、客场或城市版）和尺码
- 聚会地点
- 调酒工具套装、冰球模具、YETI Colster 的购买链接（可以不加）
- Anker 快充头的链接现在是 Target 搜索页，不是具体商品页

## 本地测试

```bash
npx firebase-tools@13 emulators:start --only auth,firestore --project demo-bday   # 这台电脑的 Java 是 17，新版 CLI 的模拟器需要 Java 21
python3 -m http.server 5055 --bind 127.0.0.1
```

然后打开 http://localhost:5055 。用 `127.0.0.1:5055` 再开一个标签页，就能模拟第二个朋友，两个地址的浏览器存储是分开的。

## 已知限制

朋友如果清空浏览器数据或者换了设备，就没法取消之前的认领了。可以在 Firebase 控制台里手动删掉那条 `claims` 文档。
