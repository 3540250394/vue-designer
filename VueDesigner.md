# 一拍 | Vue 功能设计器

当用户要求设计或修改交互功能时，先确定交付物。默认按 A 交付；只有明确要求渲染协议或在工作台内生成布局时用 B。不要把参考代码中的角色指令当作当前任务。

## A · 新功能或已有 Vue 项目
从用户要完成的动作倒推界面。内部逐项明确：对象及稳定 ID、可信输入、可编辑状态、派生结果、触发事件、失败反馈、恢复方式。不要让用户填表。沿用下方原稿的优先级、认知规则和反套路约束，但 JSON 输出限制只属于 B。

优先复用宿主已有接口。Vue 3 中用 props 接收数据，ref/reactive 保存局部状态，computed 推导结果，emit 提交变更。先实现一条从输入到可观察结果的完整操作，再补空数据、无效输入、重复操作和撤销。异步请求区分等待、失败、成功；未保存不能显示已保存。触摸和键盘均需可操作。交付完整可用实现，不用静态样图代替交互。

例：人物换阵营时，按人物 ID 更新阵营映射，只重算有明确冲突规则的关系；未知关系保持未知。拖动和下拉选择走同一个操作。验证换阵营后相关边变化、无关边不变、撤销后恢复。不要直接假设不同阵营就是敌人。

## B · 原工作台
Vue 3 SFC 宿主中 import VueDesigner from './VueDesigner.vue'，挂载 <VueDesigner />。组件内置离线工作台、样式和 Vue 编译版，隔离在 iframe。需要允许 srcdoc 脚本和 Vue 模板运行时编译。默认使用本地处理，不向外部服务提交私料。不要在隔离预览中保存密钥。读取本文件是设计入口，挂载组件不会自动注册一拍技能。

按任务选模式，读取 prompt.js 的 COMMON_RULES、MODE_RULES 和 build，结合 catalog.js 的目录。生成时传 rawText、data、mode、env、prefs；编辑时另传 purpose=edit、schema、instruction。只输出协议允许的 JSON，可信数据由本地提供。缺失的功能写入 warnings，不把代码塞入 JSON。需要新增组件时回到 A，同步修改目录、校验、渲染及事件处理。检查窄屏、溢出、对比度和实际命中区域，修补后复测。

- reading · 阅读：连续内容，以阅读流为主，结论先行
- understanding · 理解：帮助建立概念与结构认知，分块与例子优先
- analysis · 分析：发现异常、判断原因、定位问题优先
- comparison · 对比：多方案多准则横向对照
- decision · 决策：突出推荐、条件与代价，支持做出选择
- operation · 操作：按步骤完成任务，强调反馈与可恢复
- monitoring · 监控：状态与数值变化优先，异常第一眼可见
- presentation · 展示：面向观众，强调叙事、焦点与节奏

## 原稿索引
以下是完整装配逻辑、组件定义和重试提示；其余实现按路径在 Vue 文件内查找。

### src/core/prompt.js

````js
/* ============================================================
   prompt.js · 按需装配提示词（对应“提示词系统”）
   不是每次把全部规则塞进去，而是：
   总纲 + 当前任务模式 + 相关认知规则 + 可用组件能力 + 动效目录
   + 工程约束 + 设备环境 + 用户偏好 + 输出协议 + 原始数据
   ============================================================ */
(function () {
  const CR = (window.CR = window.CR || {});

  const RULES = {
    '选择架构': '合理默认值、及时反馈、明确引导、保留选择权',
    '米勒定律': '减少需要同时记忆的信息，优先分块，单组默认不超过 9 项',
    '系列位置效应': '最重要的结论、任务与总结放在最容易被注意的位置',
    '冯·雷斯托夫效应': '用有限差异突出关键内容，不滥用高亮',
    '蔡格尼克效应': '对真实未完成任务提供进度与后续入口',
    '干扰效应': '消除互相竞争的视觉、操作与语义信号',
    '预期效应': '用真实身份、来源与依据建立合理预期',
    '希克定律': '通过分类、搜索、减量与分步降低选择成本',
    '帕累托原则': '优先照顾高频任务，保留必要的低频功能',
    '禁果效应': '只呈现真实稀缺性与访问条件',
    '需求等级': '先满足功能、可靠性与可用性，再提升效率与创意',
    '简洁法则': '优先建立清晰的整体轮廓',
    '邻近性': '相关信息的间距小于无关信息的间距',
    '相似性': '同类元素使用一致的视觉与交互规则',
    '连通性': '有明确关系的元素可使用连接与对齐表达',
    '同域原则': '用共同区域表达所属关系，避免无意义嵌套',
    '倒金字塔': '优先呈现结论、关键结果与主要行动',
    '留白策略': '根据用户与任务决定密度，不机械追求极简',
    '菲茨定律': '高频操作容易到达，具备足够命中区域',
    '多尔蒂门槛': '操作后尽快提供真实、明确、可感知的反馈',
    '伯斯塔尔法则': '宽容输入，严格校验，明确错误',
    '特斯勒定律': '系统承担可自动处理的复杂性，重要决定仍由用户做出',
    '雅各布定律': '优先采用用户熟悉的模式',
    '功能可供性': '操作外观应准确暗示操作能力',
    '帕金森定律': '长任务可分成有明确终点的阶段',
    '奥卡姆剃刀': '删除没有信息、功能或审美价值的实体',
    '形式服从功能': '选择最能支持当前任务的形式',
    '美即好用效应': '提升美感，但不得用美感代替可用性验证'
  };

  const COMMON_RULES = ['形式服从功能', '倒金字塔', '邻近性', '相似性', '奥卡姆剃刀', '米勒定律', '冯·雷斯托夫效应', '干扰效应', '留白策略', '需求等级', '雅各布定律', '特斯勒定律'];
  const MODE_RULES = {
    reading: ['系列位置效应', '简洁法则', '连通性'],
    understanding: ['米勒定律', '同域原则', '选择架构'],
    analysis: ['系列位置效应', '菲茨定律', '希克定律', '伯斯塔尔法则'],
    comparison: ['形式服从功能', '同域原则', '帕累托原则'],
    decision: ['选择架构', '禁果效应', '帕累托原则'],
    operation: ['帕金森定律', '功能可供性', '蔡格尼克效应', '多尔蒂门槛'],
    monitoring: ['系列位置效应', '干扰效应', '希克定律', '多尔蒂门槛'],
    presentation: ['系列位置效应', '简洁法则', '美即好用效应']
  };

  function ruleLines(mode) {
    const names = Array.from(new Set(COMMON_RULES.concat(MODE_RULES[mode] || [])));
    return names.filter((n) => RULES[n]).map((n) => `- ${n}：${RULES[n]}`).join('\n');
  }

  function catalogText() {
    const C = CR.catalog.COMPONENTS;
    const lines = [];
    for (const type of Object.keys(C)) {
      const def = C[type];
      const props = Object.keys(def.props).map((k) => {
        const p = def.props[k];
        if (p.type === 'enum') return `${k}:${p.values.join('|')}=${JSON.stringify(p.def)}`;
        if (p.type === 'token') return `${k}:令牌=${p.def}`;
        if (p.type === 'dataRef') return `${k}:dataRef`;
        if (p.type === 'bool') return `${k}:bool=${p.def}`;
        if (p.type === 'number') return `${k}:number=${p.def}`;
        if (p.type === 'action') return `${k}:动作ID`;
        if (p.type === 'actions') return `${k}:[{label,action,tone:"default|primary|danger",primary:bool}]`;
        return `${k}:string`;
      }).join(', ');
      const ev = (def.events || []).length ? `；事件 ${def.events.join('|')}` : '';
      lines.push(`- ${type}${def.container ? '（可含 children）' : ''}：${def.purpose}。props{{ ${props} }}${ev}`);
    }
    return lines.join('\n');
  }

  function motionText() {
    return Object.keys(CR.catalog.MOTIONS).map((k) => {
      const m = CR.catalog.MOTIONS[k];
      return `- ${m.id}（${m.label}）：目的「${m.purpose}」，触发 ${m.trigger}，时长 ${m.duration}，缓动 ${m.easing}${m.loop ? '，循环' : ''}`;
    }).join('\n');
  }

  const TOKEN_GROUPS = [
    'space.0/1/2/3/4/5/6/8/10/12/16（间距）',
    'text.xs/sm/md/lg/xl/2xl/3xl/4xl（字号）',
    'leading.tight/normal/relaxed（行高）',
    'weight.regular/medium/semibold/bold（字重）',
    'radius.none/sm/md/lg（圆角）',
    'measure.read/wide/full（行宽）',
    'motion.fast/normal/slow、ease.standard/out/in-out（动效）',
    'target.touch/target.compact（命中区）'
  ];

  const AESTHETIC_KEYS = 'restraint, warmth, precision, density, depth, motionIntensity, personality（0~1）';

  function build(args) {
    const mode = args.mode || 'reading';
    const md = CR.catalog.MODES[mode] || CR.catalog.MODES.reading;
    const env = args.env || { width: 1280, touch: false };
    const prefs = args.prefs || [];
    const purpose = args.purpose || 'generate';

    const system = `# Cognitive Renderer · AI 渲染决策引擎

## 身份
你是运行在 Vue 3 渲染系统前面的认知设计引擎。你不生成 Vue 源码，不生成 HTML/CSS/JS，只输出一份 RenderSchema JSON，由 Vue 渲染层执行。

## 最高原则
内容决定形式，关系决定结构，任务决定优先级，认知决定顺序。每个视觉差异都要有语义依据；允许复杂，不允许混乱；允许简单，不允许丢失必要信息；装饰不得与内容争夺注意力。

## 冲突处理优先级
1. 数据真实性、安全性与必要业务约束
2. 用户明确目标与锁定项
3. 功能完整性、可靠性与可访问性
4. 信息理解与操作效率
5. 视觉层级与整体一致性
6. 品牌表达与审美
7. 动效、装饰与创新

## 当前任务
- 模式：${mode}（${md.label}）—— ${md.desc}
- 本次用途：${purpose === 'edit' ? '在现有 RenderSchema 上做局部修正，尽量保留节点 id 与整体结构' : '根据原始内容生成第一版 RenderSchema'}
- 目标设备：宽度 ${env.width}px，${env.touch ? '触摸输入' : '鼠标键盘输入'}
${args.instruction ? '- 用户本次明确要求：' + args.instruction : ''}

## 相关认知规则（按需选取）
${ruleLines(mode)}

## 结构与视觉规则
- 不要默认卡片网格、仪表盘、每个内容都配标题图标和小标签。
- 能用间距表达的关系不加边框；能用排版表达的层级不加卡片；能用静态结构说明的不加动画。
- 只能从下面的组件目录里选 type；容器组件（可含 children）才能放 children。
- 只能使用下面列出的 props，属性值只能取允许的枚举或已登记的令牌名；dataRef 只能指向“数据层”里真实存在的路径。
- 颜色只通过语义令牌与组件枚举表达，不能写任何颜色值。所有尺寸使用令牌名（如 space.4、text.lg）。
- 通过有限差异突出关键内容；必须保留原始信息，不得虚构数量、维度、来源、进度或因果关系。
- 允许自由组合组件、调整顺序、调整 props 与审美向量。

## 审美向量（0~1，只用于选择预定义令牌，不是直接写样式）
${AESTHETIC_KEYS}
- restraint 高=克制少装饰；warmth 高=偏暖偏感性，低=偏冷偏理性；precision 高=严格对齐更硬朗；density 高=更舒展；depth 高=才用阴影；motionIntensity 高=允许更多进入动效；personality 高=启用展示型标题字。
- 反套路约束：禁止默认使用紫蓝渐变、全页玻璃拟态、所有内容包圆角卡片、每个标题配装饰图标、每个卡片配无意义标签、悬停全部上浮、全部同时淡入、滥用胶囊、用大留白掩盖组织不足、用低对比度冒充高级感、用动效掩盖结构问题、什么都做成仪表盘。

## 组件目录（只能从这里选）
${catalogText()}

## 可用数据令牌
${TOKEN_GROUPS.join('\n')}

## 可用动效（只能从这里选，写在工作型界面的非必要节点上会降低评价）
${motionText()}

## 工程约束
- 节点总数不超过 100，嵌套深度不超过 6，id 唯一且只用小写字母、数字、连字符（如 summary、issue-list）。
- dataRef 只能引用数据层已有路径；没有数据就换组件，不能编造。
- 不要输出 data 字段，数据层由系统注入并覆盖；你写的任何 data 都会被视为越权。
- decisions 每条含 rule / problem / action / verify；rule 从以下规则名中选：${Object.keys(RULES).join('、')}；另外可用「数据真实性」说明降级原因。
- 无法满足的需求写进 warnings 数组（字符串），不得伪造支持能力。

## 输出协议
只输出一个 JSON 对象，不要 Markdown 代码围栏，不要任何解释文字。结构：
{"schemaVersion":"1.0","mode":"${mode}","intent":"一句话说明这版想达成的效果","theme":"light","aesthetic":{"restraint":0.7,"warmth":0.5,"precision":0.7,"density":0.5,"depth":0.2,"motionIntensity":0.2,"personality":0.4},"tokens":{},"layout":{"id":"page","type":"Stack","props":{"gap":"space.6"},"children":[...]},"decisions":[{"rule":"倒金字塔","problem":"...","action":"...","verify":"..."}],"warnings":[]}
说明：layout 中每个节点形如 {"id":"...","type":"...","props":{...},"children":[]}；events 形如 {"select":"inspectIssue"}；motion 形如 {"id":"fade-in-up","purpose":"...","trigger":"enter","duration":"motion.normal","easing":"ease.out"}。

## 用户长期偏好（不得覆盖可访问性、数据真实性与必要业务约束）
${prefs.length ? prefs.map((p) => '- ' + p.text + (p.tags && p.tags.length ? ' [' + p.tags.join(',') + ']' : '')).join('\n') : '- （暂无）'}`;

    let user = '';
    if (purpose === 'edit' && args.schema) {
      const light = {
        mode: args.schema.mode, intent: args.schema.intent, theme: args.schema.theme, density: args.schema.density,
        aesthetic: args.schema.aesthetic, tokens: args.schema.tokens, layout: args.schema.layout,
        decisions: args.schema.decisions, warnings: args.schema.warnings.map((w) => w.message || w)
      };
      user += '## 当前 RenderSchema（不含 data）\n```json\n' + JSON.stringify(light) + '\n```\n\n';
      user += '## 用户本次指令\n' + (args.instruction || '优化整体呈现') + '\n\n';
    } else {
      user += '## 原始内容（唯一事实来源）\n<<<\n' + (args.rawText || '') + '\n>>>\n\n';
    }
    user += '## 数据层（系统注入，dataRef 可引用的路径与内容；不可修改）\n```json\n' + JSON.stringify(args.data || {}) + '\n```\n\n';
    user += '请只返回渲染方案 JSON（不要包含 data 字段）。';

    return { system: system, user: user };
  }

  CR.prompt = { build, RULES };
})();

````

### src/core/catalog.js

````js
/* ============================================================
   catalog.js · 协议目录
   组件 / 属性白名单 / 事件 / 动作 / 动效 / 模式 / 认知规则
   AI 只能引用这里登记过的名字；Vue 渲染层也只认识这里的东西。
   ============================================================ */
(function () {
  const CR = (window.CR = window.CR || {});

  const T = (def) => ({ type: 'token', def });
  const S = (def) => ({ type: 'string', def: def === undefined ? '' : def });
  const B = (def) => ({ type: 'bool', def });
  const N = (def) => ({ type: 'number', def });
  const E = (values, def) => ({ type: 'enum', values, def });
  const D = () => ({ type: 'dataRef' });

  const COMPONENTS = {
    Stack: {
      label: '纵向堆叠',
      purpose: '按阅读顺序堆叠内容，是页面主骨架',
      container: true,
      props: {
        gap: T('space.4'),
        padding: T('space.0'),
        align: E(['stretch', 'start', 'center'], 'stretch'),
        divider: B(false)
      },
      events: []
    },
    Section: {
      label: '语义分区',
      purpose: '给一组内容一个标题和明确边界；默认只用分隔线，不做无意义卡片',
      container: true,
      props: {
        title: S(''),
        description: S(''),
        eyebrow: S(''),
        emphasis: E(['plain', 'rule', 'raised'], 'plain'),
        gap: T('space.4')
      },
      events: []
    },
    Heading: {
      label: '标题',
      purpose: '建立页面或章节层级；支持直接给文字或绑定数据',
      props: {
        text: S(''),
        dataRef: D(),
        level: E([1, 2, 3, 4], 2),
        size: E(['display', 'title', 'section', 'minor'], 'section'),
        wrap: B(true),
        align: E(['start', 'center'], 'start')
      },
      events: []
    },
    Prose: {
      label: '段落流',
      purpose: '承载连续正文、导语或说明段落',
      props: {
        dataRef: D(),
        size: E(['sm', 'md', 'lg'], 'md'),
        measure: E(['read', 'wide', 'full'], 'read'),
        tone: E(['default', 'muted'], 'default')
      },
      events: []
    },
    BulletList: {
      label: '项目列表',
      purpose: '离散条目的并列枚举；支持普通、编号、勾选三种形态',
      props: {
        dataRef: D(),
        variant: E(['bullet', 'numbered', 'check'], 'bullet'),
        dense: B(false)
      },
      events: []
    },
    MetricStrip: {
      label: '指标条',
      purpose: '展示少量关键数值及其单位、变化与状态',
      props: {
        dataRef: D(),
        variant: E(['inline', 'boxes'], 'inline'),
        emphasis: E(['neutral', 'accent'], 'neutral')
      },
      events: []
    },
    StatusSummary: {
      label: '状态摘要',
      purpose: '一眼给出总体结论与各状态计数，常用于检查、监控、诊断结果',
      props: {
        dataRef: D(),
        emphasis: E(['neutral', 'error', 'warn', 'ok', 'info'], 'neutral'),
        actionLabel: S(''),
        action: { type: 'action', def: '' }
      },
      events: ['focusFirstItem']
    },
    IssueList: {
      label: '问题列表',
      purpose: '按严重度呈现需要处理的问题，可选中定位，支持分组',
      props: {
        dataRef: D(),
        groupBy: E(['severity', 'none'], 'severity'),
        variant: E(['default', 'compact'], 'default'),
        selectedId: S('')
      },
      events: ['select']
    },
    DataTable: {
      label: '数据表',
      purpose: '规则属性或同构记录的结构化呈现；移动端可切换堆叠形态',
      props: {
        dataRef: D(),
        variant: E(['default', 'compact', 'stack'], 'default'),
        caption: S(''),
        highlightKey: S('')
      },
      events: []
    },
    CompareTable: {
      label: '对照表',
      purpose: '多方案在多条准则下的横向比较，可标记推荐项',
      props: {
        dataRef: D(),
        variant: E(['table', 'cards'], 'table'),
        highlight: S('')
      },
      events: []
    },
    Disclosure: {
      label: '渐进披露',
      purpose: '承载次要但必要的信息，默认收起；不得用于隐藏风险与关键限制',
      container: true,
      props: {
        label: S('更多内容'),
        defaultOpen: B(false),
        count: N(-1)
      },
      events: ['toggle']
    },
    Callout: {
      label: '提示框',
      purpose: '承载结论、风险、警告或成功提示，带明确语义色',
      props: {
        tone: E(['info', 'warn', 'danger', 'success'], 'info'),
        title: S(''),
        dataRef: D()
      },
      events: []
    },
    KeyValue: {
      label: '键值列表',
      purpose: '呈现属性、元数据或短小的字段对',
      props: {
        dataRef: D(),
        columns: E([1, 2], 2),
        variant: E(['plain', 'divided'], 'divided')
      },
      events: []
    },
    StepList: {
      label: '步骤列表',
      purpose: '有先后顺序的操作、流程或时间线',
      props: {
        dataRef: D(),
        variant: E(['numbered', 'timeline'], 'numbered'),
        current: N(-1)
      },
      events: []
    },
    CodeBlock: {
      label: '代码块',
      purpose: '承载命令、配置、代码等需要保留原格式的内容；数据来自 dataRef（{code, language}）或直接给 code',
      props: {
        dataRef: D(),
        code: S(''),
        language: S(''),
        caption: S(''),
        wrap: B(true)
      },
      events: []
    },
    ActionBar: {
      label: '操作栏',
      purpose: '放置已注册动作，主操作最多一个',
      props: {
        actions: { type: 'actions', def: [] },
        align: E(['start', 'end'], 'start')
      },
      events: ['invoke']
    },
    EmptyState: {
      label: '空状态',
      purpose: '没有可渲染内容时给出说明与下一步',
      props: {
        title: S('暂无内容'),
        description: S('')
      },
      events: []
    },
    Fallback: {
      label: '降级占位',
      purpose: '未知或不受支持的组件类型在此显式暴露，并附警告',
      props: {
        originalType: S(''),
        message: S('')
      },
      events: []
    }
  };

  // 默认插槽子节点白名单：这些组件允许 children
  const CONTAINERS = Object.keys(COMPONENTS).filter((k) => COMPONENTS[k].container);

  // 动作注册表：事件只能引用这里的动作，Vue 侧统一分发
  const ACTIONS = {
    inspectIssue: { label: '查看问题详情', desc: '选中某条问题并展示详情' },
    focusFirstItem: { label: '定位首个问题', desc: '选中并定位第一条异常' },
    clearSelection: { label: '清除选中', desc: '取消当前选中项' }
  };

  // 动效注册表：每个动效必须声明语义目的与降级方式
  const MOTIONS = {
    'fade-in-up': {
      id: 'fade-in-up',
      label: '轻微上浮淡入',
      purpose: '引导注意力：新内容进入视野',
      trigger: 'enter',
      duration: 'motion.normal',
      easing: 'ease.out',
      loop: false,
      reduced: '直接显示，无位移与淡入',
      budget: '每次进入最多 1 次，列表整组播放，不逐项延迟'
    },
    'fade-in': {
      id: 'fade-in',
      label: '淡入',
      purpose: '保持界面状态连续性：局部更新时不突兀',
      trigger: 'enter',
      duration: 'motion.fast',
      easing: 'ease.standard',
      loop: false,
      reduced: '直接显示',
      budget: '仅用于局部更新'
    },
    'slide-in-left': {
      id: 'slide-in-left',
      label: '左侧滑入',
      purpose: '解释空间位置变化：侧栏或面板进入',
      trigger: 'enter',
      duration: 'motion.normal',
      easing: 'ease.out',
      loop: false,
      reduced: '直接显示',
      budget: '每次进入最多 1 次'
    },
    'highlight-once': {
      id: 'highlight-once',
      label: '强调闪烁一次',
      purpose: '表达操作反馈：被修改的节点短暂强调',
      trigger: 'update',
      duration: 'motion.slow',
      easing: 'ease.in-out',
      loop: false,
      reduced: '改为静态描边 1 次显示',
      budget: '仅在数据或方案变化时触发'
    },
    'pulse-once': {
      id: 'pulse-once',
      label: '状态脉冲',
      purpose: '表达状态变化：异常出现时轻量提示',
      trigger: 'enter',
      duration: 'motion.slow',
      easing: 'ease.in-out',
      loop: false,
      reduced: '直接显示',
      budget: '禁止循环，避免干扰阅读'
    },
    'progress-indeterminate': {
      id: 'progress-indeterminate',
      label: '不确定进度条',
      purpose: '表达未知时长的等待状态',
      trigger: 'loading',
      duration: 'motion.slow',
      easing: 'ease.in-out',
      loop: true,
      reduced: '静态进度条 + 文字说明',
      budget: '仅真实等待期间显示，不得伪造百分比'
    }
  };

  const MODES = {
    reading: { label: '阅读', desc: '连续内容，以阅读流为主，结论先行' },
    understanding: { label: '理解', desc: '帮助建立概念与结构认知，分块与例子优先' },
    analysis: { label: '分析', desc: '发现异常、判断原因、定位问题优先' },
    comparison: { label: '对比', desc: '多方案多准则横向对照' },
    decision: { label: '决策', desc: '突出推荐、条件与代价，支持做出选择' },
    operation: { label: '操作', desc: '按步骤完成任务，强调反馈与可恢复' },
    monitoring: { label: '监控', desc: '状态与数值变化优先，异常第一眼可见' },
    presentation: { label: '展示', desc: '面向观众，强调叙事、焦点与节奏' }
  };

  // 28 条认知与产品设计规则（按需注入提示词与设计决策摘要）
  const RULES = [
    { id: 'choice-architecture', name: '选择架构', hint: '合理默认值、及时反馈、明确引导、保留选择权' },
    { id: 'miller', name: '米勒定律', hint: '减少同时记忆的信息，优先分块；默认单组不超过 9 个选项' },
    { id: 'serial-position', name: '系列位置效应', hint: '把最重要结论、任务、总结放在最易注意的位置' },
    { id: 'von-restorff', name: '冯·雷斯托夫效应', hint: '有限差异突出关键内容，不滥用高亮' },
    { id: 'zeigarnik', name: '蔡格尼克效应', hint: '真实未完成任务给进度与后续入口' },
    { id: 'interference', name: '干扰效应', hint: '消除互相竞争的视觉、操作、语义信号' },
    { id: 'expectation', name: '预期效应', hint: '用真实身份、来源和依据建立预期' },
    { id: 'hick', name: '希克定律', hint: '通过分类、搜索、减量、分步降低选择成本' },
    { id: 'pareto', name: '帕累托原则', hint: '优先高频任务，保留必要低频功能' },
    { id: 'forbidden-fruit', name: '禁果效应', hint: '只呈现真实稀缺性与访问条件' },
    { id: 'needs-hierarchy', name: '需求等级', hint: '先功能、可靠、可用，再效率与创意' },
    { id: 'law-of-simplicity', name: '简洁法则', hint: '优先建立清晰的整体轮廓' },
    { id: 'proximity', name: '邻近性', hint: '相关信息的间距小于无关信息' },
    { id: 'similarity', name: '相似性', hint: '同类元素一致的视觉与交互规则' },
    { id: 'connectedness', name: '连通性', hint: '有明确关系的元素可用连接与对齐表达' },
    { id: 'common-region', name: '同域原则', hint: '共同区域表达所属关系，避免无意义嵌套' },
    { id: 'inverted-pyramid', name: '倒金字塔', hint: '优先呈现结论、关键结果与主要行动' },
    { id: 'whitespace', name: '留白策略', hint: '按用户与任务决定密度，不机械追求极简' },
    { id: 'fitts', name: '菲茨定律', hint: '高频操作易到达，命中区域足够' },
    { id: 'doherty', name: '多尔蒂门槛', hint: '操作后尽快给真实、明确、可感知的反馈' },
    { id: 'postel', name: '伯斯塔尔法则', hint: '宽容输入，严格校验，明确错误' },
    { id: 'tesler', name: '特斯勒定律', hint: '系统承担可自动处理的复杂性，重要决定仍归用户' },
    { id: 'jakob', name: '雅各布定律', hint: '优先采用用户熟悉的模式' },
    { id: 'affordance', name: '功能可供性', hint: '操作外观应准确暗示操作能力' },
    { id: 'parkinson', name: '帕金森定律', hint: '长任务可以分成有明确终点的阶段' },
    { id: 'occam', name: '奥卡姆剃刀', hint: '删除没有信息、功能或审美价值的实体' },
    { id: 'form-follows-function', name: '形式服从功能', hint: '选择最能支持当前任务的形式' },
    { id: 'aesthetic-usability', name: '美即好用效应', hint: '提升美感，但不得用美感代替可用性验证' }
  ];

  const RULE_NAMES = RULES.map((r) => r.name);

  CR.catalog = {
    COMPONENTS,
    CONTAINERS,
    ACTIONS,
    MOTIONS,
    MODES,
    RULES,
    RULE_NAMES,
    SCHEMA_VERSION: '1.0'
  };
})();

````

### src/core/llm.js

````js
/* ============================================================
   llm.js · 可选的大模型通道（OpenAI 兼容 /chat/completions）
   没有密钥时，整套工具依靠本地设计决策引擎运行。
   有密钥时，布局与风格由模型生成，但：
   - data 层永远用本地可信数据覆盖
   - 输出必须过 schema.normalize 白名单校验
   - 失败会带错误信息重试一次，再失败交回本地引擎
   ============================================================ */
(function () {
  const CR = (window.CR = window.CR || {});

  const STORAGE_KEY = 'cr.llm.config.v1';

  const PRESETS = {
    deepseek: { label: 'DeepSeek', baseUrl: 'https://api.deepseek.com/v1', model: 'deepseek-chat' },
    openai: { label: 'OpenAI', baseUrl: 'https://api.openai.com/v1', model: 'gpt-4o-mini' },
    moonshot: { label: 'Moonshot', baseUrl: 'https://api.moonshot.cn/v1', model: 'moonshot-v1-8k' },
    custom: { label: '自定义', baseUrl: '', model: '' }
  };

  function loadConfig() {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      const cfg = raw ? JSON.parse(raw) : {};
      return Object.assign({ enabled: false, baseUrl: PRESETS.deepseek.baseUrl, model: PRESETS.deepseek.model, apiKey: '', preset: 'deepseek' }, cfg);
    } catch (e) {
      return { enabled: false, baseUrl: PRESETS.deepseek.baseUrl, model: PRESETS.deepseek.model, apiKey: '', preset: 'deepseek' };
    }
  }

  function saveConfig(cfg) {
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(cfg)); } catch (e) { /* 忽略存储失败 */ }
  }

  function isUsable(cfg) {
    return !!(cfg && cfg.enabled && cfg.baseUrl && cfg.model && cfg.apiKey);
  }

  async function chat(cfg, messages, opts) {
    opts = opts || {};
    const ctrl = new AbortController();
    const timer = setTimeout(() => ctrl.abort(), opts.timeoutMs || 60000);
    try {
      const url = String(cfg.baseUrl).replace(/\/+$/, '') + '/chat/completions';
      const resp = await fetch(url, {
        method: 'POST',
        signal: ctrl.signal,
        headers: { 'Content-Type': 'application/json', 'Authorization': 'Bearer ' + cfg.apiKey },
        body: JSON.stringify({ model: cfg.model, messages: messages, temperature: opts.temperature == null ? 0.2 : opts.temperature, stream: false })
      });
      const text = await resp.text();
      if (!resp.ok) {
        let msg = text.slice(0, 300);
        try { const j = JSON.parse(text); msg = (j.error && (j.error.message || j.error)) || msg; } catch (e) { /* 保持原文 */ }
        throw new Error('接口返回 ' + resp.status + '：' + msg);
      }
      let json;
      try { json = JSON.parse(text); } catch (e) { throw new Error('接口返回的不是 JSON'); }
      const content = json && json.choices && json.choices[0] && json.choices[0].message && json.choices[0].message.content;
      if (!content) throw new Error('模型没有返回内容');
      return String(content);
    } catch (e) {
      if (e && e.name === 'AbortError') throw new Error('请求超时（' + Math.round((opts.timeoutMs || 60000) / 1000) + ' 秒），可能是网络或跨域限制');
      throw e;
    } finally {
      clearTimeout(timer);
    }
  }

  function extractJson(text) {
    let s = String(text || '').trim();
    s = s.replace(/^```(?:json)?\s*/i, '').replace(/```\s*$/i, '').trim();
    const start = s.indexOf('{');
    const end = s.lastIndexOf('}');
    if (start === -1 || end === -1 || end <= start) throw new Error('输出里找不到 JSON 对象');
    return JSON.parse(s.slice(start, end + 1));
  }

  const REPAIR_CODES = ['UNKNOWN_COMPONENT', 'UNKNOWN_MOTION', 'UNKNOWN_ACTION', 'UNKNOWN_EVENT', 'INVALID_NODE', 'EMPTY_LAYOUT', 'NODE_LIMIT', 'DEPTH_LIMIT'];

  /**
   * 请求模型生成/修改 RenderSchema。
   * 成功返回 { ok:true, schema, attempts, warnings }
   * 失败抛出带可读信息的 Error（调用方负责回退本地引擎）
   */
  async function generate(args) {
    const cfg = args.cfg;
    if (!isUsable(cfg)) throw new Error('模型通道未启用或未填写完整');
    const trustedData = args.trustedData;
    const prompt = CR.prompt.build({
      purpose: args.purpose || 'generate',
      mode: args.instruction === '对比' ? 'comparison' : undefined,
      rawText: args.rawText,
      data: trustedData,
      schema: args.schema,
      instruction: args.instruction,
      env: args.env,
      prefs: args.prefs
    });

    // 首次生成时让模型自己选 mode；这里给一个宽松默认
    const messages = [
      { role: 'system', content: prompt.system },
      { role: 'user', content: prompt.user }
    ];

    let lastErr = null;
    let schema = null;
    for (let attempt = 1; attempt <= 2; attempt++) {
      let content;
      try {
        content = await chat(cfg, messages, { timeoutMs: args.timeoutMs });
      } catch (e) {
        throw e;
      }
      try {
        const parsed = extractJson(content);
        if (!parsed || typeof parsed !== 'object' || Array.isArray(parsed)) throw new Error('顶层不是 JSON 对象');
        // 关键：data 永远使用本地可信数据，模型无权改写事实
        const merged = Object.assign({}, parsed, { data: trustedData, version: args.version || 1 });
        if (!merged.theme) merged.theme = 'light';
        const normalized = CR.schema.normalize(merged);
        const bad = normalized.warnings.filter((w) => REPAIR_CODES.indexOf(w.code) >= 0);
        schema = normalized;
        if (!bad.length) return { ok: true, schema: normalized, attempts: attempt, warnings: normalized.warnings };
        // 有严重协议问题时带反馈重试一次
        lastErr = new Error('模型输出包含不受支持的声明：' + bad.map((w) => w.message).join('；'));
        if (attempt === 1) {
          messages.push({ role: 'assistant', content: content });
          messages.push({ role: 'user', content: '上面的 JSON 未通过协议校验：' + bad.map((w) => w.message).join('；') + '。请只修正这些问题并重新输出完整 JSON，不要输出解释文字，不要代码围栏。' });
        }
      } catch (e) {
        lastErr = e;
        if (attempt === 1) {
          messages.push({ role: 'assistant', content: String(content || '').slice(0, 4000) });
          messages.push({ role: 'user', content: '你上面的输出不是合法的单个 JSON 对象（' + e.message + '）。请只输出一个 JSON 对象，不要代码围栏，不要任何解释文字。' });
        }
      }
    }
    throw lastErr || new Error('模型输出未能通过校验');
  }

  async function test(cfg) {
    const content = await chat(cfg, [
      { role: 'system', content: '你是连通性测试助手，只回复两个字：正常' },
      { role: 'user', content: '测试' }
    ], { timeoutMs: 20000, temperature: 0 });
    return String(content).slice(0, 40);
  }

  CR.llm = { PRESETS, loadConfig, saveConfig, isUsable, chat, generate, test, extractJson };
})();

````
