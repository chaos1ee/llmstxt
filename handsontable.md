# @backend-platform/handsontable

本文对应 `@backend-platform/handsontable@2.0.1`。基于 Handsontable 16 的 React 19 表格封装，提供搜索、复制、自动行高和差异对比，并从根入口重新导出 Handsontable API。

## 安装与对等依赖

私有 Registry 配置见 [React Toolkit 安装说明](./react-toolkit.md#安装)，鉴权使用环境变量引用，不把真实凭据写进项目。

```bash
pnpm add @backend-platform/handsontable@2.0.1
```

应用需提供以下 peer dependencies：

| 包 | 范围 |
| --- | --- |
| `react` | `^19.2.0` |
| `antd` | `^6.0.0` |
| `handsontable` | `^16.1.1` |
| `@handsontable/react-wrapper` | `^16.1.1` |

它不依赖 Toolkit 请求客户端，不需要 ToolkitProvider。组件在浏览器中使用 DOM、视口和 Clipboard API。

## 最小示例

```tsx
import { Table, registerAllModules } from '@backend-platform/handsontable'
import '@backend-platform/handsontable/style.css'

// 启动时注册所需模块；也可按需注册插件、cell types 等。
registerAllModules()

export default function Example() {
  return <Table data={ [['姓名', '城市'], ['Alice', '北京']] } colHeaders rowHeaders readOnly />
}
```

## 公开入口

| 入口 | 内容 |
| --- | --- |
| `@backend-platform/handsontable` | `Table`、`DiffTable`、`useHeight`，公开类型与 Handsontable 原生 API |
| `@backend-platform/handsontable/style.css` | 组件样式 |

根入口公开类型包括 `TableProps`、`TableRef`、`DiffTableProps`、`HandsontableType`。`TableRef` 是 `HotTableRef`，通过 `ref.current?.hotInstance` 访问原生实例。

```tsx
import { Table } from '@backend-platform/handsontable'
import type { TableRef } from '@backend-platform/handsontable'
import { useRef } from 'react'

function WithRef() {
  const ref = useRef<TableRef>(null)
  return <Table ref={ref} data={ [['A', 'B']] } afterChange={changes => console.info(changes)} />
}
```

原生变更事件名为 `afterChange`，不是 `onAfterChange`。

## Table

`TableProps extends Omit<HotTableProps, 'width'>`，继承原生 wrapper 配置，并增加：

| 字段 | 类型 | 默认值 / 行为 |
| --- | --- | --- |
| `loading` | `boolean` | 为 true 时展示 AntD Skeleton |
| `toHTML` | `(instance: Handsontable) => string` | 复制时的 HTML 序列化；未设置时按全表生成 HTML |
| `toText` | `(instance: Handsontable) => string` | 复制时的纯文本序列化；未设置时用 tab 分列、换行分行 |
| `data` | 原生 `HotTableProps['data']` | 无数据时展示 AntD Empty；自动行高针对二维数组内容计算 |
| `height` | 原生 height | 不传时自动计算；显式值优先 |

运行时约定：

- 宽度固定为 `100%`；语言固定为内置 `zhCN`。组件注册中文语言包、AutoColumnSize 和 Search 插件。
- `rowHeights` 按内容自动计算：默认 23px，字符串多行按 `行数 × 21 + 1` 计算，并取同一行各列的最大值，列顺序不影响结果。
- 搜索输入防抖 200ms，不区分大小写，把搜索词作为普通文本而非正则表达式；统计各单元格内的匹配次数，支持前后循环导航。当前匹配橙色，其他匹配黄色。
- 先执行调用方 `afterRenderer`，再应用搜索高亮。不要依赖搜索后仍保留自定义 renderer 的任意 HTML 结构；差异标记场景会重建差异高亮。
- 当前封装固定传入 `licenseKey="non-commercial-and-evaluation"`，原生 props 中同名值会被覆盖；需要其他许可配置时应调整封装。

## DiffTable

```ts
interface DiffTableProps extends Omit<
  TableProps,
  'data' | 'cells' | 'fixedRowsTop' | 'fixedColumnsLeft' | 'toHTML'
> {
  header?: string[][]
  body?: string[][]
}
```

组件把 `header` 和 `body` 拼接为 data，冻结全部 header 行与第一列，并安装自己的 cell renderer 和 HTML 复制逻辑。

```tsx
import { DiffTable } from '@backend-platform/handsontable'

const header = [['变更', '姓名', '年龄']]
const body = [
  ['+++', 'Alice', '20'],
  ['---', 'Bob', '30'],
  ['', 'Carol', '25->26'],
]

export function Changes() {
  return <DiffTable header={header} body={body} colHeaders rowHeaders readOnly />
}
```

差异标记和优先级：

- 第一列包含 `->`：第一列标为编辑色。
- 第一列包含 `---` / `+++`：该行分别使用删除 / 新增背景，删除优先。
- `header[0][0] === '!'` 时，第一行对应列的 `---` / `+++` 也会标记整列。
- 非首列的 `旧值->新值`：在最后一个 `->` 处分割，旧值红底、新值绿底；行/列删除与新增标记优先于此样式。

内置差异渲染、搜索高亮与复制 HTML 均把原始单元格当作文本，完整转义 `<`、`>`、`&` 和引号；单元格里的标签不作为可执行 HTML。复制保留单元格元数据中的隐藏、合并信息和换行，并可附带差异背景。调用方自己提供的 renderer、`afterRenderer` 或 `toHTML` 仍由调用方保证输出正确。

## useHeight

```ts
declare function useHeight(
  data: Handsontable.GridSettings['data'],
  colHeaders?: Handsontable.GridSettings['colHeaders'],
  fixedRowsTop?: number, // 默认 0
  leftHeight?: number, // 默认 200
): number | 'auto'
```

- `colHeaders` 是原生列头配置，不是名为 autoCalculate 的布尔开关；有列头时增加 26px 列头高度。
- 可用高度为视口高度减去 `leftHeight`。
- 总高度能放下时返回 `'auto'`，否则返回可用高度。
- 冻结区域本身超过可用高度时，剩余行超过 10 行则额外展示前 10 行的计算高度，否则返回 `'auto'`。
- Table 自动高度调用时以存在原生列头的情况计算；显式 `height` 可覆盖结果。

内部 `useRowHeights` 不从根入口导出。

## 复制和原生 API

复制按钮读取完整数据区域，同时写入 `text/html` 和 `text/plain`，不是仅复制当前选中区域；依赖浏览器支持 `navigator.clipboard.write` 和 `ClipboardItem`。自定义 `toHTML` / `toText` 时可以改变序列化内容。

根入口导出 `Handsontable` 主类和原库根入口、editors、i18n、plugins、renderers、validators，以及 `registerAllModules`。例如：

```ts
import { Handsontable, registerAllModules, textRenderer } from '@backend-platform/handsontable'
import type { HandsontableType } from '@backend-platform/handsontable'
```

本封装的安全转义只覆盖内置功能。直接使用原生 Handsontable、第三方 HTML renderer 或自定义复制输出时，以相应 API 的行为为准。
