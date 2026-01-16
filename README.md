# 丑团 - 真实评价平台

## 项目简介

丑团是一个专注于真实评价的本地生活服务平台，鼓励用户记录对店铺的真实吐槽和不满，为消费者提供更真实、更透明的消费参考。

### 核心定位
- **真实性**：鼓励用户分享真实消费体验，特别是负面评价
- **透明性**：为消费者提供更全面的店铺信息参考
- **社区性**：通过评价和回复形成社区讨论氛围

### 项目背景
受到"大众点评"等本地生活服务平台的启发，但定位更加聚焦于真实、负面的评价，帮助消费者做出更明智的消费决策。

---

## 功能特性

### 核心功能
1. **发布评价**
   - 支持店铺名称、评价内容、评分、图片上传
   - 支持地理位置标记
   - 支持匿名发布
   - 支持分类标签

2. **评价列表与搜索**
   - 支持多种排序方式（时间、热度、评分）
   - 支持多维度筛选（店铺、地区、时间、评分、标签）
   - 高级搜索（同时搜索店铺名称和评价内容）

3. **评价详情与互动**
   - 完整评价内容展示
   - 多级回复功能
   - 点踩功能
   - 举报功能

---

## 技术栈

### 前端（多端独立开发）

#### 小程序
- **技术**：微信小程序原生开发
- **语言**：JavaScript / TypeScript
- **框架**：微信小程序框架（WXML + WXSS + JS）
- **工具**：微信开发者工具

#### iOS/Android（待开发）
- **已确认方案**：React Native
  - **语言**：TypeScript
  - **框架**：React Native
  - **状态管理**：Redux / Zustand
  - **路由**：React Navigation

#### Web（后续开发）
- 可使用 React 或 Flutter Web

### 后端
- **框架**：FastAPI（Python）
- **ORM**：SQLAlchemy
- **数据库**：MySQL 8.0+
- **文件存储**：对象存储服务（OSS/COS）

### 开发工具
- 前端开发：HBuilderX / VS Code
- 后端开发：PyCharm / VS Code
- 数据库管理：MySQL Workbench / Navicat
- API测试：Postman / Apifox

---

## 项目结构

```
uglytuan/
├── README.md                    # 项目介绍和开发文档
├── 产品与技术方案.md             # 产品与技术方案详细文档
├── miniprogram/                 # 小程序项目（待创建）
│   ├── pages/                  # 页面
│   ├── components/             # 组件
│   ├── utils/                  # 工具函数
│   ├── api/                    # API接口
│   ├── app.js                  # 应用入口
│   ├── app.json                # 应用配置
│   └── app.wxss                # 全局样式
├── mobile/                      # 移动端项目（待创建，React Native）
│   ├── src/
│   │   ├── screens/            # 页面
│   │   ├── components/         # 组件
│   │   ├── navigation/         # 路由
│   │   ├── api/                # API接口
│   │   ├── store/              # 状态管理
│   │   ├── utils/              # 工具函数
│   │   └── types/              # TypeScript类型
│   ├── App.tsx                 # 应用入口
│   └── package.json
├── backend/                     # 后端项目（待创建）
│   ├── app/
│   │   ├── api/                # API路由
│   │   ├── models/             # 数据模型
│   │   ├── schemas/            # 数据验证
│   │   ├── services/           # 业务逻辑
│   │   └── utils/              # 工具函数
│   ├── requirements.txt        # Python依赖
│   └── ...
└── docs/                        # 文档目录（待创建）
```

---

## 开发计划

### 第一阶段：MVP（最小可行产品）
- [ ] 项目初始化
- [ ] 数据库设计与创建
- [ ] 后端基础框架搭建
- [ ] 前端基础框架搭建
- [ ] 用户系统（微信登录）
- [ ] 发布评价（基础功能）
- [ ] 评价列表（基础展示）
- [ ] 评价详情
- [ ] 基础搜索

### 第二阶段：功能完善
- [ ] 图片上传功能
- [ ] 评分和标签功能
- [ ] 回复功能（多级）
- [ ] 点踩功能
- [ ] 高级搜索
- [ ] 排序和筛选功能

### 第三阶段：优化与扩展
- [ ] 举报功能
- [ ] 地理位置优化
- [ ] 性能优化
- [ ] iOS/Android App 开发

---

## 开发日志

### 2024-XX-XX
- 项目初始化
- 完成产品与技术方案设计
- 创建项目文档

---

## 快速开始

### 环境要求
- Python 3.8+
- Node.js 16+
- MySQL 8.0+
- 微信开发者工具（小程序开发）
- React Native 开发环境（iOS/Android 开发时）

### 后端启动
```bash
cd backend
pip install -r requirements.txt
# 配置数据库连接
python main.py
```

### 小程序启动
1. 使用微信开发者工具打开 `miniprogram` 目录
2. 配置 AppID（测试可使用测试号）
3. 编译运行

### 移动端启动（React Native）
```bash
cd mobile
npm install
# iOS
npm run ios
# Android
npm run android
```

---

## 数据库设计

主要数据表：
- `users` - 用户表
- `reviews` - 评价表
- `review_images` - 评价图片表
- `review_tags` - 评价标签表
- `replies` - 回复表
- `dislikes` - 点踩表
- `reports` - 举报表

详细设计请参考 `产品与技术方案.md`。

---

## API 文档

API 文档将在后端开发完成后自动生成（FastAPI Swagger）。

主要接口：
- 用户认证：`/api/auth/wechat/login`
- 评价管理：`/api/reviews`
- 搜索：`/api/search`
- 回复：`/api/reviews/{id}/replies`
- 互动：`/api/dislikes`, `/api/reports`

---

## 已确认事项

1. ✅ 评分系统：1-5星
2. ✅ 分类标签：用户自定义（后续根据运营情况调整）
3. ✅ 地理位置精度：精确到街道级别
4. ✅ 匿名显示：显示"匿名用户"
5. ✅ 图片数量限制：每条评价最多6张
6. ✅ 内容长度限制：评价内容最多300字
7. ✅ iOS/Android 技术栈：React Native

---

## 贡献指南

本项目目前处于开发阶段，欢迎提出建议和反馈。

---

## 许可证

待定

