# SEO博客自动化工作流 - 需求文档

## 1. 项目概述

### 项目名称
SEO博客自动化发布系统 (SEO Blog Automation Workflow)

### 项目目标
通过n8n工作流自动化完成从SEO关键词输入到WordPress文章发布全流程，包括文章生成、知识库检索、内链外链优化及自动存档。

### 核心价值
- 提高内容生产效率
- 确保文章SEO结构优化
- 自动建立内容资产关联

---

## 2. 功能需求

### 2.1 触发模块 - 关键词输入

**输入参数：**
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| seo_keyword | String | 是 | 用户输入的SEO关键词 |
| article_prompt | String | 否 | 自定义写作提示词（可选覆盖） |

**输入示例：**
```
seo_keyword: "best wordpress hosting 2024"
article_prompt: "面向技术小白的详细教程风格"
```

### 2.2 话题生成模块

**输入：** SEO关键词
**输出：** 3-5个具有搜索潜力的博客话题建议

**判断标准（基于SEO搜索意图）：**
- 信息型搜索意图 (Informational)
- 商业调研型 (Commercial Investigation)
- 交易型 (Transactional) 需谨慎

**输出格式：**
```json
{
  "topics": [
    {
      "title": "2024年最佳WordPress主机推荐指南",
      "search_volume_estimation": "高",
      "competition": "中",
      "primary_keyword": "best wordpress hosting 2024",
      "secondary_keywords": ["cheap wordpress hosting", "managed wordpress hosting"]
    }
  ]
}
```

### 2.3 文章写作模块

**输入：**
- 选定的话题
- 原始SEO关键词
- 写作提示词（可选）

**输出要求：**
- 字数：2000-3000字
- 结构友好（见2.3.1）
- 包含内链占位符和外交占位符

#### 2.3.1 SEO友好文章结构

```html
<article>
  <h1>{文章标题}</h1>

  <div class="article-meta">
    <span>阅读时间: {计算值}分钟</span>
    <span>发布日期: {当前日期}</span>
  </div>

  <div class="table-of-contents">
    <h2>目录</h2>
    <ul>{自动生成的目录结构}</ul>
  </div>

  <div class="introduction">
    <h2>引言</h2>
    {150-300字的引言}
  </div>

  <div class="main-content">
    <h2>{H2大章节}</h2>
    <p>{段落内容}</p>

    <!-- 内链占位符 -->
    <div class="internal-link-placeholder" data-keyword="{相关关键词}">
      [INTERNAL_LINK: {相关历史文章标题}]
    </div>

    <!-- 外链占位符 -->
    <div class="external-link-placeholder" data-authority="high">
      [EXTERNAL_LINK: {高权重外链建议}]
    </div>

    <h3>{H3小节}</h3>
    <p>{详细内容}</p>
  </div>

  <div class="conclusion">
    <h2>总结</h2>
    {总结内容}
  </div>

  <div class="faq-section">
    <h2>常见问题</h2>
    {基于话题生成3-5个FAQ}
  </div>
</article>
```

### 2.4 知识库检索模块

**知识库数据结构（JSON）：**
```json
{
  "knowledge_base": [
    {
      "id": "uuid-1",
      "title": "WordPress主机选择指南",
      "summary": "详细介绍了如何选择适合的WordPress主机...",
      "url": "https://example.com/wordpress-hosting-guide",
      "published_date": "2024-01-15",
      "keywords": ["wordpress hosting", "web hosting"]
    }
  ]
}
```

**检索逻辑：**
1. 提取新文章的目标关键词
2. 在知识库中搜索语义相关或关键词匹配的历史文章
3. 返回最相关的3-5篇文章信息用于内链

**内链插入规则：**
- 当新文章提到与历史文章相关的主题时
- 在适当时机插入内链（自然融入，非堆砌）
- 内链数量建议：每1000字1-3个内链

### 2.5 外链优化模块

**高权重外链来源（示例）：**
- 权威百科（Wikipedia、百度百科）
- 政府/教育机构网站 (.gov, .edu)
- 行业知名媒体
- 相关维基页面

**外链插入规则：**
- 验证外链有效性（避免死链）
- 每篇文章外链数量建议：3-5个
- 优先添加相关性高的外链
- 使用 `rel="noopener noreferrer"` 属性

### 2.6 WordPress发布模块

**发布参数：**
| 参数 | 说明 |
|------|------|
| site_url | WordPress站点地址 |
| username | API用户名 |
| password | API应用密码 |
| title | 文章标题 |
| content | 文章完整内容 |
| status | publish/draft/private |
| categories | 分类ID数组 |
| tags | 标签名称数组 |
| featured_image | 特色图片URL（可选） |

**API端点：**
```
POST /wp-json/wp/v2/posts
```

**成功响应：**
```json
{
  "id": 123,
  "link": "https://yourblog.com/post-slug",
  "status": "publish"
}
```

### 2.7 知识库更新模块

**更新内容：**
- 新文章ID
- 新文章URL
- 新文章标题
- 新文章概述（自动生成前200字摘要）
- 发布日期
- 关键词标签

**存储格式：**
追加到知识库JSON文件或数据库

---

## 3. 技术架构

### 3.1 工作流节点设计

```
┌─────────────┐
│  Webhook    │ ← 触发入口
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Code Node  │ ← 解析输入参数
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  AI Agent   │ ← 话题生成
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  AI Agent   │ ← 文章写作
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Code Node  │ ← 检索知识库
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  AI Agent   │ ← 优化内链外链
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Code Node  │ ← 组装最终内容
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  HTTP Request│ ← WordPress发布
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Code Node  │ ← 更新知识库
└─────────────┘
```

### 3.2 使用的n8n节点

| 节点类型 | 用途 |
|----------|------|
| Webhook | 接收用户输入 |
| Code (JavaScript/Python) | 数据处理、JSON转换 |
| AI Agent | 话题生成、文章写作 |
| HTTP Request | WordPress API调用 |
| Set | 数据格式化 |
| IF / Switch | 条件分支处理 |

### 3.3 依赖服务

- **AI模型**: Claude API / OpenAI API（通过n8n AI节点）
- **WordPress**: 自托管WordPress且启用REST API
- **知识库存储**: JSON文件或SQLite/PostgreSQL

---

## 4. 知识库设计

### 4.1 存储方式

**推荐：JSON文件存储（简单场景）**
```
/data/knowledge_base.json
```

**生产环境推荐：SQLite**
```
/data/knowledge_base.db
```

### 4.2 数据库Schema

**表: articles**
| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER | 主键自增 |
| title | TEXT | 文章标题 |
| summary | TEXT | 文章概述 |
| url | TEXT | 文章URL |
| keywords | TEXT | 关键词（JSON数组） |
| published_date | TEXT | 发布日期 |
| created_at | TEXT | 记录创建时间 |

**表: keywords**
| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER | 主键自增 |
| article_id | INTEGER | 外键 |
| keyword | TEXT | 关键词 |
| relevance_score | REAL | 关联度评分 |

---

## 5. AI提示词设计

### 5.1 话题生成提示词

```
你是一位SEO内容策略师。基于以下关键词，生成3-5个具有高搜索潜力的博客话题。

关键词: {input_keyword}

要求:
1. 每个话题需包含标题、目标关键词、次要关键词
2. 优先选择信息型搜索意图的话题
3. 考虑搜索量和竞争程度的平衡
4. 话题应具有实际写作价值和读者价值

请以JSON格式输出结果。
```

### 5.2 文章写作提示词

```
你是一位专业的SEO文案撰写师。请根据以下信息撰写一篇博客文章。

主题: {selected_topic}
核心关键词: {primary_keyword}
次要关键词: {secondary_keywords}
写作风格: {article_prompt}

要求:
1. 字数2000-3000字
2. 结构包含：H1标题、目录、引言、H2/H3章节、总结、FAQ
3. 在适当位置标记内链占位符 [INTERNAL_LINK: 关键词]
4. 在适当位置标记外链占位符 [EXTERNAL_LINK: 高权重外链建议]
5. H2章节数量建议4-6个
6. 每个H2章节需有实质内容（300-500字）
7. FAQ部分基于话题生成3-5个常见问题

请直接输出完整文章内容。
```

### 5.3 内容优化提示词

```
你是一位SEO编辑。请根据知识库中的相关文章信息，优化文章的内链和外链。

文章当前内容: {current_content}
知识库相关文章: {knowledge_base_articles}

任务:
1. 将内链占位符替换为实际的知识库文章链接
2. 确保内链自然融入内容，相关性高
3. 添加3-5个高权重外链（优先选择权威来源）
4. 保持文章可读性和SEO结构

输出格式:
{
  "content": "优化后的完整HTML内容",
  "internal_links_added": 3,
  "external_links_added": 4
}
```

---

## 6. 错误处理

### 6.1 错误场景与处理

| 场景 | 处理方式 |
|------|----------|
| AI服务不可用 | 重试3次，间隔5秒 |
| 知识库为空 | 跳过内链步骤，仅添加外链 |
| WordPress API失败 | 保存为草稿，留待手动发布 |
| 文章字数不足 | 标记并通知用户 |
| 外链死链 | 替换为备用外链 |

### 6.2 日志记录

关键节点记录日志：
- 工作流启动时间
- AI响应时间
- 知识库检索结果
- WordPress发布结果
- 错误信息及堆栈

---

## 7. 配置项

### 7.1 环境变量

```env
# AI配置
AI_API_KEY=sk-xxx
AI_MODEL=claude-3-sonnet-20240229

# WordPress配置
WP_SITE_URL=https://yourblog.com
WP_USERNAME=api_user
WP_APP_PASSWORD=xxxx xxxx xxxx xxxx

# 知识库路径
KNOWLEDGE_BASE_PATH=/data/knowledge_base.json
```

### 7.2 可配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| max_internal_links | 5 | 最大内链数量 |
| max_external_links | 5 | 最大外链数量 |
| min_article_length | 2000 | 最小文章字数 |
| max_article_length | 3000 | 最大文章字数 |
| default_publish_status | draft | 默认发布状态 |

---

## 8. 安全考虑

1. **API密钥安全**: 使用n8n凭据管理存储敏感信息
2. **WordPress认证**: 使用应用密码而非真实密码
3. **输入验证**: 对用户输入进行XSS过滤
4. **外链安全**: 添加 `rel="noopener noreferrer"`

---

## 9. 工作流文件结构

```
/workflows/
├── seo-blog-workflow.json      # 主工作流
├── /nodes/
│   ├── TopicGenerator/         # 自定义节点（如需）
│   └── ContentOptimizer/       # 自定义节点（如需）
├── /templates/
│   └── knowledge-base.json     # 知识库模板
└── /docs/
    └── API.md                  # WordPress API文档
```

---

## 10. 测试用例

### 10.1 单元测试

| 测试项 | 预期结果 |
|--------|----------|
| 关键词解析 | 正确提取关键词和提示词 |
| 话题生成 | 返回3-5个有效话题 |
| 字数统计 | 文章字数在2000-3000范围 |
| 内链替换 | 正确替换占位符 |

### 10.2 集成测试

| 测试项 | 预期结果 |
|--------|----------|
| 完整流程 | 成功发布到WordPress |
| 知识库更新 | 正确追加新记录 |
| 错误恢复 | API失败时正确处理 |

---

## 11. 后续优化方向

1. **批量处理**: 支持批量关键词输入
2. **图片生成**: 集成AI图片生成添加特色图片
3. **社交分享**: 自动分享到社交媒体
4. **数据分析**: 追踪文章SEO表现
5. **多平台发布**: 支持Medium、知乎等平台

---

## 附录

### A. WordPress REST API 认证

WordPress 4.7+ 支持REST API，添加文章需要：
1. 用户设置 → 应用密码 → 生成新密码
2. 使用 Basic Auth 或 Application Passwords

### B. 知识库示例

```json
{
  "knowledge_base": [
    {
      "id": "1",
      "title": "WordPress主机完全指南",
      "summary": "本文详细介绍如何选择WordPress主机，包括共享主机、VPS、云主机的对比...",
      "url": "https://example.com/wordpress-hosting-guide",
      "published_date": "2024-01-15",
      "keywords": ["wordpress hosting", "web hosting", "vps"]
    }
  ]
}
```

---

*文档版本: 1.0*
*创建日期: 2024-03-19*
