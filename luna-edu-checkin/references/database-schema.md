# 数据库集合字段详细设计

## users 集合

| 字段 | 类型 | 说明 |
|---|---|---|
| _id | string | 云数据库自动生成 |
| openid | string | 微信 openid，唯一标识 |
| role | string | `'student'` 或 `'teacher'` |
| nickname | string | 用户昵称 |
| avatarUrl | string | 头像 URL（云存储 fileID 或网络 URL） |
| classId | string/null | 学生所属班级 ID；教师为 null |
| totalCheckins | number | 累计打卡次数 |
| currentStreak | number | 当前连续打卡天数 |
| maxStreak | number | 历史最长连续天数 |
| totalPoints | number | 累计积分 |
| unlockedBadges | array | 已解锁徽章列表，如 `['week7', 'month1']` |
| createdAt | date | 注册时间 |
| updatedAt | date | 最后更新时间 |

## classes 集合

| 字段 | 类型 | 说明 |
|---|---|---|
| _id | string | 班级 ID |
| name | string | 班级名称，如"三年级二班" |
| teacherOpenid | string | 创建教师的 openid |
| inviteCode | string | 6 位邀请码，学生加入用 |
| defaultLevel | string | 学生默认等级，如 `'Level 0'` |
| studentIds | array | 学生 openid 列表 |
| createdAt | date | 创建时间 |

## checkins 集合

| 字段 | 类型 | 说明 |
|---|---|---|
| _id | string | 打卡记录 ID |
| openid | string | 学生 openid |
| userId | string | 学生 users._id |
| classId | string/null | 所属班级 ID（无班级为 null） |
| fileID | string | 云存储视频 fileID |
| level | string | 阅读等级，如 `'Level A'` |
| bookTitle | string | 书目名称 |
| checkinDate | string | 打卡日期，格式 `'YYYY-MM-DD'` |
| status | string | `'pending'`（待点评）或 `'reviewed'`（已点评） |
| stars | number/null | 教师评星 1-5，未点评为 null |
| tags | array | 教师标签，如 `['发音准确', '流利']` |
| textFeedback | string | 教师文字点评 |
| voiceFeedbackFileID | string/null | 教师语音点评云存储 fileID |
| createdAt | date | 提交时间 |
| reviewedAt | date/null | 点评时间 |

## notifications 集合

| 字段 | 类型 | 说明 |
|---|---|---|
| _id | string | 通知 ID |
| toOpenid | string | 接收方 openid |
| type | string | `'new_checkin'`（新打卡，通知教师）或 `'review_done'`（点评完成，通知学生） |
| checkinId | string | 关联打卡记录 ID |
| read | boolean | 是否已读 |
| createdAt | date | 创建时间 |
| sent | boolean | 订阅消息是否已发送 |
