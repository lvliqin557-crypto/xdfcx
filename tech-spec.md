# 新东方选校系统技术规格文档

---

## 1. 组件清单

### shadcn/ui 组件

| 组件 | 用途 | 安装命令 |
|------|------|----------|
| Button | 各种按钮 | npx shadcn add button |
| Card | 院校卡片、专业卡片 | npx shadcn add card |
| Input | 搜索框、表单输入 | npx shadcn add input |
| Dialog | 专业详情弹窗 | npx shadcn add dialog |
| Tabs | 院校详情页Tab切换 | npx shadcn add tabs |
| Badge | QS排名、地区、学院标签 | npx shadcn add badge |
| Checkbox | 加入对比复选框 | npx shadcn add checkbox |
| Select | 筛选下拉、排序选择 | npx shadcn add select |
| Table | 专业列表表格 | npx shadcn add table |
| ScrollArea | 弹窗内容滚动 | npx shadcn add scroll-area |
| Separator | 分割线 | npx shadcn add separator |
| Sheet | 移动端侧边栏 | npx shadcn add sheet |
| DropdownMenu | 导出选项下拉 | npx shadcn add dropdown-menu |
| Tooltip | 提示信息 | npx shadcn add tooltip |
| Avatar | 用户头像 | npx shadcn add avatar |
| Skeleton | 加载占位 | npx shadcn add skeleton |

### 自定义组件

| 组件 | 用途 | 位置 |
|------|------|------|
| UniversityCard | 院校卡片 | app/components/UniversityCard.tsx |
| ProgramRow | 专业列表行 | app/components/ProgramRow.tsx |
| CompareBar | 底部浮动对比栏 | app/components/CompareBar.tsx |
| QSBadge | QS排名标签（马卡龙色） | app/components/QSBadge.tsx |
| RegionBadge | 地区标签 | app/components/RegionBadge.tsx |
| FacultyBadge | 学院标签（多色） | app/components/FacultyBadge.tsx |
| AnimatedContainer | 动画容器 | app/components/AnimatedContainer.tsx |

---

## 2. 动画实现方案

### 动画库选择

- **Framer Motion**: 主要动画库，用于组件动画、页面过渡、手势交互
- **CSS Transitions**: 简单悬停效果

### 动画实现表

| 动画 | 库 | 实现方式 | 复杂度 |
|------|-----|----------|--------|
| 页面加载渐入 | Framer Motion | staggerChildren + fadeInUp | 中 |
| 卡片悬停效果 | CSS + Framer | whileHover scale/shadow | 低 |
| 按钮悬停 | CSS | transition background | 低 |
| Tab切换 | Framer Motion | AnimatePresence + fade | 中 |
| 弹窗打开/关闭 | Framer Motion | scale + opacity | 中 |
| 浮动对比栏滑入 | Framer Motion | slideIn from bottom | 中 |
| 滚动触发显示 | Framer Motion | whileInView | 中 |
| 复选框勾选 | Framer Motion | scale spring | 低 |
| 差异高亮闪烁 | CSS | keyframes pulse | 低 |
| 展开/折叠 | Framer Motion | animate height | 中 |

### 动画参数规范

```typescript
// 缓动函数
const easing = {
  outQuart: [0.165, 0.840, 0.440, 1],
  ease: [0.25, 0.1, 0.25, 1],
  spring: { type: "spring", stiffness: 300, damping: 30 }
};

// 时长
const duration = {
  fast: 0.2,      // 200ms - 悬停
  normal: 0.3,    // 300ms - 过渡
  slow: 0.6,      // 600ms - 滚动触发
  pageLoad: 0.8   // 800ms - 页面加载
};

// 渐入动画变体
const fadeInUp = {
  hidden: { opacity: 0, y: 20 },
  visible: { 
    opacity: 1, 
    y: 0,
    transition: { duration: 0.6, ease: easing.outQuart }
  }
};

//  stagger 容器
const staggerContainer = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: { staggerChildren: 0.1 }
  }
};
```

---

## 3. 项目结构

```
my-app/
├── app/
│   ├── page.tsx                    # 登录页
│   ├── layout.tsx                  # 根布局
│   ├── globals.css                 # 全局样式
│   ├── dashboard/
│   │   ├── page.tsx               # 院校列表页（首页）
│   │   ├── layout.tsx             # 仪表盘布局
│   │   ├── university/
│   │   │   └── [id]/
│   │   │       └── page.tsx       # 院校详情页
│   │   └── compare/
│   │       └── page.tsx           # 专业对比页
│   ├── admin/
│   │   ├── page.tsx               # 后台管理首页
│   │   ├── layout.tsx             # 后台布局
│   │   ├── data/
│   │   │   └── page.tsx           # 数据管理
│   │   ├── users/
│   │   │   └── page.tsx           # 用户管理
│   │   └── settings/
│   │       └── page.tsx           # 系统设置
│   ├── components/
│   │   ├── UniversityCard.tsx     # 院校卡片
│   │   ├── ProgramRow.tsx         # 专业列表行
│   │   ├── ProgramDetailDialog.tsx # 专业详情弹窗
│   │   ├── CompareBar.tsx         # 浮动对比栏
│   │   ├── QSBadge.tsx            # QS排名标签
│   │   ├── RegionBadge.tsx        # 地区标签
│   │   ├── FacultyBadge.tsx       # 学院标签
│   │   ├── AnimatedContainer.tsx  # 动画容器
│   │   ├── Navbar.tsx             # 顶部导航
│   │   ├── AdminSidebar.tsx       # 后台侧边栏
│   │   └── EmptyState.tsx         # 空状态
│   ├── hooks/
│   │   ├── useCompare.ts          # 对比状态管理
│   │   └── useAuth.ts             # 认证状态
│   ├── lib/
│   │   ├── utils.ts               # 工具函数
│   │   ├── data.ts                # 模拟数据
│   │   └── animations.ts          # 动画配置
│   └── types/
│       └── index.ts               # TypeScript类型
├── components/
│   └── ui/                        # shadcn/ui 组件
├── public/
│   └── images/                    # 图片资源
├── next.config.js
├── tailwind.config.ts
└── package.json
```

---

## 4. 依赖清单

### 核心依赖
```bash
# 动画库
npm install framer-motion

# 图标库
npm install lucide-react

# 日期处理
npm install date-fns

# 类名合并
npm install clsx tailwind-merge
```

### shadcn 组件安装
```bash
npx shadcn add button card input dialog tabs badge checkbox select table scroll-area separator sheet dropdown-menu tooltip avatar skeleton
```

---

## 5. 数据结构

### 院校数据
```typescript
interface University {
  id: string;
  name: string;           // 中文名
  nameEn: string;         // 英文名
  logo: string;           // Logo URL
  region: '香港' | '新加坡' | '澳门';
  qsRanking: number;
  foundedYear: number;
  website: string;
  description: string;
  programCount: number;
}
```

### 专业数据
```typescript
interface Program {
  id: string;
  universityId: string;
  name: string;           // 中文名
  nameEn: string;         // 英文名
  faculty: string;        // 学院
  duration: string;       // 学制
  tuition: string;        // 学费（原货币）
  tuitionRMB: number;     // 人民币换算
  ielts: string;          // 雅思要求
  toefl: string;          // 托福要求
  deadlines: Deadline[];  // 申请截止日期
  description: string;    // 专业概况
  curriculum: string;     // 课程结构
  requirements: string;   // 学术要求
  applyUrl: string;       // 申请链接
  officialUrl: string;    // 官网链接
}

interface Deadline {
  round: string;
  date: string;
}
```

---

## 6. 路由规划

| 路由 | 页面 | 说明 |
|------|------|------|
| / | 登录页 | 用户登录 |
| /dashboard | 院校列表 | 首页，展示所有院校 |
| /dashboard/university/[id] | 院校详情 | 展示院校信息和专业列表 |
| /dashboard/compare | 专业对比 | 对比2-3个专业 |
| /admin | 后台首页 | 管理仪表盘 |
| /admin/data | 数据管理 | 专业数据管理 |
| /admin/users | 用户管理 | 老师账号管理 |
| /admin/settings | 系统设置 | 汇率、品牌设置 |

---

## 7. 状态管理

### 对比状态 (useCompare)
```typescript
interface CompareState {
  selectedPrograms: Program[];
  addProgram: (program: Program) => void;
  removeProgram: (programId: string) => void;
  clearPrograms: () => void;
  isSelected: (programId: string) => boolean;
}
```

### 认证状态 (useAuth)
```typescript
interface AuthState {
  user: User | null;
  isAuthenticated: boolean;
  login: (username: string, password: string) => Promise<void>;
  logout: () => void;
}
```

---

## 8. 性能优化

### 图片优化
- 使用 Next.js Image 组件
- 院校Logo使用 SVG 或优化后的 PNG

### 动画优化
- 使用 `will-change` 仅在必要时
- 优先使用 `transform` 和 `opacity`
- 使用 `layout` 属性优化布局动画

### 代码分割
- 弹窗组件动态导入
- 后台管理页面单独打包

---

## 9. 开发顺序

1. 项目初始化 + 安装依赖
2. 配置全局样式 + 动画配置
3. 创建基础组件 (Badge, Card)
4. 开发登录页
5. 开发院校列表页
6. 开发院校详情页
7. 开发专业详情弹窗
8. 开发专业对比页
9. 开发后台管理系统
10. 测试 + 优化
11. 构建部署
