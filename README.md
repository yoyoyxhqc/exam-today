# 今日报名考

![今日报名考图标](icon-512.png)

**在线体验（网页版）**：[taozhi.us.ci/tools/exam](https://taozhi.us.ci/tools/exam/) · [GitHub Pages 镜像](https://yoyoyxhqc.github.io/exam-today/) · [安卓 APK 下载](https://github.com/yoyoyxhqc/exam-today/releases/latest)

一个单文件、零后端的考试报名信息聚合工具：把 66 项常见考试的报名时间、考试时间、报考条件、科目、费用、准考证与成绩节点整理在一页里，按最近节点排序，附官方来源链接。

![首页](screenshots/home.png)
![详情与省级窗口](screenshots/detail.png)
![缴费状态](screenshots/status.png)
![纠错表单](screenshots/fix.png)

## 功能

- 66 项考试，按最近节点排序，分类筛选（学历 / 职业资格 / 公务员事业单位 / 语言 / 财会 / 金融 / 教师 / 计算机 / 医学 / 工程 / 建筑 / 消防等）
- 每项详情展开：报考条件、科目、费用、准考证、成绩与四节点时间线，附官方来源
- 所在省份选择：详情显示本省报名窗口（已录入的省份），未录入显示「待公告，先看全国参考」，不推算日期
- 我的状态标记：未报名 / 已报名未缴费 / 已缴费，顶部汇总已报名与待缴费数量
- 本地档案：常用报名资料只填一次，一键复制到官方报名页；按学历、年龄、地区推荐；节点清单
- 信息纠错入口：预填邮件或一键复制纠错文本
- 提醒开关、分享文案复制
- 手机 / 平板 / 电脑多端适配，横屏与系统字体放大可用

## 本地打开

直接双击 `index.html` 即可，全部功能可用（数据内嵌，无需联网、无需服务器）。
也可以用任意静态托管（GitHub Pages、Cloudflare Pages 等）部署根目录的 `index.html`。

## 安卓便携 APK

`android/` 是最小 WebView 壳工程（包名 `com.taozhi.examtoday`），把同一份 `index.html` 打进 assets，离线可用；外链跳系统浏览器。
GitHub Actions 工作流 `.github/workflows/build-apk.yml` 会在 push / tag 时自动构建 APK 并上传为 artifact，下载后可直接安装（debug 签名，适合自用与内测；正式上架应用商店需换成自己的发布签名）。

本地构建（需 JDK 17 与 Android SDK）：

```bash
cd android
gradle assembleRelease
# 产物：app/build/outputs/apk/release/app-release.apk
```

## 数据说明与免责

- 考试数据核实于 2026 年 12 月 22 日，每项附来源链接；报名与考试时间每年都会变，**一切以官方公告为准**。
- 本工具只做信息整理，**不代报名、不代扣费**；最终报名与缴费请本人在官方站完成，谨防代报名诈骗。
- 省级报名窗口只录入已核实的条目，未录入的省份不推算日期。

## 纠错

发现信息有误，可用页面内的「信息有误？纠错」入口，或直接提 Issue，注明哪项考试、哪处有误、正确信息与官方链接。
页面内纠错邮件默认发往维护者邮箱 `hyyanchen@gmail.com`；fork 自用时请在 `index.html` 里搜索 `mailto:` 改成你自己的邮箱。

## 隐私

- 无后端、无账号、无统计、无第三方脚本。
- 档案、省份、状态标记、提醒全部只存浏览器 / WebView 本地（localStorage），不上云。
- 纠错表单不收集姓名、电话、证件号等个人信息。

## 许可证

MIT，见 [LICENSE](LICENSE)。
