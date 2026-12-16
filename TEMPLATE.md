# UI 效果库 · 可复用架构模板

> 把这段文档整份复制给另一个 AI session，即可照着搭出同款的「UI 动效效果库」。
> 目标产出：一个单文件 `index.html`，左侧分组导航 + 右侧单个效果切换，每个效果带「实时预览 + 复制核心代码 / 描述词 / 提示词」三个按钮，可直接部署到 Vercel。

---

## 一、整体架构

一个效果库由两部分组成：

1. **展示层**：一个 `index.html`，负责分组导航、单效果切换、三个复制按钮。
2. **引擎层**：每个效果对应一个或多个「真实源文件」（`.js` / `.css`），效果的真实实现代码就在这些文件里。核心代码复制按钮**直接 fetch 这些源文件原文**，保证复制出来就是能跑的代码，而不是重写过的简化版。

```
效果库目录/
├── index.html            # 唯一的展示层，含 FX 数据数组 + 渲染逻辑
├── effect-a.js           # 效果 A 的真实引擎（复制按钮读它）
├── effect-a.css
├── effect-b.js
└── ...                   # 每个效果的真实源文件
```

**关键设计原则**：demo 预览和「复制核心代码」必须来自**同一份真实引擎**，不能 demo 用真实引擎、复制却给手写的简化版。这样复制出来的代码和看到的预览 100% 一致。

---

## 二、FX 数据模型（每个效果一项）

每个效果是一个对象，字段如下：

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string | 唯一标识，用于 DOM 和导航 |
| `cat` | string | 细分类（如「品牌动效」「卡片动效」） |
| `group` | string | 大分类（如「转场与开场」「卡片」「纸张与色彩」），导航按它分两层 |
| `title` | string | 中文标题 |
| `en` | string | 英文副标题 |
| `desc` | string | 一句话描述效果 |
| `tags` | string[] | 英文专业术语标签（如 `['dot-matrix','FLIP animation']`） |
| `terms` | string[] | 中文术语标签（如 `['点阵字形','逐位揭示']`） |
| `files` | string[] | 「复制核心代码」要读取的真实源文件列表 |
| `prompt` | string | 复制提示词（用于让 AI 生成类似效果的 prompt） |
| `descCopy` | string | 复制描述词（该效果的简短文字描述） |
| `demo(host)` | function | 在给定 DOM 容器里挂载真实引擎，渲染实时预览 |

示例：

```js
{
  id:'concept', cat:'品牌动效', group:'转场与开场',
  title:'概念点阵开场', en:'Dot-matrix concept intro',
  desc:'圆点先组成图标轮播，再重组为点阵字形拼出品牌名。',
  tags:['dot-matrix','icon cycle','brand intro'],
  terms:['点阵字形','图标轮播','品牌开场'],
  files:['concept-motion.js','concept.css','concept-data.js'],
  prompt:'一段品牌开场动画：……（AI 生成同类效果的提示词）',
  descCopy:'概念点阵开场：……（该效果的文字描述）',
  demo(host){
    const stage = document.createElement('div');
    stage.className = 'concept-stage';
    host.appendChild(stage);
    window.PolicyConceptMotion.mount(stage, { autoplay:true });
  }
}
```

---

## 三、渲染逻辑（三块核心函数）

### 1. 分组导航 `buildNav()`

按 `group` 字段做两层导航：外层是分组标题，内层是效果项（带编号）。点击项切换 `activeIndex` 并重新渲染右侧。

```js
const order = ['转场与开场','卡片','连接与对话','纸张与色彩'];  // 分组显示顺序
function buildNav(){
  nav.innerHTML='';
  order.forEach(g=>{
    const items = FX.map((f,i)=>({f,i})).filter(x=>x.f.group===g);
    if(!items.length) return;
    const groupEl = document.createElement('div');
    groupEl.className = 'lib-nav-group';
    const title = document.createElement('p');
    title.className = 'lib-nav-group-title';
    title.textContent = g;
    groupEl.appendChild(title);
    items.forEach(({f,i})=>{
      const b = document.createElement('button');
      b.className = 'lib-nav-item' + (i===activeIndex?' active':'');
      b.innerHTML = `<span class="n">${String(i+1).padStart(2,'0')}</span>${f.title}`;
      b.onclick = ()=>{ activeIndex=i; buildNav(); renderStage(); };
      groupEl.appendChild(b);
    });
    nav.appendChild(groupEl);
  });
}
```

### 2. 单效果渲染 `renderStage()`

只渲染当前选中那一个效果（不是全量罗列），填充标题、标签、demo 容器、三个复制按钮。

```js
function renderStage(){
  const f = FX[activeIndex];
  const tags = f.tags.map(t=>`<span class="lib-tag term">${t}</span>`).join('')
             + f.terms.map(t=>`<span class="lib-tag">${t}</span>`).join('');
  stage.innerHTML = `<div class="lib-fx-card">
    <div class="lib-fx-head">
      <div class="lib-fx-title">
        <p class="lib-num">${String(activeIndex+1).padStart(2,'0')} · ${f.cat}</p>
        <h2>${f.title}<span class="en">${f.en}</span></h2>
        <p>${f.desc}</p>
      </div>
      <div class="lib-tags">${tags}</div>
    </div>
    <div class="lib-demo"><div class="lib-demo-label">Live preview</div><div class="demo-host"></div></div>
    <div class="lib-actions">
      <button class="lib-copy" data-k="code">复制核心代码</button>
      <button class="lib-copy" data-k="desc">复制描述词</button>
      <button class="lib-copy" data-k="prompt">复制提示词</button>
    </div>
  </div>`;
  const host = stage.querySelector('.demo-host');
  f.demo(host);   // 挂载真实引擎
  // 绑定三个复制按钮的 onclick（见下）
}
```

### 3. 复制逻辑（三种内容，两种来源）

- **描述词 / 提示词**：直接从 FX 对象的 `descCopy` / `prompt` 字段复制。
- **核心代码**：`fetch(f.files)` 读取真实源文件原文，拼接后复制。

```js
async function copyCode(f, btn){
  const parts = await Promise.all(f.files.map(async file=>{
    const r = await fetch(file);
    if(!r.ok) throw new Error(file+' '+r.status);
    return `/* ===== ${file} ===== */\n` + await r.text();
  }));
  copyText(parts.join('\n\n'), btn);
}
```

复制用 `navigator.clipboard.writeText`，失败时回退到 `textarea + execCommand('copy')`。

---

## 四、复制按钮三件事的定位

| 按钮 | 复制什么 | 给谁用 |
|---|---|---|
| 核心代码 | 该效果真实源文件原文（可跑） | 想直接复用这个效果的开发者 |
| 描述词 | 该效果的一句话中文描述 | 写文档 / 标注时用 |
| 提示词 | 让 AI 生成同类效果的 prompt | 想让 AI 复刻/变体这个效果 |

---

## 五、布局 CSS 要点

- 左右分栏：`grid-template-columns: 250px minmax(0,1fr)`，左侧 `position:sticky`。
- 分组标题：小号 mono 字体、大写、主色。
- 效果项：左侧竖线，激活项高亮主色。
- 移动端（`max-width:760px`）：导航折叠成顶部横向标签。
- 颜色用 CSS 变量（`--primary`、`--ink`、`--border`、`--muted` 等），方便整库换主题对齐别的项目（如个人 portfolio）。

---

## 六、复用步骤（照着做）

1. 收集要收录的效果，每个效果找到它的**真实源文件**（引擎 JS / CSS），放到目录里。
2. 在 `index.html` 里写 `FX` 数组，为每个效果填全 `id/cat/group/title/en/desc/tags/terms/files/prompt/descCopy/demo`。
3. `demo(host)` 里调用真实引擎的 mount/初始化 API，把预览挂到 `host` 上。
4. 用 `buildNav()` + `renderStage()` 渲染；按自己的分组名改 `order` 数组。
5. `files` 字段填源文件路径，核心代码复制会自动 fetch 原文。
6. 部署 Vercel：纯静态单文件，删掉 `package.json` 的 build 脚本（或直接不提交 package.json），`vercel deploy --prod` 即可。

---

## 七、注意事项

- **真实引擎优先**：复制按钮和 demo 用同一份源文件，绝不手写简化版糊弄。
- **外壳按钮隔离**：如果引擎有自动挂载（如全局给所有 button 加皮肤），要给效果库自己的导航/复制按钮加 `data-xxx="off"` 排除，避免污染。
- **fetch 依赖 HTTP**：`fetch` 读源文件需要走 http（本地服务器或 Vercel），`file://` 打开会失败。
- **分组顺序显式声明**：用 `order` 数组定分组顺序，不要依赖对象插入顺序。

---

*本模板源自 `ui-motion-library` 仓库（xinyunfan2-dev/ui-motion-library），其 `index.html` 就是一个完整可参考的实现。*
