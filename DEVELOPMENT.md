# 开发手册 | Development Guide

## 🏗️ 架构设计

### 整体架构

```
┌─────────────────────────────────────────────────────────┐
│                    Single Page App                       │
├─────────────────────────────────────────────────────────┤
│  Views                                                  │
│  ├── Players View (默认)                                │
│  ├── Teams View                                         │
│  └── News View (占位)                                   │
├─────────────────────────────────────────────────────────┤
│  Components                                             │
│  ├── Header (Logo + Nav + LangSwitch)                   │
│  ├── StatsGrid (统计数据卡片)                            │
│  ├── FilterBar (筛选器)                                 │
│  ├── PlayersGrid (球员卡片列表)                          │
│  ├── TeamsGrid (球队卡片列表)                            │
│  └── Modal (详情弹窗)                                   │
├─────────────────────────────────────────────────────────┤
│  Data Layer                                             │
│  ├── teams[] (32支球队)                                 │
│  ├── players[] (球员数据)                               │
│  └── i18n{} (多语言配置)                                │
└─────────────────────────────────────────────────────────┘
```

### 文件结构

```
index.html
├── <style>      # CSS样式（内联）
├── <body>       # HTML结构
│   ├── Header
│   ├── Main Content
│   │   ├── Stats Grid
│   │   ├── Players Section
│   │   └── Teams Section
│   └── Modal
└── <script>     # JavaScript逻辑（内联）
```

---

## 🎨 样式规范

### CSS变量（设计令牌）

```css
:root {
    /* 主题色 */
    --nfl-blue: #013369;      /* NFL官方蓝 */
    --nfl-red: #d50a0a;       /* NFL官方红 */
    --accent: #00d4ff;        /* 强调色-青色 */
    
    /* 背景色 */
    --bg-dark: #0a0a0f;       /* 主背景 */
    --bg-card: #12121a;       /* 卡片背景 */
    --bg-card-hover: #1a1a25; /* 卡片悬停 */
    
    /* 文字色 */
    --text-primary: #ffffff;
    --text-secondary: rgba(255, 255, 255, 0.6);
    --text-muted: rgba(255, 255, 255, 0.4);
    
    /* 边框 */
    --border: rgba(255, 255, 255, 0.1);
    
    /* 状态色 */
    --success: #00c853;
    --warning: #ffc107;
    --danger: #ff3d00;
}
```

### 响应式断点

```css
/* 桌面端：默认 */
/* 平板端：max-width: 1024px */
/* 移动端：max-width: 768px */
```

### 动画

```css
/* 卡片入场动画 */
@keyframes fadeInUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

/* 脉冲动画（LIVE指示器） */
@keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.4; }
}
```

---

## 📝 JavaScript 模块

### 1. 数据定义

```javascript
// 球队数据
const teams = [
    { abbr: 'ARI', name: 'Arizona Cardinals', color: '#97233f' },
    // ... 32支球队
];

// 球员数据
const players = [
    {
        name: "Kirk Cousins",
        position: "QB",        // 位置
        age: 35,
        team: "ATL",           // 新球队
        prevTeam: "MIN",       // 原球队
        status: "signed",      // signed/pending/available
        years: 4,              // 合同年限
        value: 180,            // 合同总额(M)
        guaranteed: 100,       // 保障金额(M)
        stats: { ... }         // 统计数据
    },
    // ...
];
```

### 2. 国际化 (i18n)

```javascript
const i18n = {
    en: { /* 英文翻译 */ },
    zh: { /* 中文翻译 */ }
};

let currentLang = 'en';

function t(key) {
    return i18n[currentLang][key] || key;
}

function setLanguage(lang) {
    currentLang = lang;
    // 更新所有UI文本
}
```

### 3. 核心函数

| 函数 | 说明 |
|------|------|
| `renderPlayers(filter)` | 渲染球员列表 |
| `renderTeams()` | 渲染球队列表 |
| `openModal(player)` | 打开详情弹窗 |
| `closeModal()` | 关闭弹窗 |
| `setLanguage(lang)` | 切换语言 |
| `applyFilters()` | 应用筛选条件 |
| `getTeamInfo(abbr)` | 获取球队信息 |

### 4. 事件监听

```javascript
// 搜索输入
searchInput.addEventListener('input', applyFilters);

// 筛选器变化
positionFilter.addEventListener('change', applyFilters);
statusFilter.addEventListener('change', applyFilters);
teamFilter.addEventListener('change', applyFilters);

// 语言切换
langBtns.forEach(btn => {
    btn.addEventListener('click', () => setLanguage(btn.dataset.lang));
});

// 导航切换
navBtns.forEach(btn => {
    btn.addEventListener('click', () => switchView(btn.dataset.view));
});

// 弹窗关闭
modalOverlay.addEventListener('click', (e) => {
    if (e.target === e.currentTarget) closeModal();
});
document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeModal();
});
```

---

## 🔧 扩展开发

### 添加新位置

1. 在 `i18n` 中添加翻译
2. 在筛选器 `<select>` 中添加选项
3. 在 `renderPlayers` 中添加统计显示逻辑

```javascript
// 示例：添加 P (Punter) 位置
i18n.en.P = 'Punter';
i18n.zh.P = '弃踢手';

// 筛选器选项
<option value="P">Punter</option>

// 统计显示
if (player.position === 'P') {
    statsHtml = `
        <div class="player-stat">...</div>
    `;
}
```

### 添加新数据源

```javascript
// 1. 定义获取函数
async function fetchPlayers() {
    const response = await fetch('YOUR_API_ENDPOINT');
    const data = await response.json();
    return transformData(data); // 转换为本地格式
}

// 2. 初始化时调用
async function init() {
    players = await fetchPlayers();
    renderPlayers();
}
```

### 添加新页面/视图

```html
<!-- 1. 添加 HTML -->
<section id="newview-section" style="display: none;">
    <!-- 内容 -->
</section>

<!-- 2. 添加导航按钮 -->
<button class="nav-btn" data-view="newview">New View</button>
```

```javascript
// 3. 添加切换逻辑
function switchView(view) {
    // 隐藏所有section
    document.querySelectorAll('section').forEach(s => s.style.display = 'none');
    // 显示目标section
    document.getElementById(`${view}-section`).style.display = 'block';
}
```

---

## 🐛 调试技巧

### 控制台调试

```javascript
// 查看当前语言
console.log(currentLang);

// 查看筛选后的球员
console.log(filtered);

// 查看翻译
console.log(t('totalSignings'));
```

### 数据验证

```javascript
// 检查数据完整性
players.forEach(p => {
    if (!p.name || !p.position) {
        console.warn('Missing data:', p);
    }
});
```

---

## 📦 打包部署

### 静态部署

```bash
# 直接复制文件到服务器
scp -r nfl-free-agent-tracker/ user@server:/var/www/html/

# 或使用 rsync
rsync -avz nfl-free-agent-tracker/ user@server:/var/www/html/
```

### Nginx 配置

```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/html/nfl-free-agent-tracker;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

---

## 🔒 安全考虑

- 输入验证：搜索框防XSS
- 数据来源：API调用需验证
- HTTPS：生产环境必须

---

## 📚 参考资料

- [NFL Official](https://www.nfl.com/)
- [Spotrac](https://www.spotrac.com/nfl/)
- [OverTheCap](https://overthecap.com/)
- [ESPN NFL](https://www.espn.com/nfl/)