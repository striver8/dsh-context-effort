# 0.1.2 稳定性修复（宿主 DSH 0.2.2-rc.5）

0.1.1 解决了 DSH 0.2.2 上面板打不开的问题。本版逐项排查后修掉 8 处会导致
**加载失败、IPC 抖动、写入竞态或显示异常**的问题，源码 `src/client/index.js`
与构建产物 `lib/client.js` 同步。

## 修复

| ID | 级别 | 问题 | 修法 |
|---|---|---|---|
| I-6 + I-7 | 高 | 模块级 `inject` 与 `ctx.inject` 把 `configForms`、`remote.llm` 列为硬依赖；宿主缺任一服务时**整插件加载失败**，连上下文计量一起消失 | 两处依赖都裁到最小集 `slots / modelDirectories / sessions / remote`。写模型配置是增强能力：继续走 `scope.get('remote.llm')`（经 `ReflectService.get`，不经属性守卫）惰性获取；属性访问路径由 `resolveSettingsNs` 内的 try/catch 兜底返回 `undefined`，只表现为"不可编辑"，不影响加载 |
| I-4 | 高 | 读容量的 `useEffect` 依赖里含 `current` 对象引用；每次切 effort / 选模型都重新触发两次 IPC（`resolveSettingsNs` + `readModelCapacity`） | 依赖只保留 `modelKey`（`provider\0model` 已唯一标识目标模型），最新 `current` 通过 `currentRef` 在 effect 内读取 |
| I-8 | 高 | `enableEfforts` 把 `reasoningEfforts` 写进模型配置后没有等 `load()` 完成就 `select()`；宿主目录尚未刷新 efforts 元数据，select 被拒（effort not offered） | `await load()`，加载失败由 try/catch 吞掉，后续由 `select` 自身报错 |
| I-1 | 中 | `usedTokens > contextWindow` 时百分比 > 100%，SVG 弧长溢出，圆环画破 | 百分比钳到 `[0, 100]` |
| I-2 | 中 | 宿主偶发上报 `contextWindow` 为 `0` / `NaN` / 负数，百分比变成 `Infinity%`，SVG `stroke-dasharray` 为 NaN | `contextOccupancy` 对非有限或非正的容量、负的用量直接返回 `null`，渲染"等待上报" |
| I-5 | 中 | `usePanelPosition` 首帧两次独立 `requestAnimationFrame` 在同一帧各算一次 | 改为链式：第一次算完再调度第二次 |
| I-9 | 中 | 面板里选模型时传 `model.reasoning?.defaultEffort`，强行覆盖用户已选的 effort | 改传 `undefined`，让宿主 `directory.select` 走 `retainEffort` 保留用户当前等级，新模型不支持时才回退默认 |
| I-10 | 中 | `installCss` 见到同 `data-plugin-css` 的 `<style>` 就直接返回；HMR / 插件热更后旧样式残留 | 已存在时比对内容，不一致直接覆盖 `textContent` |

版本号 0.1.1 → 0.1.2，无破坏性改动；仍要求 DSH `>= 0.2.1-rc.2`。

## 验证

```
node --check lib/client.js
node --check src/client/index.js（转 .mjs）
```

已装进 DSH 0.2.2-rc.5（desktop profile）运行：插件 `enabled` + `active`，
输入区控件显示「上下文 ~157K / 1M · 跟随模型默认」，占用比例与状态栏一致。

## 安装

```
dsh plugin add https://github.com/striver8/dsh-context-effort/releases/download/v0.1.2/dsh-context-effort-0.1.2.tgz
```
