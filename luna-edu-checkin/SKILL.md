---
name: luna-edu-checkin
description: Luna 教育打卡微信小程序全流程开发 SOP。适用于：为教育机构（英语、阅读、才艺等）开发学生打卡+教师点评微信小程序，包含产品方案设计、图标与设计规范、技术架构、云开发配置、常见坑点规避、测试与发布全流程。
---

# Luna 教育打卡小程序开发 SOP

本 Skill 沉淀了 RAZ 阅读森林打卡小程序的完整开发经验，覆盖从 0 到上线的全流程最优实践。

---

## 一、产品方案设计 SOP

### 1.1 角色与核心流程

教育打卡小程序标准角色为两端：**学生端**和**教师端**。

| 角色 | 核心流程 |
|---|---|
| 学生 | 微信登录 → 选择/上传打卡内容（视频/图片/音频）→ 填写书目/等级 → 提交 → 查看反馈 |
| 教师 | 微信登录 → 查看待点评列表 → 播放视频 → 打星+标签+文字/语音点评 → 提交 → 查看班级数据 |

### 1.2 必备功能清单

**学生端：**
- 首页（打卡日历/连续天数/积分/徽章）
- 书架（历史打卡记录）
- 上传打卡（视频选择/录制 + 书目信息）
- 消息（教师点评通知）
- 我的（个人信息/班级/退出）

**教师端：**
- 任务大厅（待点评列表 + 已点评列表 + 班级筛选）
- 班级管理（创建班级/邀请码/查看学生）
- 我的（统计数据/退出）

### 1.3 数据库集合设计（云开发 CloudBase）

```
users         - openid, role, nickname, avatarUrl, classId, totalCheckins, currentStreak, maxStreak, totalPoints, unlockedBadges
classes       - name, teacherOpenid, inviteCode, defaultLevel, studentIds
checkins      - openid, userId, classId, fileID, level, bookTitle, checkinDate, status(pending/reviewed), stars, tags, textFeedback, voiceFeedbackFileID, createdAt, reviewedAt
notifications - toOpenid, type(new_checkin/review_done), checkinId, createdAt, sent
```

---

## 二、图标与视觉设计规范

### 2.1 TabBar 图标规范

- **尺寸**：81×81px（微信官方推荐），导出 PNG，背景透明
- **格式**：每个 tab 需两张：`xxx.png`（未选中，灰色 `#AAAAAA`）和 `xxx-active.png`（选中，主题色）
- **风格**：线性图标，描边 2px，圆角统一
- **命名**：`home.png / home-active.png`，`bookshelf.png / bookshelf-active.png` 等

### 2.2 颜色规范

```
主色（学生端）：#4CAF50（绿色，代表成长）
主色（教师端）：#1976D2（蓝色，代表专业）
辅助色：#FF9800（橙色，用于提醒/积分）
背景色：#F5F7FA
卡片背景：#FFFFFF
文字主色：#222222 / 副色：#666666 / 辅助：#AAAAAA
```

### 2.3 布局规范（关键，避免被 TabBar 遮挡）

```css
/* 页面底部占位 */
.safe-bottom { height: calc(env(safe-area-inset-bottom) + 180rpx); }

/* 固定在底部的按钮 */
.fixed-btn { bottom: calc(env(safe-area-inset-bottom) + 120rpx); }

/* 底部弹窗内边距 */
.modal-box { padding-bottom: calc(env(safe-area-inset-bottom) + 130rpx); }
```

---

## 三、技术架构

### 3.1 项目结构

```
miniprogram/
├── app.js / app.json / app.wxss
├── custom-tab-bar/          ← 自定义 TabBar 组件（必须）
├── components/
│   └── privacy-popup/       ← 隐私授权弹窗（发布前必须）
├── pages/
│   ├── login/
│   ├── student/             ← home / bookshelf / upload / messages / profile
│   └── teacher/             ← task-hall / class-manage / review / profile
└── utils/
    ├── cloud.js             ← 云函数调用封装
    └── util.js

cloudfunctions/
├── login/                   ← 登录/注册
├── uploadVideo/             ← 提交打卡记录
├── submitReview/            ← 教师点评
├── sendSubscribeMsg/        ← 订阅消息推送
└── adminTools/              ← 开发测试工具（切换角色/删除数据）
```

### 3.2 自定义 TabBar 四大坑点

**坑 1：必须用 `<view>` 而非 `<cover-view>`**
`cover-view` 不支持 `display: flex`，布局完全失效。

**坑 2：每个 TabBar 页面的 `onShow` 必须调用 `setSelected`**
```js
onShow() {
  try {
    const tabBar = this.getTabBar();
    if (tabBar) tabBar.setSelected(/* index */);
  } catch (e) {}
}
```

**坑 3：TabBar 组件初始化时同步 role**
```js
lifetimes: {
  attached() {
    const role = getApp().globalData.role || 'student';
    this.setData({ role });
  }
}
```

**坑 4：`app.json` 的 tabBar list 需列出所有 TabBar 页面**（两端合计），实际显示由组件根据 role 控制。

### 3.3 登录流程关键点

- **禁止使用 `wx.getUserProfile`**（已废弃，新版基础库抛 undefined 异常）
- 直接调云函数获取 openid，新用户展示注册表单
- 缓存校验必须验证 role 合法性：

```js
// app.js onLaunch
const cached = wx.getStorageSync('userProfile');
if (cached?.openid && (cached.role === 'student' || cached.role === 'teacher')) {
  this.globalData.userProfile = cached;
  this.globalData.role = cached.role;
} else if (cached) {
  wx.removeStorageSync('userProfile'); // 清除无效缓存，防止登录卡死
}
```

### 3.4 视频上传关键点

- 使用 `wx.chooseMedia`（不用已废弃的 `wx.chooseVideo`）
- **禁止在 `app.json` 添加 `"__usePrivacyCheck__": true`**（体验版也会被拦截）
- 正式发布前需在公众平台后台配置隐私保护指引（见第五节）

---

## 四、开发测试 SOP

### 4.1 多角色测试方案

在两端"我的"页面加入"开发测试工具"区域（黄色虚线框，仅测试期间显示）：
- **切换到教师/学生端**：调 `adminTools` 云函数修改数据库 role，清除缓存，重定向
- **删除我的打卡记录**：清空当前账号打卡数据，重置积分/连续天数
- **删除全部打卡数据**（教师端）：清空所有打卡记录，有二次确认弹窗

### 4.2 教师端看不到学生数据排查

**最常见原因**：学生 `classId` 为 null，教师端查询只查 `classId in [...]`。

**解决**：教师创建班级 → 学生输入邀请码加入 → 重新上传打卡。

### 4.3 常见报错速查

| 报错 | 原因 | 解决 |
|---|---|---|
| 启动时 `Uncaught (in promise) undefined` | `wx.getUserProfile` 废弃 / 缓存 role 无效 | 移除该 API；加缓存合法性校验 |
| 真机选视频失败 | 后台未配置隐私保护指引 | 公众平台配置"选中的照片或视频" |
| `requiredPrivateInfos[0]` 启动失败 | `app.json` 填了不合法的隐私接口名 | `chooseMedia` 不在白名单，删除该声明 |
| TabBar 图标不显示/不高亮 | 用了 `cover-view` 或未调 `setSelected` | 换 `view`；各页面 `onShow` 加 `setSelected` |
| 页面内容被 TabBar 压住 | 底部 padding 不足 | 加 `calc(env(safe-area-inset-bottom) + 180rpx)` |
| 登录按钮没反应 | 缓存 role 为 null，跳转失败卡死 | 清除小程序缓存；加缓存合法性校验 |

---

## 五、发布前检查清单

- [ ] `app.js` 中 `YOUR_ENV_ID` 替换为真实云开发环境 ID
- [ ] `project.config.json` 中 `appid` 替换为真实 AppID，无重复 key
- [ ] 公众平台后台配置《用户隐私保护指引》（选中的照片或视频、摄像头）并审核通过
- [ ] 所有云函数已上传部署（含 `adminTools`）
- [ ] 图片资源已压缩（大图建议放云存储）
- [ ] 移除或隐藏"开发测试工具"区域
- [ ] 真机测试学生端：登录 → 加入班级 → 上传打卡 → 查看反馈
- [ ] 真机测试教师端：登录 → 创建班级 → 点评打卡 → 查看统计

---

详细数据库字段设计见 `references/database-schema.md`，云函数接口文档见 `references/cloud-functions.md`。
