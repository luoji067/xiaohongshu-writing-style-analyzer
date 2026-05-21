# 🎨 小红书写作风格分析器

一个智能的AI文案生成系统，能够分析你的写作风格，并一键生成符合你风格的文案。

## ✨ 核心功能

- 📚 **智能导入** - 支持导入小红书、微博、博客等平台的文章
- 🔍 **风格分析** - 深度分析词汇、情感、句式特点
- 🚀 **一键生成** - 基于分析结果快速生成符合风格的文案
- 📊 **可视化展示** - 词云、图表直观展示风格特征
- 💾 **历史管理** - 记录所有生成的文案
- 🎯 **风格强度调节** - 灵活控制生成文案的风格匹配度

## 🏗️ 系统架构

```
前端 (Vue 3 + Vite)
        ↓
    HTTP API
        ↓
后端 (FastAPI + SQLAlchemy)
        ↓
数据库 (PostgreSQL) + Redis
```

## 🚀 快速开始

### 环境要求
- Python 3.8+
- Node.js 16+
- PostgreSQL 12+

### 后端启动

```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

# 配置环境变量
cp .env.example .env

# 初始化数据库
psql -U postgres -d writing_style_db -f ../database/schema.sql

# 启动服务
python main.py
```

服务运行在 `http://localhost:8000`

### 前端启动

```bash
cd frontend
npm install
npm run dev
```

应用运行在 `http://localhost:5173`

## 📁 项目结构

```
xiaohongshu-writing-style-analyzer/
├── backend/                    # FastAPI 后端
│   ├── app/
│   │   ├── main.py
│   │   ├── models.py           # 数据模型
│   │   ├── schemas.py          # 数据验证
│   │   ├── database.py         # 数据库配置
│   │   ├── nlp_engine.py       # NLP 分析引擎
│   │   ├── copy_generator.py   # 文案生成引擎
│   │   ├── routers/            # API 路由
│   │   └── utils/              # 工具函数
│   ├── requirements.txt
│   ├── .env.example
│   └── main.py
│
├── frontend/                   # Vue 3 前端
│   ├── src/
│   │   ├── pages/              # 页面组件
│   │   ├── components/         # 通用组件
│   │   ├── App.vue
│   │   ├── main.js
│   │   └── router.js
│   ├── package.json
│   ├── vite.config.js
│   └── index.html
│
├── database/
│   └── schema.sql              # PostgreSQL 表结构
│
├── README.md
├── SETUP.md                    # 详细部署指南
├── LICENSE
└── .gitignore
```

## 🔌 API 端点

### 认证
- `POST /api/auth/register` - 用户注册
- `POST /api/auth/login` - 用户登录

### 文章管理
- `POST /api/articles/import` - 导入文章
- `GET /api/articles/list` - 获取文章列表
- `DELETE /api/articles/{id}` - 删除文章

### 风格分析
- `POST /api/style/analyze` - 分析写作风格
- `GET /api/style/report` - 获取分析报告

### 文案生成
- `POST /api/copy/generate` - 生成文案
- `GET /api/copy/history` - 获取生成历史
- `POST /api/copy/{id}/rate` - 评分

## 📚 核心特性

### 1. NLP 分析
- 词汇多样性分析
- 情感倾向识别
- 句式长度分布
- 常用短语提取
- 修饰词密度计算

### 2. 文案生成
- 基于风格模板生成
- 可调节风格强度
- 多种文案长度选项
- 高频词融入

### 3. 数据管理
- 用户账户系统
- 文章库管理
- 生成历史记录
- 风格模板保存

## 🛠️ 技术栈

### 后端
- **框架**: FastAPI
- **ORM**: SQLAlchemy
- **数据库**: PostgreSQL
- **认证**: JWT
- **NLP**: jieba, transformers
- **异步**: asyncio

### 前端
- **框架**: Vue 3
- **构建**: Vite
- **UI**: Element Plus
- **状态**: Pinia
- **路由**: Vue Router
- **HTTP**: Axios

## 📖 文档

详见 `SETUP.md` 中的完整部署指南

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License - 详见 LICENSE 文件

## 🎯 路线图

- [ ] 集成 OpenAI API
- [ ] 添加更多 NLP 模型
- [ ] 实现数据可视化
- [ ] 支持批量生成
- [ ] 移动端适配

---

⭐ 如果这个项目对你有帮助，请给我们一个 Star！