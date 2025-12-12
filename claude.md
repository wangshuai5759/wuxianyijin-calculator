# 五险一金计算器项目上下文文档

## 项目概述
这是一个基于 Next.js 和 Supabase 的迷你"五险一金"计算器 Web 应用，用于计算公司为每位员工应缴纳的社保公积金费用。所有员工统一使用佛山的社保标准进行计算。

## 技术栈
- **前端框架**: Next.js (React)
- **UI/样式**: Tailwind CSS
- **数据库/后端**: Supabase
- **部署**: Vercel (推荐)

## 项目结构
```
wuxianyijin/
├── src/
│   ├── app/
│   │   ├── layout.tsx          # 根布局
│   │   ├── page.tsx            # 主页 (/)
│   │   ├── upload/
│   │   │   └── page.tsx        # 数据上传页 (/upload)
│   │   └── results/
│   │       └── page.tsx        # 结果展示页 (/results)
│   ├── components/
│   │   ├── ui/                 # UI组件库
│   │   └── layout/             # 布局组件
│   ├── lib/
│   │   ├── supabase.ts         # Supabase客户端配置
│   │   ├── calculations.ts     # 核心计算逻辑
│   │   └── types.ts            # TypeScript类型定义
│   └── utils/
│       └── excelParser.ts      # Excel文件解析工具
├── public/                     # 静态资源
├── package.json
├── tailwind.config.js
├── next.config.js
└── tsconfig.json
```

## 数据库设计

### 1. cities 表（城市标准表）
```sql
CREATE TABLE cities (
  id SERIAL PRIMARY KEY,
  city_name TEXT NOT NULL,
  year TEXT NOT NULL,
  base_min INTEGER NOT NULL,
  base_max INTEGER NOT NULL,
  rate FLOAT NOT NULL
);
```

### 2. salaries 表（员工工资表）
```sql
CREATE TABLE salaries (
  id SERIAL PRIMARY KEY,
  employee_id TEXT NOT NULL,
  employee_name TEXT NOT NULL,
  month TEXT NOT NULL,
  salary_amount INTEGER NOT NULL,
  city_id INTEGER REFERENCES cities(id) DEFAULT 1 -- 默认关联佛山
);
```

### 3. results 表（计算结果表）
```sql
CREATE TABLE results (
  id SERIAL PRIMARY KEY,
  employee_name TEXT NOT NULL,
  avg_salary FLOAT NOT NULL,
  contribution_base FLOAT NOT NULL,
  company_fee FLOAT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 核心业务逻辑

### 计算流程
1. 从 salaries 表读取所有数据
2. 按员工姓名分组，计算每位员工的"月平均工资"
   - 有完整12个月数据：计算12个月的平均值
   - 不足12个月数据：计算已有月份的平均值
3. 从 cities 表获取佛山的社保标准（2024年，费率0.14，基数下限4546，上限26421）
4. 根据"月平均工资"与基数上下限比较，确定"最终缴费基数"
   - 平均工资 < 4546：使用下限4546
   - 平均工资 > 26421：使用上限26421
   - 在范围内：使用实际平均工资
5. 根据"最终缴费基数"和费率(0.14)计算"公司应缴纳金额"
6. 将结果存入 results 表

### 计算函数签名
```typescript
async function calculateContributions(cityName: string = '佛山'): Promise<void>
```

## 页面功能设计

### 1. 主页 (/)
- **功能**: 应用入口和导航中枢
- **组件**:
  - Header (应用标题)
  - 两个功能卡片（可点击跳转）
    - 数据上传卡片 → /upload
    - 结果查询卡片 → /results
- **样式**: 简洁、现代的卡片式布局

### 2. 数据上传页 (/upload)
- **功能**: 数据管理控制面板
- **组件**:
  - 页面标题和说明
  - 上传数据按钮（Excel文件上传）
  - 执行计算按钮
  - 操作状态提示
- **交互**:
  - Excel文件解析并导入数据库
  - 触发批量计算流程

### 3. 结果展示页 (/results)
- **功能**: 计算结果展示
- **组件**:
  - 数据表格
  - 加载状态
  - 错误提示
- **表格列**:
  - 员工姓名
  - 年度月平均工资
  - 缴费基数
  - 公司缴纳金额

## 关键实现细节

### Supabase 配置
- 使用环境变量管理 API keys
- 配置 RLS (Row Level Security) 策略
- 创建适当的数据库函数和触发器

### Excel 文件处理
- 使用 xlsx 库解析 Excel
- 支持多 sheet 处理（cities 和 salaries）
- 数据验证和错误处理

### 错误处理
- 文件上传错误
- 数据库操作错误
- 计算过程错误
- 用户友好的错误提示

## 开发任务清单 (TODO List)

### 阶段1：环境搭建
- [ ] 创建 Next.js 项目并配置 TypeScript
- [ ] 安装并配置 Tailwind CSS
- [ ] 安装必要依赖：supabase-js、xlsx、lucide-react 等
- [ ] 配置环境变量文件 (.env.local)
- [ ] 创建项目基础结构文件夹

### 阶段2：Supabase 设置
- [ ] 在 Supabase 创建项目
- [ ] 创建数据库表（cities、salaries、results）
- [ ] 配置 Row Level Security 策略
- [ ] 获取并配置 API 密钥
- [ ] 测试数据库连接

### 阶段3：核心功能开发
- [ ] 创建 Supabase 客户端配置 (lib/supabase.ts)
- [ ] 定义 TypeScript 类型 (lib/types.ts)
- [ ] 实现核心计算逻辑 (lib/calculations.ts)
  - 处理不足12个月的员工平均工资计算
- [ ] 开发 Excel 解析工具 (utils/excelParser.ts)
  - 处理 cities.xlsx 的列名错误修正
  - 自动更新城市名称为"佛山"
  - 为薪资记录自动分配佛山城市ID
- [ ] 创建通用 UI 组件

### 阶段4：页面开发
- [ ] 实现主页面布局和功能卡片 (app/page.tsx)
- [ ] 实现数据上传页面 (app/upload/page.tsx)
- [ ] 实现结果展示页面 (app/results/page.tsx)
- [ ] 创建共享布局组件 (app/layout.tsx)

### 阶段5：集成与测试
- [ ] 编写测试用的 Excel 文件
- [ ] 测试数据上传功能
- [ ] 测试计算功能
- [ ] 测试结果展示功能
- [ ] 修复 bug 和优化

### 阶段6：优化与部署
- [ ] 代码审查和重构
- [ ] 性能优化
- [ ] 添加加载状态和错误处理
- [ ] 配置部署到 Vercel
- [ ] 编写项目文档

## 注意事项
1. 始终保持代码简洁和可维护性
2. 使用 TypeScript 确保类型安全
3. 实现适当的错误处理和用户反馈
4. 确保数据库操作的安全性（使用参数化查询）
5. 保持 UI 界面的响应式设计
6. **重要**：处理 Excel 文件时需要修正 cities.xlsx 的列名错误（city_namte → city_name）
7. **重要**：所有员工统一使用佛山的社保标准进行计算