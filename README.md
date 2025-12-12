# 五险一金计算器

一个基于 Next.js 和 Supabase 的智能化社保公积金计算器，支持多城市标准。

## 功能特性

- 📊 **数据上传**：支持批量上传城市社保标准和员工薪资数据（Excel格式）
- 🏙️ **多城市支持**：支持不同城市的社保标准，灵活选择计算城市
- 🧮 **智能计算**：自动计算员工月平均工资，根据基数上下限确定缴费基数
- 💾 **数据持久化**：使用 Supabase 云端数据库存储数据
- 📱 **响应式设计**：Apple 风格的现代化 UI，支持移动端访问
- 📈 **结果展示**：清晰的表格展示计算结果，支持数据导出

## 技术栈

- **前端框架**：Next.js 14 (App Router)
- **UI 组件**：Tailwind CSS
- **数据库**：Supabase
- **文件处理**：xlsx
- **图标**：Lucide React
- **语言**：TypeScript

## 项目结构

```
wuxianyijin-calculator/
├── src/
│   ├── app/
│   │   ├── page.tsx           # 主页
│   │   ├── upload/            # 数据上传页面
│   │   ├── results/           # 结果展示页面
│   │   └── api/               # API 接口
│   ├── components/            # 组件库
│   ├── lib/                   # 工具库
│   │   ├── supabase.ts        # Supabase 配置
│   │   ├── calculations.ts    # 计算逻辑
│   │   └── types.ts           # 类型定义
│   └── utils/                 # 工具函数
│       └── excelParser.ts     # Excel 解析
├── database/                  # 数据库脚本
└── public/                    # 静态资源
```

## 快速开始

### 1. 克隆项目

```bash
git clone https://github.com/wangshuai5759/wuxianyijin-calculator.git
cd wuxianyijin-calculator
```

### 2. 安装依赖

```bash
npm install
```

### 3. 配置环境变量

创建 `.env.local` 文件：

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
```

### 4. 设置数据库

1. 在 [Supabase](https://supabase.com) 创建新项目
2. 执行 `database/migrate.sql` 中的 SQL 语句创建表结构
3. 配置 Row Level Security 策略

### 5. 启动开发服务器

```bash
npm run dev
```

访问 [http://localhost:3000](http://localhost:3000) 查看应用。

## 使用说明

### 1. 上传城市社保标准

- 准备 `cities.xlsx` 文件，包含以下字段：
  - `city_name`: 城市名称
  - `year`: 年份
  - `base_min`: 缴费基数下限
  - `base_max`: 缴费基数上限
  - `rate`: 公司缴费费率

### 2. 上传员工薪资数据

- 先选择一个城市
- 准备 `salaries.xlsx` 文件，包含以下字段：
  - `employee_id`: 员工ID
  - `employee_name`: 员工姓名
  - `month`: 月份（YYYY-MM格式）
  - `salary_amount`: 薪资金额

### 3. 计算社保费用

系统会自动：
1. 计算每位员工的月平均工资
2. 根据城市标准确定缴费基数
3. 计算公司应缴纳金额

## 数据库表结构

### cities（城市标准表）
| 字段 | 类型 | 说明 |
|------|------|------|
| id | SERIAL | 主键 |
| city_name | TEXT | 城市名称 |
| year | TEXT | 年份 |
| base_min | INTEGER | 缴费基数下限 |
| base_max | INTEGER | 缴费基数上限 |
| rate | FLOAT | 公司缴费费率 |

### salaries（员工薪资表）
| 字段 | 类型 | 说明 |
|------|------|------|
| id | SERIAL | 主键 |
| employee_id | TEXT | 员工ID |
| employee_name | TEXT | 员工姓名 |
| month | TEXT | 月份 |
| salary_amount | INTEGER | 薪资金额 |
| city_id | INTEGER | 城市ID（外键） |

### results（计算结果表）
| 字段 | 类型 | 说明 |
|------|------|------|
| id | SERIAL | 主键 |
| employee_name | TEXT | 员工姓名 |
| avg_salary | FLOAT | 月平均工资 |
| contribution_base | FLOAT | 缴费基数 |
| company_fee | FLOAT | 公司缴纳金额 |
| city_id | INTEGER | 城市ID |
| city_name | TEXT | 城市名称 |
| created_at | TIMESTAMP | 创建时间 |

## 部署

### Vercel 部署（推荐）

1. 将代码推送到 GitHub
2. 在 [Vercel](https://vercel.com) 导入项目
3. 配置环境变量
4. 部署完成

### 其他平台

项目支持部署到任何支持 Next.js 的平台。

## 贡献

欢迎提交 Issue 和 Pull Request！

## 许可证

MIT License

## 作者

Created by wangshuai5759

---

如有问题或建议，请创建 Issue 或联系 wangshuai575@163.com