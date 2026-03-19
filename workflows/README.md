# SEO博客自动化工作流 - 使用文档

## 目录
1. [工作流概述](#1-工作流概述)
2. [快速开始](#2-快速开始)
3. [环境配置](#3-环境配置)
4. [API调用示例](#4-api调用示例)
5. [工作流节点说明](#5-工作流节点说明)
6. [知识库管理（Notion）](#6-知识库管理notion)
7. [WordPress配置](#7-wordpress配置)
8. [故障排除](#8-故障排除)

---

## 1. 工作流概述

### 1.1 工作流流程

```
用户输入 → 话题生成 → 文章写作 → Notion知识库检索 → 内链外链优化 → WordPress发布 → Notion存档
```

### 1.2 核心功能

| 功能 | 说明 |
|------|------|
| 话题生成 | 基于SEO关键词AI生成3-5个具有搜索潜力的博客话题 |
| 文章写作 | 按提示词写作2000-3000字SEO优化文章 |
| 知识库检索 | 从Notion检索历史文章用于内链优化 |
| 内链优化 | 自动将占位符替换为Notion知识库中的相关文章链接 |
| 外链优化 | 自动添加高权重权威外链 |
| 自动发布 | 通过WordPress REST API自动发布 |
| 存档更新 | 将新文章信息写入Notion知识库 |

---

## 2. 快速开始

### 2.1 选择工作流版本

本项目提供两个版本的工作流：

| 版本 | 文件 | 知识库 | 适用场景 |
|------|------|--------|----------|
| **Notion版（推荐）** | `seo-blog-workflow-notion.json` | Notion | 方便可视化查看和手动管理 |
| 文件版 | `seo-blog-workflow.json` | JSON文件 | 简单部署、无需额外服务 |

### 2.2 导入工作流

1. 打开n8n控制台
2. 点击左侧菜单 **Workflows**
3. 点击右上角 **Import from JSON**
4. 选择文件 `workflows/seo-blog-workflow-notion.json`（推荐）
5. 点击 **Save**

### 2.3 激活工作流

1. 在工作流页面，点击右下角 **Active** 开关
2. 工作流激活后，Webhook URL将可用

### 2.4 获取Webhook URL

激活工作流后，在Webhook节点可以看到：
```
https://your-n8n-domain.com/webhook/seo-blog-generate
```

---

## 3. 环境配置

### 3.1 Notion配置

#### 3.1.1 创建Notion集成

1. 访问 [Notion Developers](https://www.notion.so/my-integrations)
2. 点击 **New integration**
3. 填写名称（如 `SEO Blog Automation`）
4. 选择对应的Workspace
5. 点击 **Submit** 生成 **Internal Integration Token**

#### 3.1.2 创建知识库数据库

1. 在Notion中创建新页面
2. 选择 **Table** 模板
3. 添加以下列（属性）：

| 列名 | 类型 | 说明 |
|------|------|------|
| Title | 标题 | 文章标题 |
| Summary | 文本 | 文章概述 |
| URL | 网址 | 已发布文章链接 |
| Keywords | 多选 | 关键词标签 |
| Published_Date | 日期 | 发布日期 |
| Word_Count | 数字 | 文章字数 |
| Internal_Links_Count | 数字 | 内链数量 |
| External_Links_Count | 数字 | 外链数量 |
| Article_ID | 数字 | WordPress文章ID |
| Status | 选择 | Published/Draft/Archived |

4. 复制数据库ID（从URL中提取32位字符）

数据库URL格式：
```
https://notion.so/workspace/{database_id}?v={view_id}
```

#### 3.1.3 授权集成访问数据库

1. 打开Notion数据库页面
2. 点击右上角 **...** 菜单
3. 选择 **Connections** → 添加你的集成
4. 确认授权

### 3.2 n8n凭据配置

在n8n中创建以下凭据：

#### Notion API凭据
| 字段 | 值 |
|------|-----|
| Name | `notionApi`（与工作流中引用一致） |
| API Key | 你的Notion Internal Integration Token |

#### 环境变量

| 凭据名称 | 说明 | 示例 |
|----------|------|------|
| `WP_SITE_URL` | WordPress站点URL | `https://yourblog.com` |
| `WP_USERNAME` | WordPress用户名 | `admin` |
| `WP_APP_PASSWORD` | WordPress应用密码 | `xxxx xxxx xxxx xxxx` |
| `WP_PUBLISH_STATUS` | 发布状态 | `publish` 或 `draft` |
| `NOTION_DATABASE_ID` | Notion数据库ID | 32位字符 |

### 3.3 AI模型配置

工作流使用 `@n8n/n8n-nodes-langchain.openAi` 节点，需要配置：

1. 在n8n中创建 **OpenAI API** 凭据
2. 或替换为其他兼容的AI节点（如Claude）

---

## 4. API调用示例

### 4.1 cURL调用

```bash
curl -X POST \
  https://your-n8n-domain.com/webhook/seo-blog-generate \
  -H "Content-Type: application/json" \
  -d '{
    "seo_keyword": "best wordpress hosting 2024",
    "article_prompt": "面向技术小白的详细教程风格",
    "writing_style": "专业技术风格，详细且实用"
  }'
```

### 4.2 Python调用

```python
import requests

url = "https://your-n8n-domain.com/webhook/seo-blog-generate"

payload = {
    "seo_keyword": "best wordpress hosting 2024",
    "article_prompt": "面向技术小白的详细教程风格",
    "writing_style": "专业技术风格，详细且实用"
}

response = requests.post(url, json=payload)
result = response.json()

print(f"文章已发布: {result['published_url']}")
print(f"文章标题: {result['article_title']}")
print(f"Notion知识库已更新: {result['notion_kb_updated']}")
```

### 4.3 请求参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `seo_keyword` | String | **是** | SEO关键词 |
| `article_prompt` | String | 否 | 自定义写作提示词 |
| `writing_style` | String | 否 | 写作风格偏好 |

### 4.4 响应结果

```json
{
  "success": true,
  "message": "文章已成功发布到WordPress并保存到Notion知识库",
  "published_url": "https://yourblog.com/article-slug",
  "article_id": 123,
  "article_title": "2024年最佳WordPress主机推荐指南",
  "notion_kb_updated": true
}
```

---

## 5. 工作流节点说明

### 5.1 节点列表（Notion版本）

| 节点名称 | 类型 | 功能 |
|----------|------|------|
| Webhook Trigger | webhook | 接收POST请求触发工作流 |
| Parse Input Parameters | Code | 解析用户输入参数 |
| Topic Generation AI | AI Agent | 生成SEO话题 |
| Parse Generated Topics | Code | 解析AI话题生成结果 |
| Article Writing AI | AI Agent | 撰写文章 |
| Extract Article Content | Code | 提取文章内容 |
| Search Notion Knowledge Base | Notion | 搜索Notion知识库 |
| Process Search Results | Code | 处理搜索结果 |
| Content Optimization AI | AI Agent | 优化内链外链 |
| Prepare WordPress Data | Code | 准备WordPress数据 |
| Publish to WordPress | HTTP Request | 调用WordPress API |
| Parse WP Response | Code | 解析发布结果 |
| Create Notion KB Entry | Notion | 创建Notion条目 |
| Final Response | Code | 返回最终结果 |

### 5.2 AI节点配置

#### Topic Generation AI
- **模型**: GPT-4
- **温度**: 0.7
- **功能**: 基于关键词生成3-5个话题

#### Article Writing AI
- **模型**: GPT-4
- **温度**: 0.6
- **功能**: 撰写2000-3000字SEO文章

#### Content Optimization AI
- **模型**: GPT-4
- **温度**: 0.3
- **功能**: 替换内链外链占位符

---

## 6. 知识库管理（Notion）

### 6.1 Notion数据库优势

- 可视化查看和管理历史文章
- 方便手动添加、编辑文章记录
- 支持多端同步
- 可添加自定义视图和筛选
- 协作方便

### 6.2 手动添加初始文章

如果Notion知识库为空，工作流会检索不到相关文章（这是正常的）。

如需预填充：

1. 打开Notion数据库页面
2. 点击 **New** 按钮添加新行
3. 填写各列信息
4. 保存

### 6.3 知识库检索逻辑

- 基于 **Keywords** 多选列进行搜索
- 返回最相关的文章（最多10条）
- 进一步按相关性评分排序取前5条
- 用于内链优化

### 6.4 Notion数据库视图建议

建议在Notion中创建以下视图：

| 视图名称 | 筛选条件 | 用途 |
|----------|----------|------|
| All Articles | 无 | 查看全部文章 |
| Published | Status = Published | 查看已发布 |
| By Keyword | 按Keywords分组 | 按关键词浏览 |
| Recent | 按Published_Date排序 | 查看最近发布 |

---

## 7. WordPress配置

### 7.1 启用REST API

WordPress 4.7+ 默认启用REST API。检查：

1. 登录WordPress后台
2. 设置 → 固定链接 → 选择「文章名」或「自定义结构」
3. 确保permalink不是「朴素」

### 7.2 生成应用密码

1. 用户 → 个人资料
2. 找到「应用密码」部分
3. 输入名称（如 `n8n-automation`）
4. 点击「生成密码」
5. 复制生成的应用密码（格式：`xxxx xxxx xxxx xxxx`）

### 7.3 分类和标签（可选扩展）

如需添加分类和标签，需要修改工作流中的 **Publish to WordPress** 节点。

---

## 8. 故障排除

### 8.1 常见错误

| 错误 | 可能原因 | 解决方案 |
|------|----------|----------|
| `401 Unauthorized` | WordPress凭据错误 | 检查用户名和应用密码 |
| `seo_keyword is required` | 缺少必填参数 | 确保POST body包含seo_keyword |
| Notion搜索无结果 | 数据库未授权集成 | 检查集成授权状态 |
| `NOTION_DATABASE_ID` 错误 | 数据库ID格式错误 | 使用32位数据库ID |
| AI返回格式错误 | 模型响应不稳定 | Code节点已有容错处理 |
| Webhook未激活 | 工作流未启用 | 打开工作流并激活 |

### 8.2 Notion常见问题

**Q: Notion集成搜索返回空结果**
A: 检查是否已授权集成访问该数据库

**Q: 如何获取数据库ID**
A: 打开数据库页面，URL中 `notion.so/workspace/{这里有32位字符}?v=`

**Q: Notion API限制**
A: 免费版每分钟60次请求，个人版每分钟120次，通常足够

### 8.3 调试建议

1. **检查执行历史**: 点击工作流节点查看每个步骤的输入输出
2. **单独测试Notion节点**: 先测试Notion连接是否正常
3. **查看Notion API响应**: 在节点输出中查看原始返回

---

## 附录

### A. 文件结构

```
workflows/
├── seo-blog-workflow.json          # 文件版工作流
├── seo-blog-workflow-notion.json   # Notion版工作流（推荐）
├── README.md                       # 本文档
└── templates/
    ├── knowledge-base.json          # 文件版知识库模板
    ├── notion-database-template.json # Notion数据库模板
    └── ai-prompts.json             # AI提示词配置

docs/
└── SEO-Blog-Automation-Requirements.md  # 需求文档
```

### B. 相关资源

- [n8n官方文档](https://docs.n8n.io/)
- [n8n Notion节点文档](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.notion/)
- [WordPress REST API文档](https://developer.wordpress.org/rest-api/)
- [Notion API文档](https://developers.notion.com/)
- [LangChain n8n节点](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-langchain/)

---

*文档版本: 2.0（Notion支持）*
*最后更新: 2024-03-19*
