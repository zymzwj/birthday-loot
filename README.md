# 寿星装备终端

生日愿望清单。朋友输入昵称后认领礼物，系统会防止重复认领。

- `index.html`：整个网站，由 GitHub Pages 托管
- `firestore.rules`：数据库规则。认领是匿名的；单件礼物只能有一个人认领；只能取消自己的认领；动态记录只能新增，不能修改
- `firebase.json`：Firestore 规则和匿名登录配置

部署规则：`firebase deploy --only firestore:rules,auth`
