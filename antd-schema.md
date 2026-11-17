# @backend-platform/antd-schema

把后台页面描述成 Schema，而不是手写一整页 React 组件。这个包适合“页面结构重复、字段和动作经常变化、希望把页面定义数据化”的场景。

## 包里提供什么

- `SchemaRenderer`
  把 schema 渲染成页面
- 一组内置 renderer
  `viewport`、`card`、`flex`、`form`、`query-list`、`infinite-list`、`table`、`descriptions`、`service` 等
- 一组 schema 类型定义
  例如 `ViewportSchema`、`FormSchema`、`TableSchema`
- `renderArray`
  用于在自定义 renderer 中复用渲染管线
- `createSchemaScope` 与 `SchemaScope`
  通过可选的 scope 属性隔离实例，或显式共享命名数据
- 递归类型与校验入口
  `SchemaNodeInput`、`SchemaDocumentInput`、`SchemaNode`、`SchemaDocument`、`schemaNodeSchema`、`schemaDocumentSchema`

根入口导入时会自动注册内置 renderer，这是源码里的重要行为，所以推荐优先从根入口消费。

## 安装

本文对应 `@backend-platform/antd-schema@2.1.0`，该版本使用 React Toolkit `^3.0.0` 的业务请求客户端。安装前先配置公司 GitLab Registry，配置见 [React Toolkit 安装说明](./react-toolkit.md#安装)。

```bash
pnpm add @backend-platform/antd-schema@2.1.0
```

常见依赖组合：

- `react` / `react-dom` `^19.2.0`
- `antd` `^6.0.0`
- `react-router` `^7.9.6`
- `@tanstack/react-query` `^5.90.10`
- `@backend-platform/react-toolkit` `^3.0.0`

## 从 1.x 升级与请求接入

根入口是唯一公开 JS / 类型入口。它会注册内置 renderers；不要导入包内源码或另设项目请求 Hook。

应用需提供 `QueryClientProvider` 和 `ToolkitProvider`，并引入 Toolkit 样式。下面的页面示例假设应用入口已经完成配置：

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { ToolkitProvider } from '@backend-platform/react-toolkit'
import { App } from 'antd'
import '@backend-platform/react-toolkit/style.css'

const queryClient = new QueryClient()

export function SchemaApp() {
  return (
    <QueryClientProvider client={queryClient}>
      <App>
        <ToolkitProvider>
          <UsersPage />
        </ToolkitProvider>
      </App>
    </QueryClientProvider>
  )
}
```

通过 `ToolkitProvider.requestClient.hooks` 定义项目的请求头、业务码校验、错误通知和路由跳转，完整示例见 [Toolkit 请求拦截器](./react-toolkit.md#项目统一拦截器)。旧的 `notifyError`、`redirect`、`getErrorMessage` 配置已移除。

- Schema 的业务请求使用公开 `useToolkitClient`；嵌套 Provider 的 API 地址、App-ID 策略和项目拦截器会作用于相应子树。
- `AuthButton` / 权限校验等 Toolkit 平台请求仍使用内部客户端，独立于项目拦截器。
- 项目业务码和错误提示不再由平台默认协议决定。在 `afterResponse` 中校验响应或抛错，在 `onError` 中处理 HTTP、业务、网络、超时和解析错误；主动取消不会触发错误通知。
- 用稳定的 hooks 函数注册拦截器；需要最新组件状态时使用 ref。每次渲染重新创建函数会改变客户端身份，可能重新请求、清空弹窗内容或取消下载。
- `query-list` / `infinite-list` 通过 Toolkit 列表层发请求。`table` 和远程 `select` 使用带请求作用域的查询键，并把 Query 的 signal 交给客户端。
- `service`、弹窗和下载在卸载、客户端变化或会话变化时取消请求，异步结果写回 store / 保存文件前再次检查信号。会话切换会清空 Schema 共享数据 Map。
- Schema 参数映射、JMESPath 和响应数据提取由包内统一适配；拦截器不会自动改变这些数据格式。

当前请求结果适配：

| renderer | 期望响应 |
| --- | --- |
| `query-list` | `{ data: { rows, total } }` 或直接 `{ rows, total }` |
| `table` | `response.data` 为数组时作为远程表格数据，否则使用空数组 |
| `select` 的 `source` | `response.options` 作为候选项 |
| `service` / 远程弹窗 | 同时兼容 `{ data: value }` 和旧 `{ data: { data: value } }`；提取结果写入配置的 store 或作为弹窗数据源，保留显式 `null` / `undefined` |
| 下载按钮 | 原始 Response，读取 `content-disposition` 和 blob 后保存；取消后不保存 |

`params` 和 `body` 分别映射；只配置 body 而没有 params 时，body 仍参与模板替换。列表未提供映射时保留默认分页、筛选请求数据。表单初次写入共享 store 时先取 fields 的 value，再由 initialValues 覆盖；已有 store 数据不会被初始化覆盖。`service` 的 URL、方法、映射或客户端变化会重新执行，请谨慎配置有副作用的 POST 请求。

## SchemaRenderer 与状态作用域（2.1.0）

```ts
interface SchemaRendererProps {
  schema?: ViewportSchema
  scope?: 'legacy' | 'isolated' | SchemaScope
}
```

未提供 schema 时不渲染。scope 是 React 属性，不增加或改变 JSON 字段；现有 `<SchemaRenderer schema={schema} />` 调用保留。

| scope | 行为 |
| --- | --- |
| 省略 | 继承祖先作用域；顶层默认沿用全局共享数据。 |
| `legacy` | 显式使用原有全局共享数据，连到同一个 `storeId / storeIdRef`。 |
| `isolated` | 为当前渲染实例创建私有作用域，相同 JSON 和相同 storeId 不会跨实例覆盖。 |
| `createSchemaScope()` 对象 | 在相同有效请求上下文中共享命名数据；调用方需保持对象稳定。 |

隔离模式需位于 ToolkitProvider 内。两个使用相同 JSON 的私有实例可直接写成：

```tsx
import { SchemaRenderer } from '@backend-platform/antd-schema'
import type { SchemaDocumentInput } from '@backend-platform/antd-schema'

export function IndependentViews({ schema }: { schema: SchemaDocumentInput }) {
  return (
    <>
      <SchemaRenderer schema={schema} scope="isolated" />
      <SchemaRenderer schema={schema} scope="isolated" />
    </>
  )
}
```

跨渲染根共享命名数据时，使用稳定的 scope 对象：

```tsx
import { useState } from 'react'
import { createSchemaScope, SchemaRenderer } from '@backend-platform/antd-schema'
import type { SchemaDocumentInput } from '@backend-platform/antd-schema'

export function SharedViews({ left, right }: { left: SchemaDocumentInput; right: SchemaDocumentInput }) {
  const [scope] = useState(createSchemaScope)
  return (
    <>
      <SchemaRenderer schema={left} scope={scope} />
      <SchemaRenderer schema={right} scope={scope} />
    </>
  )
}
```

- 显式共享只共享 `storeId / storeIdRef` 数据；各渲染根的列表 identifier、分页/游标状态以及远程 Table、Select 查询缓存仍独立。
- 命名数据同时按 Toolkit 有效 API 地址、App-ID 和登录会话分区。游戏模式切换游戏会切换分区，同一 scope 存活期间切回可恢复该分区的数据和表单初始值；global 请求模式不因侧栏选择游戏而重置。
- 隔离模式的表单从对应分区初始化，也支持无 storeId 表单的字段默认值和 initialValues；兼容模式保留原有初始化行为。
- 弹窗通过 Portal 继承原作用域。卸载会同步取消该渲染根的命令式请求，不影响同一共享对象的其他渲染根；请求已完成但后续回调仍挂起时也不能写回或保存文件。
- 退出或换账号会清空旧会话分区并阻止旧写入；同一共享对象可在新会话继续使用。StrictMode effect 重放后，新一轮请求使用新信号。
- 私有 scope 随实例生命周期释放；共享对象存活时，可供以后重新挂载读取当前会话的数据，内部 WeakMap 不额外延长对象生命周期。

## 递归类型与配置校验（2.1.0）

| 公开入口 | 用途 |
| --- | --- |
| `SchemaNodeInput` | 严格的递归节点输入类型，允许省略各节点有默认值的字段。 |
| `SchemaDocumentInput` | 根节点为 viewport 的递归输入类型，推荐配合 `satisfies` 编写新配置。 |
| `SchemaNode` / `SchemaDocument` | 递归解析的输出类型，包含已填充的默认字段。 |
| `schemaNodeSchema` | 用 `.parse(value)` / `.safeParse(value)` 检查任意一个内置节点及其子树。 |
| `schemaDocumentSchema` | 同上，额外要求根节点为 viewport。 |

SchemaRenderer 在渲染前检查整个子树，包括尚未打开的弹窗；独立使用内置 renderer 时也检查对应子树。
错误继续交给现有 ErrorBoundary，并保留完整的 Zod issue 路径，例如 `body[0].body[0].actions[0].modal.body[0].text`。
后代组件共享预检上下文，避免每一层重复递归；解析仍同步进行，不延迟 Form.Item 注册。

```tsx
import type { SchemaDocumentInput } from '@backend-platform/antd-schema'
import { schemaDocumentSchema, SchemaRenderer } from '@backend-platform/antd-schema'

const schema = {
  type: 'viewport',
  body: [{ type: 'card', body: [{ type: 'span', text: 'Hello' }] }],
} satisfies SchemaDocumentInput

export function Example() {
  return <SchemaRenderer schema={schema} />
}

export function parseServerSchema(value: unknown) {
  const result = schemaDocumentSchema.safeParse(value)
  if (!result.success) throw result.error
  return result.data
}
```

递归覆盖布局 body、card.extra、form.fields、table.footer、列表 fields/extra/footer/actions 和 modal.body；actions 仍只允许 button，fields 保留原有支持的任意内置节点。
请求 params/body、表格行数据、表单默认值、style、modal.data 等业务对象不作为组件树递归。
未知节点类型、无效子节点以及循环的组件引用会报错；同一对象在不同分支复用不算循环。解析不修改原始配置。

原有 `ViewportSchema` 等宽松类型和各节点 schema 的 `.shape` / `.parse` 接口保留，不强制收紧既有调用。
下方字段表中的 `any[]` 描述兼容层；需要静态检查深层配置或整棵树运行时校验时，使用本节的递归类型和新入口。
有效旧 JSON 无需迁移，未知扩展字段沿用原有节点 schema 的处理；错误的隐藏节点现在会提前暴露。

## 模板、数据来源与列表行为

- params/body 的结构化映射仅解析整段 `${...}`，保留数字、布尔值、数组和对象类型；普通字符串原样保留，JMESPath 未命中或为 null 时得到 undefined。
- 文字节点、请求 URL 和 table.api 支持文本插值，嵌入式 `${...}` 转为字符串，缺失值为空字符串；沿用旧 URL 编码规则，不额外编码插值结果。
- 按钮在执行动作时读取 storeIdRef 的最新值，并只映射一次。未设置 storeIdRef 时使用当前行 source；显式引用的 store 不存在时，不回退到行数据。button.data / modal.data 不覆盖该来源。
- QueryList 的 params/body 保留 page、size 与原有合并优先级，headers 会写入请求。InfiniteList 的页码从 0 开始，继续使用 rowKey / hasMore，配置映射与游标参数沿用深合并规则。
- 列表 footer 读取最新回调数据：QueryList 使用响应 data（也兼容直接响应），InfiniteList 使用最后一页 data。列表行操作接收当前行；Table 和 Descriptions 按 storeIdRef 定向订阅。
- Form 初始化 store 时先收集 fields.value，再由 initialValues 覆盖；已有数据保留。隔离模式会把对应分区的数据同时用于控件初始值，兼容模式延续旧行为。

## 最小示例

```tsx
import { SchemaRenderer } from '@backend-platform/antd-schema'
import type { ViewportSchema } from '@backend-platform/antd-schema'

const schema: ViewportSchema = {
  type: 'viewport',
  body: [
    {
      type: 'card',
      title: '用户列表',
      body: [
        {
          type: 'query-list',
          identifier: 'users',
          rowKey: 'id',
          url: '/api/users',
          method: 'GET',
          columns: [
            { title: 'ID', dataIndex: 'id' },
            { title: '姓名', dataIndex: 'name' },
          ],
        },
      ],
    },
  ],
}

export default function UsersPage() {
  return <SchemaRenderer schema={schema} />
}
```

## 什么时候适合用

适合：

- 配置驱动型后台页面
- 后端或运营平台生成 JSON schema
- 想把字段、动作、布局沉淀为数据结构

不适合：

- 页面交互高度定制
- 组件状态机复杂
- 直接写 JSX 明显更简单的页面

## Schema 字段参考（由 `src/schemas` 定义）

下列说明与 **Zod schema 源码** 一致；`type` 为各节点必填字面量。除特别说明外，未列出的字段均为可选。

### 通用扩展（`baseSchema`）

多数节点在 `baseSchema` 上继续 `extend`：

| 字段 | 类型 | 说明 |
|------|------|------|
| `type` | `string` | 组件类型，对应注册表中的 renderer key。 |
| `storeId` | `string` | 可选。当前作用域中命名数据的 key，用于表单值、Service 和远程弹窗结果等；会话切换时清空。 |
| `storeIdRef` | `string` | 可选。引用其他节点的 `storeId`，从 store 读取关联数据。 |

`params` / `body` 等嵌套结构里，**仅当某个字符串值整段**为 `` `${...}` `` 形式时，花括号内会按 **JMESPath** 在当次请求使用的数据对象上求值并替换（例如列表筛选上下文、关联 `storeId` 的 store；具体 `source` 由各 renderer 传入）。普通字符串不会被当作表达式解析。

---

### `viewport`（`viewportSchema`）

| 字段 | 类型 | 说明 |
|------|------|------|
| `type` | `'viewport'` | 页面根，通常传给 `SchemaRenderer`。 |
| `body` | `any[]` | 可选。子 schema 数组。 |
| `data` | `Record<string, any>` | Schema 接受此字段；当前 ViewportRenderer 不用它建立数据源或初始化 store。 |

---

### `card`（`cardSchema`）

| 字段 | 类型 | 说明 |
|------|------|------|
| `type` | `'card'` | |
| `title` | `string` | 可选。卡片标题。 |
| `extra` | `any[]` | Schema 接受并递归校验此字段，当前 CardRenderer 不渲染 extra。 |
| `body` | `any[]` | 可选。卡片主体子节点；递归校验由统一预检和新校验入口完成。 |

---

### `flex`（`flexSchema`）

| 字段 | 类型 | 说明 |
|------|------|------|
| `type` | `'flex'` | |
| `vertical` | `boolean` | 可选。主轴是否为纵向（`flex-direction: column`）。 |
| `wrap` | `boolean` | 可选。是否换行。 |
| `justify` | `'flex-start' \| 'center' \| 'flex-end' \| 'space-between' \| 'space-around' \| 'space-evenly'` | 可选。主轴对齐。 |
| `align` | `'flex-start' \| 'center' \| 'flex-end' \| 'baseline' \| 'stretch'` | 可选。交叉轴对齐。 |
| `gap` | `number \| string` | 可选。间距。 |
| `body` | `any[]` | 可选。子节点。 |
| `style` | `Record<string, any>` | 可选。内联样式对象。 |

---

### `div`（`divSchema`）

| 字段 | 类型 | 说明 |
|------|------|------|
| `type` | `'div'` | |
| `body` | `any[]` | 可选。子节点。 |
| `style` | `Record<string, any>` | 可选。样式。 |

---

### `span`（`spanSchema`）

| 字段 | 类型 | 说明 |
|------|------|------|
| `type` | `'span'` | 插入 `span`，用于文字或字符串模板。 |
| `text` | `string` | 文案（必填）。 |

---

### `link`（`linkSchema`）

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `type` | `'link'` | | |
| `href` | `string` | | 必填。链接地址。 |
| `text` | `string` | | 可选。显示文案。 |
| `target` | `'_blank' \| '_self' \| '_parent' \| '_top'` | `'_blank'` | |
| `params` | `Record<string, any>` | | 可选。跳转查询参数。 |

---

### `form`（`formSchema`）

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `type` | `'form'` | | |
| `name` | `string` | | 可选。表单名。 |
| `preserve` | `boolean` | | 可选。字段值保留策略。 |
| `fields` | `any[]` | | 可选。表单项 schema 数组（如 `input-text`、`select` 等）。 |
| `initialValues` | `Record<string, any>` | | 可选。初始值。 |
| `layout` | `'horizontal' \| 'inline' \| 'vertical'` | `'horizontal'` | 表单布局。 |
| `labelWidth` | `number \| string` | | 可选。标签宽度；数字表示 24 栅格列数，字符串走 flex。 |
| `labelAlign` | `'left' \| 'right'` | | 可选。标签对齐。 |
| `clearOnDestroy` | `boolean` | | 可选。卸载时是否清空。 |
| `gutter` | `number \| [number, number]` | `10` | 栅格间隔；元组为 `[横向, 纵向]`。 |

---

### 表单项公共字段（`formItemSchema`）

凡由 `formItemSchema` 扩展的字段控件均包含：

| 字段 | 类型 | 说明 |
|------|------|------|
| `label` | `string` | 标签（必填）。 |
| `name` | `string` | 字段名（必填）。 |
| `preserve` | `boolean` | 可选。 |
| `span` | `number` | 可选。栅格占位。 |
| `value` | `any` | 可选。默认值，对应 Form.Item `initialValue`。 |
| `rules` | `object[]` | 可选。校验规则数组，每项可含：`type`（`'string' \| 'number' \| 'boolean' \| 'integer'`）、`required`、`message`、`min`、`max`（`min`/`max` 语义依赖 `type`，见 schema 内 `.describe`）。 |

在此基础上各控件增加 `type` 字面量及专有字段：

#### `input-text`

| 字段 | 说明 |
|------|------|
| `type` | `'input-text'` |
| `clearable` | 可选 `boolean`。 |

#### `input-number`

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `type` | `'input-number'` | |
| `clearable` | | 可选。 |
| `min` / `max` / `step` | | 可选 `number`。 |
| `width` | `'100px'` | 宽度。 |
| `controls` | `false` | 是否显示步进按钮。 |

#### `select`

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `type` | `'select'` | |
| `allowClear` | | 可选。清除按钮。 |
| `virtual` | | 可选。虚拟滚动。 |
| `showSearch` | | 可选。可搜索。 |
| `width` | `'100px'` | |
| `options` | | 可选。`{ label: string; value: string }[]`。 |
| `optionFilterProp` | `'label'` | 搜索过滤字段。 |
| `source` | | 可选。数据源标识。 |

#### `date-picker`

| 字段 | 说明 |
|------|------|
| `type` | `'date-picker'` |
| `showTime` | 可选。含时间。 |
| `showNow` | 可选。快捷「此刻」。 |
| `showWeek` | 可选。展示周。 |
| `utc` | 可选。UTC。 |

#### `date-range`

| 字段 | 说明 |
|------|------|
| `type` | `'date-range'` |
| `allowEmpty` | 可选 `[boolean, boolean]`，两端是否允许为空。 |
| `showTime` / `utc` | 可选。 |

Schema 描述：**值为数组类型**，请求模板中常用 `range[0]`、`range[1]` 等形式映射。

---

### `table`（`tableSchema`）

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `type` | `'table'` | | |
| `rowKey` | `string` | | 可选。行唯一键字段。 |
| `columns` | `object[]` | | 可选。列：`title`（必填）、`dataIndex`（可选，支持点路径）、`width`、`align`、`tpl`（模板，schema 标注暂时不支持）。 |
| `footer` | `any[]` | | 可选。表格底部子节点。 |
| `api` | `string` | | 可选。GET 拉数地址，**优先级高于 `data`**。 |
| `data` | `any[] \| string` | | 可选。静态数据或变量引用。 |
| `bordered` | `boolean` | | 可选。 |
| `size` | `'small' \| 'middle' \| 'large'` | `'middle'` | |
| `tableLayout` | `'fixed' \| 'auto'` | | 可选。 |
| `pagination` | `false \| { current?, pageSize?, total? }` | `false` | |

说明：需要分页筛选、与表单联动请求时，优先使用 **`query-list`**。

---

### `query-list`（`queryListSchema`）

注释约定接口体：`{ rows: any[]; total: number }`（或兼容扁平 `rows` / `total` 的响应，以渲染器实现为准）。

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `type` | `'query-list'` | | |
| `identifier` | `string` | | 可选。实例唯一标识；未提供时由实现生成。 |
| `url` | `string` | | **必填**。请求地址。 |
| `code` | `string` | | 可选。权限编号。 |
| `method` | `'GET' \| 'POST'` | `'GET'` | |
| `onePage` | `boolean` | | 可选。 |
| `headers` | `Record<string, any>` | | 可选。会传入列表 request 配置；项目 beforeRequest 仍可统一补充或调整请求头。 |
| `body` | `Record<string, any>` | | 可选。POST 体；支持模板占位。 |
| `params` | `Record<string, any>` | | 可选。查询参数；支持模板占位。 |
| `extra` | `any[]` | | 可选。表格额外配置。 |
| `actions` | `ButtonSchema[]` | | 可选。行操作按钮；行数据会沿树向下传递。 |
| `buttonsAlign` | `'left' \| 'right' \| 'bottom'` | | 可选。 |
| `formLayout` | 同 `form.layout` | | 与 `formSchema.shape.layout` 一致。 |
| `gutter` | 同 `form.gutter` | | |
| `fields` | 同 `form.fields` | | 筛选表单项。 |
| `initialValues` | 同 `form.initialValues` | | |
| `rowKey` | 同 `table.rowKey` | | |
| `tableLayout` | 同 `table.tableLayout` | | |
| `footer` | 同 `table.footer` | | |
| `columns` | 同 `table.columns` | | |

---

### `infinite-list`（`infiniteListSchema`）

注释约定接口体：`{ rows: any[]; rowKey: string; hasMore: boolean }`（以渲染器为准）。

| 字段 | 说明 |
|------|------|
| `type` | `'infinite-list'` |
| `identifier` | 可选，同 `query-list`。 |
| `url` | **必填**。 |
| `params` | 可选，支持模板占位。 |
| `code` | 可选，权限编号。 |
| `extra` / `actions` | 可选，含义同 `query-list`。 |
| `buttonsAlign` | 可选，`left` / `right` / `bottom`，与查询列表一致。 |
| `formLayout` / `gutter` / `fields` / `initialValues` | 同 `form` / `query-list` 对应字段。 |
| `rowKey` / `tableLayout` / `footer` / `columns` | 同 `table` 对应字段。 |

与 `query-list` 的差异（schema 层面）：**无** `method`、`headers`、`body`、`onePage` 字段定义；运行时固定 GET，页码从 0 开始。

---

### `descriptions`（`descriptionsSchema`）

接受的数据形态在源码注释中为：`{ label: string \| number; value: string \| number }[]`（具体取值以渲染器为准）。

| 字段 | 类型 | 说明 |
|------|------|------|
| `type` | `'descriptions'` | |
| `title` | `string` | 可选。 |
| `dataIndex` | `string` | 可选。JMESPath 表达式。 |
| `dataSource` | `any` | 可选。数据源。 |
| `column` | `number` | 可选。列数。 |

---

### `button`（`buttonSchema`）

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `type` | `'button'` | | |
| `code` | `string` | | 可选。权限编号。 |
| `buttonType` | `'primary' \| 'default' \| 'dashed' \| 'link' \| 'text'` | | 可选。 |
| `action` | `'modal' \| 'download'` | | 可选。 |
| `text` | `string` | | 可选。 |
| `data` | `any` | | 可选。自定义数据。 |
| `method` | `'GET' \| 'POST'` | | 可选，默认实现侧多为 GET。 |
| `url` | `string` | | 可选。请求地址。 |
| `params` / `body` | `Record<string, any>` | | 可选。 |
| `showLoading` | `boolean` | `true` | |
| `modal` | `{ title: string; body?: any[]; data?: Record<string, any>; width?: number }` | | `action === 'modal'` 时 **必填**。 |

**Zod 约束（`refine`）：**

- `action === 'download'` 时必须提供非空 `url`。
- `action === 'modal'` 时必须提供 `modal`。

---

### `service`（`serviceSchema`）

| 字段 | 类型 | 说明 |
|------|------|------|
| `type` | `'service'` | 请求外部服务，结果写入 store（与 `storeId` 配合使用）。 |
| `method` | `'GET' \| 'POST'` | 可选。 |
| `url` | `string` | 可选。 |
| `params` | `Record<string, any>` | 可选。 |
| `body` | `any` | 可选。 |

---

### 类型与导出入口

根入口完整导出下列 Zod schema 及对应类型：

- `baseSchema / BaseSchema`、`formItemSchema / FormItemSchema`。
- `buttonSchema / ButtonSchema`、`cardSchema / CardSchema`、`datePickerSchema / DatePickerSchema`、`dateRangeSchema / DateRangeSchema`。
- `descriptionsSchema / DescriptionsSchema`、`divSchema / DivSchema`、`flexSchema / FlexSchema`、`formSchema / FormSchema`。
- `infiniteListSchema / InfiniteListSchema`、`queryListSchema / QueryListSchema`、`tableSchema / TableSchema`。
- `inputNumberSchema / InputNumberSchema`、`inputTextSchema / InputTextSchema`、`linkSchema / LinkSchema`、`selectSchema / SelectSchema`。
- `serviceSchema / ServiceSchema`、`spanSchema / SpanSchema`、`viewportSchema / ViewportSchema`。

另导出 `SchemaType`、`SchemaRendererProps`、`SchemaScope`、`createSchemaScope`、递归输入/输出类型和两个递归校验 schema。
18 个内置组件均具名导出为对应的 `*Renderer`，例如 `QueryListRenderer`、`InfiniteListRenderer`、`DescriptionsRenderer`。
`registerRenderer`、内部 store、模板/请求辅助函数及按钮的 modal/download 实现不是根入口公开 API；实现文件保持扁平 `renderers/*.tsx`，不提供包源码子路径导入。

## 内置 renderer 词汇表

根入口当前会自动注册这些 renderer：

- `button`
- `card`
- `date-picker`
- `date-range`
- `descriptions`
- `div`
- `flex`
- `form`
- `infinite-list`
- `input-number`
- `input-text`
- `link`
- `query-list`
- `select`
- `service`
- `span`
- `table`
- `viewport`

如果你的页面基本能被这些块表达出来，这个包就很适合。
