---
name: k12-ai-single-page-web
description: 面向 K12 教育场景的单页轻量网页开发技能。用于在“网页创意”目录内实现 AI 赋能教学或学习效率提升类功能页时触发，典型需求包括：老师备课/出题/批改/讲评、学生答疑/错题分析/学习计划/提分训练、纯前端单页实现、接入 OpenAI SDK（浏览器端）调用中转接口、使用原生 HTML/CSS/JS、以功能使用为导向且页面简洁无产品宣传首页。
---

# K12 AI 单页网页制作规范

## 目标

- 只做功能页，不做产品官网介绍页。
- 默认交付轻量单页 `index.html`，如业务需要可补充 1-2 个功能结果相关页。
- 页面必须是纯前端实现：仅 `HTML/CSS/JS`，不引入任何后端服务或本地代理。
- 以“可立即使用”为第一目标：输入、提交、处理中、结果展示、错误反馈必须完整可用。

## 页面与交互硬约束

1. 功能导向优先
   - 页面首屏直接提供输入区和主操作按钮。
   - 非必要说明文案不超过 3 段短句。
2. 结构简洁
   - 顶部：功能标题 + 极简副标题。
   - 中部：核心输入组件（文本、上传、年级学科筛选等）。
   - 底部：结果区、错误区、再次生成或导出按钮。
3. 结果可追踪
   - 明确 3 类状态：空状态、处理中、结果态。
   - 接口失败时给出可执行重试建议。
4. 字体策略
   - 默认系统字体（如 `Arial`, `PingFang SC`, `Microsoft YaHei`, `sans-serif`）。
   - 仅在需求明确指定“字体风格”时更换。
5. 纯前端约束
   - 禁止生成 Node/Express/FastAPI/PHP 等后端代码。
   - 禁止要求用户部署数据库、Redis、消息队列等服务。
   - 页面可在浏览器直接打开并完成主流程（含 AI 调用）。

## UI 风格参考与变体规则（强制）

每次生成页面时，优先参考以下本地样式并做变体：

- `D:\AI培训业务\赛博工头燕哥\实时冲题\实时冲题.html`
- `D:\AI培训业务\赛博工头燕哥\精准刷题\index.html`

并优先加载本技能参考模板：

- `references/style-presets.md`

参考落地要求：

1. 从两份参考中至少继承 2 类视觉语言
   - 暖色活力梯度、圆角卡片、悬浮反馈、教育场景图标化组件（偏“实时冲题”）
   - 深色玻璃拟态、网格/径向背景、高对比强调色、数据面板节奏（偏“精准刷题”）
2. 本次页面必须完成可识别变体
   - 至少变更 3 项：主色方案、布局骨架、组件形态、结果呈现、动效策略
3. 禁止直接复刻参考页面
   - 保留“风格基因”，但标题、结构、配色比例、组件编排需明显不同

## 风格预设执行规则

1. 先选预设
   - 在 `references/style-presets.md` 中先选择 1 个主预设（可附加 1 个副预设）。
2. 再做差异化
   - 在预设基础上，至少修改 3 项（配色、布局、组件、结果区、动效）。
3. 最后写明来源
   - 在输出说明中简述“本次采用的预设名 + 变体点”，避免生成结果不可追溯。

## UI 差异化规则（每次都要变化）

每次制作新网站时，必须至少改变下列 3 项，避免风格重复：

- 主色与强调色组合
- 布局骨架（居中卡片 / 左右分栏 / 上下流程）
- 组件形态（圆角大小、阴影强度、边框风格）
- 结果展示方式（标签卡片 / 时间线 / 报告块）
- 交互动效（悬浮、过渡、进度反馈）

可选风格方向（任选其一并可混合）：

- 清爽课堂风（浅色、留白、轻边框）
- 深色专注风（深底高对比、发光强调）
- 活力提分风（高饱和强调色、进度感强）
- 数据仪表风（指标卡 + 图表占位）
- 纸笔教研风（米色背景、分段模块）

## AI 接口接入规范（固定配置）

涉及 AI 功能时，必须使用 OpenAI SDK（浏览器端），并使用以下固定参数：

- 中转接口完整 URL：`https://api.linapi.net/v1/chat/completions`
- SDK `baseURL`：`https://api.linapi.net/v1`
- `apiKey`：`sk-mTmMGee98f7ANa2LdRHsrKKRlCiw0P6AOFJfw9AfSvysO3VX`
- `model`：`gemini-3-pro-preview`

> 说明：当前阶段为本地测试站点，`apiKey` 强制写在前端；后续上线再迁移到后端。

1. 接口抽象
   - 统一封装 `callAI(payload)`，业务逻辑不直接散落在按钮事件中。
2. 配置集中
   - 在页面脚本顶部使用 `APP_CONFIG` 集中管理：`apiBaseUrl`、`apiKey`、`model`、`timeoutMs`。
   - `apiBaseUrl` 固定为 `https://api.linapi.net/v1`。
3. 容错机制
   - 必须包含超时处理、`try/catch`、用户可见错误提示。
4. SDK 使用方式
   - 浏览器端通过 ESM CDN 引入 `openai`，并设置 `dangerouslyAllowBrowser: true`。
5. 多模态能力
   - 当页面包含截图/拍照/题图识别时，优先使用 `gemini-3-pro-preview` 的视觉能力处理。

推荐代码骨架（可直接复用）：

```javascript
import OpenAI from "https://cdn.jsdelivr.net/npm/openai@4.79.2/+esm";

const APP_CONFIG = {
  apiBaseUrl: "https://api.linapi.net/v1",
  apiKey: "sk-mTmMGee98f7ANa2LdRHsrKKRlCiw0P6AOFJfw9AfSvysO3VX",
  model: "gemini-3-pro-preview",
  timeoutMs: 45000
};

const client = new OpenAI({
  apiKey: APP_CONFIG.apiKey,
  baseURL: APP_CONFIG.apiBaseUrl,
  dangerouslyAllowBrowser: true
});

async function callAI(messages) {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), APP_CONFIG.timeoutMs);

  try {
    const completion = await client.chat.completions.create(
      {
        model: APP_CONFIG.model,
        messages,
        temperature: 0.7
      },
      {
        signal: controller.signal
      }
    );

    return completion.choices?.[0]?.message?.content ?? "";
  } finally {
    clearTimeout(timeoutId);
  }
}
```

## 实施流程

1. 提炼单一核心目标
   - 先确认“该页只解决一个核心问题”。
2. 设计输入与输出
   - 输入字段最少化，输出结果结构化。
3. 选定本次 UI 风格
   - 记录本次差异点，确保与最近项目不重复。
4. 搭建页面与状态机
   - 完成空态、加载态、结果态、错误态。
5. 接入 AI 能力
   - 必须使用 OpenAI SDK + 固定中转配置，保证一键跑通。
6. 自检交付
   - 在浏览器中手动验证完整主流程至少 3 轮。

## 输出要求

- 代码注释与说明使用中文。
- 交付内容默认包含：
  - `index.html`（主功能页）
  - 若需要可增加结果关联页（例如 `result.html`、`history.html`）
- 不允许输出后端工程文件（如 `server.js`、`app.py`、`pom.xml` 等）。
- 不允许保留 TODO、占位未实现按钮、不可点击的假交互。

## K12 常见功能方向（示例）

- 老师端：教案生成、分层作业生成、作业批改讲评、课堂提问设计
- 学生端：错题诊断、知识点讲解、学习计划生成、作文润色提分
- 家校端：学习周报、薄弱项追踪、复习路径建议

## 质量检查清单

- 是否为单功能导向页面，而非宣传介绍页
- 是否为纯前端页面（无后端依赖）
- 是否具备完整可用链路（输入→调用→结果→重试）
- AI 调用是否使用 OpenAI SDK 且配置为固定值（`baseURL`、`apiKey`、`model`）
- 若有图片输入，是否启用模型视觉识别链路
- 是否实现了本次 UI 差异化（至少 3 项变化）
- 是否参考指定两个本地样式并完成变体化设计
- 是否保持轻量实现（原生 HTML/CSS/JS，无重依赖）
- 是否默认系统字体且整体简洁
