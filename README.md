# Luna Skills

Luna 的 [Manus](https://manus.im) Skills 合集，沉淀真实项目开发经验，开箱即用。

## 什么是 Manus Skill？

Skill 是给 Manus AI 用的"经验包"，包含专业领域的 SOP、避坑指南和模板资源。安装后，Manus 在处理相关任务时会自动调用，避免重复踩坑。

## Skills 列表

| Skill | 描述 | 适用场景 |
|---|---|---|
| [luna-edu-checkin](./luna-edu-checkin/) | 教育打卡微信小程序全流程开发 SOP | 为教育机构开发学生打卡+教师点评小程序 |

## 如何使用

### 方式一：在 Manus 中直接安装

1. 下载对应 Skill 目录下的 `.skill` 文件（如有）
2. 在 Manus 对话框中上传该文件，点击"Add to My Skills"

### 方式二：手动安装

1. Clone 本仓库：
   ```bash
   git clone https://github.com/lunali2011/Luna-skills.git
   ```
2. 将对应 Skill 目录复制到你的 Manus Skills 目录：
   ```bash
   cp -r Luna-skills/luna-edu-checkin /home/ubuntu/skills/
   ```

### 方式三：让 Manus 帮你安装

在 Manus 对话中说：
> "帮我安装这个 Skill：https://github.com/lunali2011/Luna-skills/tree/main/luna-edu-checkin"

## 贡献

欢迎提 Issue 或 PR，分享你的 Skill！

---

Made with ❤️ by Luna | Powered by [Manus](https://manus.im)
