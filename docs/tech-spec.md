# 技术规格文档

## 技术选型

| 项目 | 选择 | 原因 |
|------|------|------|
| 运行环境 | iPhone Safari (WebKit) | 用户指定 iOS 平台 |
| 前端框架 | 无（原生 HTML/CSS/JS） | 降低复杂度，无需构建工具 |
| 存储 | localStorage | 浏览器原生，无需后端 |
| 图标 | CSS 绘制 + emoji | 无需外部资源依赖 |
| 服务器 | 不需要 | 纯静态文件，本地打开即可 |

## 浏览器兼容性

- 目标：iOS Safari 15+
- 次目标：Chrome、Edge（桌面端也可使用）
- WebKit 前缀：需要 `-webkit-tap-highlight-color`、`-webkit-user-select` 等

## 数据结构

### localStorage Key 设计

```
lottery_double  → JSON Array  // 双色球历史记录
lottery_loto    → JSON Array  // 大乐透历史记录
```

### 单条记录结构

```javascript
{
  "id": "1700000000000",           // 时间戳作为唯一 ID
  "time": "2026-05-11 14:30:25",   // 格式化时间
  "reds": [3, 7, 15, 22, 28, 33], // 红球/前区号码（已排序）
  "blues": [8]                      // 蓝球/后区号码（已排序）
}
```

### 大乐透记录结构

```javascript
{
  "id": "1700000000000",
  "time": "2026-05-11 14:30:25",
  "fronts": [5, 12, 18, 27, 34],  // 前区号码（已排序）
  "backs": [3, 11]                  // 后区号码（已排序）
}
```

## 核心算法

### 随机选号（Fisher-Yates 洗牌）

```
1. 生成完整号码池数组 [1..N]
2. Fisher-Yates 随机打乱
3. 取前 K 个并升序排序
4. 若已有手动选中号码，从池中排除后补齐到 K 个
```

### 20 组上限淘汰

```
1. 新记录插入到数组头部
2. 若 length > 20，删除数组最后一个元素
3. 写回 localStorage
```

## 文件清单

| 文件 | 大小预估 | 说明 |
|------|----------|------|
| index.html | ~15-25 KB | 完整应用，HTML+CSS+JS 内嵌 |
| manifest.json | ~300 B | PWA 清单 |
| icon.png | ~5 KB | 180x180 应用图标 |

## 性能要求

- 首次渲染 < 500ms
- 球体动画 60fps
- localStorage 读写 < 10ms
- 总体积 < 50KB（不含图标）
