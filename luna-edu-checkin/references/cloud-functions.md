# 云函数接口文档

## login

**触发时机**：用户登录或注册时调用。

**入参：**
```js
{
  userInfo: {
    nickname: string,   // 新用户注册时填写
    role: string,       // 'student' 或 'teacher'
    inviteCode: string  // 学生加入班级用（可选）
  }
}
```

**返回值：**
```js
{
  isNewUser: boolean,
  openid: string,
  profile: {           // 已有用户返回
    openid, role, nickname, avatarUrl, classId,
    totalCheckins, currentStreak, totalPoints, unlockedBadges
  }
}
```

**逻辑：**
1. `wx.cloud.callFunction` 内部自动获取 openid
2. 查 users 集合，找不到则创建新用户
3. 新用户且有 inviteCode，则查 classes 集合，找到后将 openid 加入 `studentIds`，更新用户 `classId`

---

## uploadVideo

**触发时机**：学生提交打卡时调用（视频已上传云存储后）。

**入参：**
```js
{
  fileID: string,      // 云存储视频 fileID
  level: string,       // 阅读等级
  bookTitle: string,   // 书目名称
  checkinDate: string  // 'YYYY-MM-DD'
}
```

**返回值：**
```js
{
  success: boolean,
  checkinId: string,
  points: number,       // 本次获得积分
  newBadges: array,     // 新解锁徽章
  currentStreak: number
}
```

**逻辑：**
1. 写入 checkins 集合，status = 'pending'
2. 更新 users 的 totalCheckins、currentStreak、totalPoints
3. 检查徽章解锁条件（7天/30天/100次等）
4. 写入 notifications，触发订阅消息推送给教师

---

## submitReview

**触发时机**：教师提交点评时调用。

**入参（action: 'getTaskList'）：**
```js
{ action: 'getTaskList', classId: string }  // classId 可选，不传则查所有班级
```

**返回值：**
```js
{
  pending: [ checkin + userInfo ],   // 待点评列表
  reviewed: [ checkin + userInfo ]   // 已点评列表
}
```

**入参（action: 'submitReview'）：**
```js
{
  action: 'submitReview',
  checkinId: string,
  stars: number,           // 1-5
  tags: array,             // ['发音准确', '流利', ...]
  textFeedback: string,
  voiceFeedbackFileID: string  // 可选
}
```

**返回值：**
```js
{ success: boolean }
```

---

## adminTools（仅开发测试用）

**入参（action: 'switchRole'）：**
```js
{ action: 'switchRole', targetRole: 'student' | 'teacher' }
```

**入参（action: 'deleteMyCheckins'）：**
```js
{ action: 'deleteMyCheckins' }
```

**入参（action: 'deleteAllCheckins'）：**
```js
{ action: 'deleteAllCheckins' }  // 需要教师权限
```

> **注意**：发布前应限制 adminTools 的访问权限，或直接在前端隐藏入口。

---

## sendSubscribeMsg

**触发时机**：由其他云函数内部调用，不由前端直接调用。

**入参：**
```js
{
  toOpenid: string,
  templateId: string,   // 订阅消息模板 ID
  page: string,         // 跳转页面路径
  data: object          // 模板数据
}
```
