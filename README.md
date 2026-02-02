# 月度数据分析看板

一个现代化的React数据看板应用，用于展示和分析月度核心数据及B端业务数据。

## 🌐 在线演示

部署地址：[即将更新]

## 功能特性

### 📊 核心指标展示
- **用户模块**: 活跃用户数、月留存率
- **收入模块**: 营收、订单、ARPU、ARPPU
- **使用模块**: 深度访问率、使用率、大会员活跃率

### 📈 趋势分析
- 4个核心指标的趋势图表
- 支持3/6/12个月时间范围切换
- 交互式图表展示

### 🤖 AI数据分析
- 集成DeepSeek AI进行智能数据分析
- 关键变化分析
- 增长趋势分析
- 运营策略建议

### 🏢 B端核心指标
- 签约金额、开票金额、到款金额
- 订单数、新签、续签统计
- 关键比率分析

### 📱 响应式设计
- 支持桌面端和移动端
- 橙色主题设计
- 现代化UI组件

## 技术栈

- **前端框架**: React 18
- **图表库**: Recharts
- **数据解析**: PapaParse
- **HTTP客户端**: Axios
- **AI服务**: DeepSeek API
- **样式**: CSS3 + Flexbox/Grid

## 快速开始

### 1. 安装依赖
```bash
npm install
```

### 2. 启动开发服务器
```bash
npm start
```

应用将在 http://localhost:3000 启动

### 3. 数据文件
确保以下CSV文件位于 `public/` 目录：
- `月度核心数据.csv`
- `B端核心数据.csv`
- `logo.png`

## 数据格式

### 月度核心数据.csv
| 字段 | 说明 |
|------|------|
| 年份 | 年份（如：25年） |
| 月份 | 月份（如：1月） |
| 月活 | 月活跃用户数 |
| 次月留存 | 次月留存率（%） |
| 营收 | 月度营收 |
| 订单 | 订单数量 |
| ARPU | 平均每用户收入 |
| ARPPU | 平均每付费用户收入 |
| 深度访问率 | 深度访问率（%） |
| 使用率 | 使用率（%） |
| 大会员活跃率 | 大会员活跃率（%） |

### B端核心数据.csv
| 字段 | 说明 |
|------|------|
| 年份 | 年份（如：25年） |
| 月份 | 月份（如：1月） |
| 签约金额 | 签约金额（万） |
| 开票金额 | 开票金额（万） |
| 到款金额 | 到款金额（万） |
| 订单数 | B端订单数 |
| 新签 | 新签订单数 |
| 续签 | 续签订单数 |

## 核心功能

### 环比同比计算
- **环比**: 与上月数据对比
- **同比**: 与去年同月数据对比
- 数值型指标显示百分比变化
- 百分比型指标显示百分点变化

### 月度选择器
- 自动获取CSV中所有可用月份
- 支持跨年数据展示
- 数据联动更新

### AI分析
- 使用DeepSeek API进行智能分析
- 提供关键变化、趋势分析和策略建议
- 支持重新分析功能

## 项目结构

```
src/
├── components/
│   ├── Header.js          # 顶部导航栏
│   ├── MetricsCards.js    # 核心指标卡片
│   ├── TrendCharts.js     # 趋势图表
│   ├── AIAnalysis.js      # AI分析组件
│   └── BMetrics.js        # B端指标组件
├── App.js                 # 主应用组件
├── App.css               # 全局样式
└── index.js              # 应用入口
```

## 自定义配置

### AI API配置
在 `src/components/AIAnalysis.js` 中修改API Key：
```javascript
const response = await axios.post('https://api.deepseek.com/v1/chat/completions', {
  // ...
}, {
  headers: {
    'Authorization': 'Bearer YOUR_API_KEY',
    'Content-Type': 'application/json'
  }
});
```

### 主题颜色
在CSS文件中修改主题色：
- 主色: `#FF6B35`
- 辅助色: `#FFA366`

## 部署

### 部署到Vercel（推荐）

1. **上传到GitHub**：
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/你的用户名/仓库名.git
   git push -u origin main
   ```

2. **连接Vercel**：
   - 访问 [Vercel](https://vercel.com/)
   - 使用GitHub登录
   - 导入你的仓库

3. **配置环境变量**：
   - 在Vercel项目设置中添加：
   - `REACT_APP_DEEPSEEK_API_KEY`: 你的DeepSeek API密钥

4. **部署完成**：
   - 获得部署地址
   - 每次推送代码自动重新部署

详细部署指南请查看 [DEPLOYMENT.md](./DEPLOYMENT.md)

### 构建生产版本
```bash
npm run build
```

构建文件将生成在 `build/` 目录中，可以部署到任何静态文件服务器。

## 浏览器支持

- Chrome (推荐)
- Firefox
- Safari
- Edge

## 许可证

MIT License