# @backend-platform/react-toolkit

基于 React 19、Ant Design 6、React Router 7 与 TanStack Query 5 的中后台工具包。它把后台项目里反复出现的权限校验、菜单加载、应用壳、分页列表、无限滚动列表、弹层表单和页面保活整理成了一套可复用约定。

## 安装

本文对应 `@backend-platform/react-toolkit@3.0.0`。公开 API 统一从根入口导入；仅样式、国际化工具及语言包保留独立入口。角色详情和编辑器的权限分类始终展开，列表随外层容器滚动并按可见范围虚拟渲染。

本包发布在公司 GitLab Registry。安装前，在项目 `.npmrc` 中配置 scope 与 token 环境变量引用：

```ini
@backend-platform:registry=https://gitlab-ee.funplus.io/api/v4/projects/1751/packages/npm/
//gitlab-ee.funplus.io/api/v4/projects/1751/packages/npm/:_authToken=${GITLAB_TOKEN}
//gitlab-ee.funplus.io/api/v4/packages/npm/:_authToken=${GITLAB_TOKEN}
```

由本机或 CI 环境提供具备包读取权限的 `GITLAB_TOKEN`，然后安装：

```bash
pnpm add @backend-platform/react-toolkit@3.0.0
```

对等依赖由业务项目提供：

- `react` `^19.2.0`
- `react-dom` `^19.2.0`
- `antd` `^6.0.0`
- `react-router` `^7.9.6`
- `@tanstack/react-query` `^5.90.10`

全局样式只需要引入一次：

```ts
import '@backend-platform/react-toolkit/style.css'
```

## 从 2.x 升级到 3.0

- 组件、Hooks、页面、路由、服务、常量、类型和 store 的旧子路径入口已移除，改为包根入口具名导入。保留 `style.css`、`locale` 与 `locale/*`。
- 移除 `notifyError`、`redirect`、`getErrorMessage` 及适配器/runtime 配置。通过 `ToolkitProvider.requestClient.hooks` 处理业务响应、通知和登录跳转。
- `KyClient` 仅是类型，不能再 `new KyClient()`，也不再暴露 `.instance`。React 中用 `useToolkitClient(options?)`，React 外用 `createKyClient(options, scope?)`。
- 项目请求使用业务客户端；Toolkit 的菜单、权限、SSO、CDK 和操作日志请求使用内部客户端，不执行项目拦截器。两类请求共用登录会话，但客户端实例和查询键分开。
- `QueryList` 默认错误通知交给项目拦截器；需要列表自己的提示时显式配置 `errorConfig.formatError`，避免与全局通知重复。
- 嵌套 Provider 现在支持局部配置。外部业务请求不再自动按平台业务码判断成功，也不自动通知或跳转；这部分必须在项目拦截器中定义。

## 快速开始

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { createRoot } from 'react-dom/client'
import { RouterProvider } from 'react-router'

import { AuthMode, CheckEndpoint, ToolkitProvider } from '@backend-platform/react-toolkit'
import '@backend-platform/react-toolkit/style.css'

import router from './router'

const queryClient = new QueryClient()

createRoot(document.getElementById('root')!).render(
  <QueryClientProvider client={queryClient}>
    <ToolkitProvider
      loginPath="/sign_in"
      homePath="/"
      sidebarCollapsible
      gameScoped
      authConfig={{
        mode: AuthMode.GROUP_BASED,
        checkEndpoint: CheckEndpoint.CHECK_V2,
      }}
    >
      <RouterProvider router={router} />
    </ToolkitProvider>
  </QueryClientProvider>,
)
```

使用前提：

- 数据查询组件必须位于 `QueryClientProvider` 内；它可以包裹 `ToolkitProvider`，也可以位于其内部
- `ToolkitProvider` 支持嵌套，配置由最近祖先继承并局部覆盖
- `loginPath` 默认是 `/sign_in`；显式传空值会报错

## 导入约定

```tsx
import {
  Layout, QueryList, ToolkitProvider, useFormModal,
  createToolkitStore, PermissionRoutesWrapper, useToolkitClient,
} from '@backend-platform/react-toolkit'
import type { KyClient, RequestHooks } from '@backend-platform/react-toolkit'
import zhCN from '@backend-platform/react-toolkit/locale/zh_CN'
import '@backend-platform/react-toolkit/style.css'
```

除 `style.css`、`locale` 和 `locale/*` 外，不使用其他包子路径。`useToolkitInternalClient` 属于 Toolkit 内部实现，不从包根入口导出。

## 模块导航

- [核心上下文与状态](#核心上下文与状态)
- [请求客户端、拦截器与会话](#请求客户端拦截器与会话)
- [布局、权限与导航](#布局权限与导航)
- [列表与筛选](#列表与筛选)
- [弹层与可见性](#弹层与可见性)
- [页面保活](#页面保活)
- [基础展示组件](#基础展示组件)
- [国际化](#国际化)
- [页面与路由片段](#页面与路由片段)
- [类型与工具](#类型与工具)
- [子路径与导出映射](#子路径与导出映射)

## 核心上下文与状态

这一组 API 负责整个工具包的运行上下文、持久化状态和外部读写入口。

### `ToolkitProvider`

导入：

```tsx
import { ToolkitProvider } from '@backend-platform/react-toolkit'
```

作用：

- 为子树提供配置和客户端缓存；登录、游戏、导航和布局状态继续共享同一全局 store
- 提供登录路径、首页路径、侧栏配置、游戏域配置、认证模式、文案包等上下文
- 所有依赖 `useToolkitStore`、`useAuth`、`useMenuList`、`useGames`、`Layout` 的能力都需要它

`ToolkitProviderProps` 实际是 `PropsWithChildren<DeepPartial<ContextSlice>>`。也就是说，除 `children` 外，你可以按需传入 `ContextSlice` 中的任意字段。

`ContextSlice` 字段如下：

| 字段                    | 类型                   | 默认值                                           | 说明                                                                             |
| ----------------------- | ---------------------- | ------------------------------------------------ | -------------------------------------------------------------------------------- |
| `requestClient` | `{ hooks?: RequestHooks } \| undefined` | `undefined` | 仅用于项目业务请求的拦截器 |
| `requestAppIdMode` | `'auto' \| 'global' \| 'game'` | `'auto'` | App-ID 策略 |
| `useGameApiV2`          | `boolean`              | `false`                                          | 是否使用 `/api/game/list` 游戏接口；会影响 `useGames` 和 `GameSelect` 的取值逻辑 |
| `apiBaseUrl`            | `string \| undefined`  | `undefined`                                      | 请求 base URL，供内部 `ky` 客户端读取                                            |
| `loginPath`             | `string`               | `'/sign_in'`                                     | 登录页路径；默认 `/sign_in`，显式空值会抛错                                                         |
| `homePath`              | `string`               | `'/'`                                            | 登录完成后默认首页                                                               |
| `sidebarWidth`          | `number \| undefined`  | `250`                                            | 侧边栏宽度                                                                       |
| `sidebarCollapsible`    | `boolean \| undefined` | `false`                                          | 侧边栏是否可折叠                                                                 |
| `gameScoped`            | `boolean \| undefined` | `false`                                          | 是否开启游戏作用域；为 `true` 时会出现游戏选择和 `RequireGame` 逻辑              |
| `locale`                | `Locale`               | `zh_CN`                                          | 文案包                                                                           |
| `authConfig`            | `AuthConfig`           | `{ mode: GAME_SCOPED, checkEndpoint: CHECK_V2 }` | 当前认证模式与权限校验接口版本                                                   |
| `userListSearchEnabled` | `boolean \| undefined` | `true`                                           | 内置权限用户页是否开启搜索等逻辑                                                 |

源码行为要点：

- `ToolkitProvider` 内部使用的是全局单例 store，而不是每次挂载都新建独立实例
- 嵌套时继承最近 Provider 的配置；`undefined` 继续继承，数组整体替换，`[]` 清除该阶段的拦截器。移除局部 props 时恢复父层或显式初始化基线。
- 每个 Provider 持有自己的客户端缓存；展示配置如语言或侧栏宽度变化不影响请求实例身份。
- 只有根 Provider 提交后同步 React 外的根配置；局部 Provider 不改写全局请求配置。
- `authConfig.mode` 不在 `AuthMode` 枚举内时会直接抛错

示例：

```tsx
<ToolkitProvider
  loginPath="/sign_in"
  homePath="/dashboard"
  sidebarCollapsible
  gameScoped
  authConfig={{
    mode: AuthMode.GROUP_BASED,
    checkEndpoint: CheckEndpoint.CHECK_V2,
  }}
>
  <App />
</ToolkitProvider>
```

### `useToolkitStore`

导入：

```tsx
import { useToolkitStore } from '@backend-platform/react-toolkit'
```

签名：

- `useToolkitStore(): ToolkitState`
- `useToolkitStore<T>(selector: (state: ToolkitState) => T): T`

用法：

- 不传 selector 时，返回完整状态
- 传 selector 时，返回选中的局部状态

源码行为要点：

- 这个 hook 依赖 `ToolkitProvider`
- 如果树上不存在 `ToolkitProvider`，会抛出带组件栈信息的错误

示例：

```tsx
const loginPath = useToolkitStore(state => state.context.loginPath)
const appId = useToolkitStore(state => state.game.appId)
const clear = useToolkitStore(state => state.clear)
```

### `toolkitStore`

导入：

```ts
import { toolkitStore } from '@backend-platform/react-toolkit'
```

作用：

- 暴露底层 `zustand` store，适合在非 React 场景中直接读写
- `toolkitStore.getState().context` 代表根配置；组件内 `useToolkitStore` 返回最近 Provider 的配置视图。`createToolkitStore` 和会话信号也从根入口导出。

`ToolkitState` 结构：

| 字段      | 说明                        |
| --------- | --------------------------- |
| `context` | 当前上下文配置              |
| `token`   | token、用户信息和内存 `sessionId`            |
| `game`    | 当前游戏 `appId`            |
| `layout`  | 侧栏折叠状态                |
| `nav`     | 当前展开/选中的导航项       |
| `clear()` | 清空 token 并清理持久化存储 |

示例：

```ts
toolkitStore.getState().token.setToken(jwt)
toolkitStore.getState().game.setAppId('1001')
toolkitStore.getState().clear()
```

### `createToolkitStore`

导入：

```ts
import { createToolkitStore } from '@backend-platform/react-toolkit'
```

签名：

```ts
;(initProps?: DeepPartial<ContextSlice>) => StoreApi<ToolkitState>
```

作用：

- 返回当前全局 `toolkitStore`
- 如果传入 `initProps`，会更新显式根配置基线和全局 `context`，供新挂载的根 Provider 继承；建议在挂载 React 前初始化。

源码行为要点：

- 虽然名字叫 `createToolkitStore`，但它不是创建多实例 store 的工厂
- 它更新的是同一个全局单例 store
- Provider 的配置和客户端缓存可以隔离；token、游戏、导航和布局状态仍共享，不能用它创建互不相干的登录会话。

示例：

```ts
createToolkitStore({
  loginPath: '/sign_in',
  homePath: '/dashboard',
})
```

### 根入口的状态类型

导入：

```ts
import type {
  ContextSlice,
  GameSlice,
  LayoutSlice,
  NavSlice,
  TokenSlice,
  ToolkitState,
  UserInfo,
} from '@backend-platform/react-toolkit'
```

说明：

- `UserInfo`：JWT 解码后的用户信息，当前包含 `authorityId`、`exp`
- `TokenSlice`：`sessionId`、`token`、`user`、`setToken`、`clearToken`；`sessionId` 仅在内存中维护。
- `GameSlice`：`appId`、`setAppId`
- `LayoutSlice`：`collapsed`、`toggleCollapsed`
- `NavSlice`：`openKeys`、`selectedKeys`、`setOpenKeys`、`setSelectedKeys`
- `ContextSlice`、`ToolkitState`：分别表示配置上下文和整棵 store 的完整类型

## 请求客户端、拦截器与会话

### 业务客户端与内部客户端

```tsx
import { useToolkitClient } from '@backend-platform/react-toolkit'

function UserPage() {
  const client = useToolkitClient()
  return <button onClick={() => void client.get('/api/users')}>加载</button>
}
```

- `useToolkitClient(options?: KyClientOptions)` 固定返回业务客户端，继承最近 Provider 的项目拦截器。内部页面的空状态、表单和其他业务插槽中调用它仍是业务请求。
- 内部服务使用私有 `useToolkitInternalClient()`，不继承项目拦截器。内部列表只把自身请求标记为内部请求，业务子树恢复业务类型。
- 相同 Provider、请求类型、API 地址、App-ID 策略、游戏、会话和请求配置复用客户端。两个类型的实例与查询键始终隔离。
- `QueryList`、`InfiniteList` 和 antd-schema 的项目业务请求使用业务客户端。`useAuth`、`useMenuList`、`useGames` 及内置页面的平台请求使用内部客户端。

### 项目统一拦截器

```tsx
import { HttpResponseError, ToolkitProvider } from '@backend-platform/react-toolkit'
import type { RequestHooks } from '@backend-platform/react-toolkit'
import { App } from 'antd'
import type { PropsWithChildren } from 'react'
import { useLayoutEffect, useRef, useState } from 'react'

function ProjectProvider({ children }: PropsWithChildren) {
  const { notification } = App.useApp()
  const latest = useRef(notification)
  useLayoutEffect(() => { latest.current = notification }, [notification])
  const [hooks] = useState<RequestHooks>(() => ({
    beforeRequest: [request => { request.headers.set('X-Project', 'admin') }],
    afterResponse: [async (_request, _options, response) => {
      if (!response.ok || !response.headers.get('content-type')?.includes('application/json')) return
      const data = await response.clone().json() as { code?: number; message?: string }
      // 示例项目约定 code=200 成功；请换成自己的业务协议。
      if (data.code !== undefined && data.code !== 200) {
        throw new HttpResponseError(data.message ?? '请求失败', response, data)
      }
    }],
    onError: [error => {
      latest.current.error({
        message: '请求失败',
        description: error instanceof Error ? error.message : String(error),
      })
    }],
  }))
  return <ToolkitProvider requestClient={{ hooks }}>{children}</ToolkitProvider>
}
```

将 `ProjectProvider` 放在 AntD `App` 内，并为业务查询提供 `QueryClientProvider`。`useState` 固定拦截器身份，ref 在提交后更新通知、路由或组件状态；回调执行时读 `ref.current`，避免每次渲染创建新函数导致客户端变化、查询重发或进行中的弹窗/下载请求被取消。不要在稳定回调中直接捕获会变化的初始状态。

| 阶段 | 参数与职责 |
| --- | --- |
| `beforeRequest` | Ky 原生 `(request, options, state)`；Toolkit 先注入 Token、App-ID 和会话信息，项目随后可修改请求 |
| `afterResponse` | Ky 原生 `(request, options, response, state)`；拿到响应副本，可校验业务协议、抛错或返回新 `Response` |
| `beforeRetry` | Ky 原生 `{ request, options, error, retryCount }`；默认重试关闭，显式配置 `retry` 后才触发 |
| `beforeError` | Ky 原生 HTTP 错误处理，不能覆盖网络和 JSON 解析等所有异常 |
| `onError` | `(error: unknown, context: RequestErrorContext)`；最终失败时执行一次，包含 HTTP、业务、网络、超时和解析异常，主动取消不执行 |

`RequestErrorContext` 包含 `url`、`method`、可选的 `request` / `response` 和请求 `options`。响应拦截器抛出普通 `Error` 时也保留响应上下文；真正没有收到响应时 `response` 为 `undefined`。`onError` 返回 `undefined` 保留异常，返回其他值替换异常，请求最终仍保持失败；返回值不是失败恢复后的成功数据。

客户端选项与单次请求选项的 hooks 追加执行：Provider → 当前 Hook → 单次请求。嵌套 Provider 的同阶段数组整体替换；`undefined` 继承，`[]` 清空。原生 `beforeRequest` 返回 `Request` 或 `Response` 会跳过剩余请求拦截器，`Response` 可以作为本地结果，语义与 Ky 一致。

普通重试读取最新 Token。`beforeRetry` 显式修改或删除 Authorization（包括返回新 `Request`）时，默认注入不会覆盖它。会话切换仍会使旧客户端和重试失效。

业务客户端不内置业务码成功判定、通知、凭证清理或登录跳转。项目需要在 `afterResponse` / `onError` 定义这些行为。处理 401/412 前，应比较 `context.request` 的 Authorization 与当前 token，避免旧 token 的迟到响应清理同账号刷新后的新凭证；异步读取错误体后、执行副作用前检查 `context.options.signal?.throwIfAborted()`。完整接入可参考源码仓库的 `react-web/src/Root.tsx` 和 `react-web/src/libs/request.ts`。

内部客户端独立校验 JSON 中出现的 `code`、`status`、`errno`（数值 `0`、`1`、`200` 视为成功），并处理平台通知、403，以及当前凭证的 401/412 清理和登录跳转。项目拦截器不能替换这些规则；内部请求使用发起时的登录路径快照。

### 方法、响应类型与 React 外调用

`KyClient` 仅是类型。客户端公开 `queryKey`、`get`、`post`、`put`、`delete`、`patch`、`request`，所有方法走同一请求入口；不公开可绕过会话检查的原生实例。

```ts
client.get<Result>('/api/users', { searchParams: { page: 1 } })
client.post<Result>('/api/users', { name: 'Alice' })
client.put<Result>('/api/users/1', { name: 'Bob' })
client.patch<Result>('/api/users/1', { active: true })
client.delete<Result>('/api/users/1')
client.request<Result>({ url: '/api/users', method: 'POST', json: { name: 'Alice' } })
```

- `get/delete(url, options?)`；`post/put/patch(url, data?, options?)`；`request({ url, method?, ...options })`。
- 普通对象请求体按 JSON 发送；字符串、FormData、URLSearchParams、Blob、ArrayBuffer 等按原始 body 发送。
- `RequestOptions` 在 Ky 选项基础上增加 `responseType`、`isGlobalMode` 和上述 hooks；默认 timeout 30 秒，默认 retry 为 0。
- 默认 `responseType: 'json'`；204/205 和空响应返回 `undefined`，非法 JSON 继续抛解析错误。支持 `text`、`arrayBuffer`、`formData`。
- 为保留下载响应头，`responseType: 'blob'` 实际返回原始 `Response`，随后自行 `await response.blob()`。

```ts
import { createKyClient } from '@backend-platform/react-toolkit'
import type { ContextSlice } from '@backend-platform/react-toolkit'

function clientOutsideReact(context: ContextSlice, appId?: string) {
  return createKyClient({ hooks: { onError: [error => console.error(error)] } }, { context, appId })
}
```

传 `scope` 会固定配置、游戏和当前会话，旧会话客户端不能用于新账号。省略 `scope` 的工厂客户端及全局 `kyClient` 读取当前根配置，不能推断组件祖先，也不会自动继承 Provider 的项目 hooks；通常应把组件取得的客户端传给非 React 代码。

### App-ID 策略和查询键

| `requestAppIdMode` | 行为 |
| --- | --- |
| `auto` | 显式 App-ID 请求头优先，然后 `isGlobalMode`，最后按是否有当前游戏选择游戏或 `global` |
| `global` | 始终 `App-ID: global`；游戏头或 `isGlobalMode:false` 冲突时抛 `AppIdPolicyError` |
| `game` | 必须先选择游戏；全局头、`isGlobalMode:true` 或其他游戏头冲突时抛错 |

严格策略冲突在 fetch 前失败。Header 与全局选项可以在客户端或单次请求设置，查询键按最终请求策略生成。

```tsx
const client = useToolkitClient()
const query = useQuery({
  queryKey: client.queryKey(['users'], { isGlobalMode: true }),
  queryFn: ({ signal }) => client.get('/api/users', { isGlobalMode: true, signal }),
})
```

`queryKey` 追加请求类型、会话、API 地址、最终 App-ID、认证配置和游戏 API 版本；不包含语言、侧栏等展示配置。项目自己的 TanStack 查询也应使用此方法，并向请求转发查询 `signal`。

### 会话保护

- 退出或换账号会递增 `token.sessionId`，取消上一会话的信号；两个客户端共享该保护。相同账号且 token 中 `authorityId` 相同的刷新保留会话编号，请求发送时读取最新 token。
- 请求和异步拦截器前后检查会话。即使自定义 fetch 忽略取消信号，迟到的成功响应或失败也不会继续交付给旧会话消费者，也不会继续执行后续拦截器。
- `getToolkitSessionSignal()` 从根入口取得当前会话信号。异步响应后的额外工作、写入项目 store、保存文件或其他副作用也应检查信号；SDK 无法撤销项目回调内部已经执行的副作用。
- Provider 和消费 Hook 会为关联 QueryClient 注册会话清理：移除旧会话的 Toolkit 查询和带作用域 mutation 记录，不清理无关查询键。
- Query 缓存清理不等于卸载组件或清空项目本地 state。需要换账号后重置保活页面和弹窗时，可按 `sessionId` 为页面树设置 React `key`。

## 布局、权限与导航

这一组 API 负责页面壳、权限控制、游戏选择、导航菜单以及相关服务 hook。

### `Layout`

导入：

```tsx
import { Layout } from '@backend-platform/react-toolkit'
```

作用：

- 渲染后台常见的侧边栏 + 顶部栏 + 内容区结构
- 集成了 `UserDropdown`、游戏选择、导航权限过滤、`RequireGame`

`LayoutProps<T extends Game>`：

| 字段          | 类型                               | 说明             |
| ------------- | ---------------------------------- | ---------------- |
| `title`       | `string \| undefined`              | 侧栏顶部标题     |
| `titleStyle`  | `CSSProperties \| undefined`       | 标题样式         |
| `subtitle`    | `string \| undefined`              | 副标题           |
| `navigation`  | `NavigationConfig \| undefined`    | 导航项与加载状态 |
| `gameSelect`  | `GameSelectConfig<T> \| undefined` | 游戏选择器配置   |
| `headerExtra` | `HeaderExtraConfig \| undefined`   | 顶栏左右扩展区域 |

相关类型：

- `NavigationConfig`：`{ items?: NavItem[]; loading?: boolean }`
- `HeaderExtra`：`{ key: Key; children: ReactNode }`
- `HeaderExtraConfig`：`{ left?: HeaderExtra[]; right?: HeaderExtra[] }`
- `GameSelectConfig<T>`：`filter`、`options`、`routeModeRules`、`onChange`
- `Game`：至少包含 `game_id`，也允许带额外字段

源码行为要点：

- 侧栏宽度、是否可折叠、是否开启游戏域不在 `LayoutProps` 里，而是来自 `ToolkitProvider`
- `navigation.items` 会先做权限过滤，再渲染到 antd `Menu`
- 菜单项可通过 `code` 指定权限码，通过 `permissionConfig` 配置检查请求。`isGlobalMode: true` 使用 `App-ID: global`，`false` 使用当前游戏，同一权限码可以在两个模式中分别检查。
- 子项全部被过滤后父菜单也隐藏。权限加载结束且导航数组为空时，侧栏显示 `Nav.emptyDescription`，中文为「暂无可访问菜单」。
- 业务项目可用 `RequireAuth` 显式保护路由，并与菜单项共用权限码和请求配置。
- `gameScoped` 为 `true` 时，顶栏会自动渲染 `GameSelect`
- 内容区会被 `RequireGame` 包一层；未选择游戏时不会继续渲染子内容

示例：

```tsx
<Layout
  title="Flow Admin"
  subtitle="Console"
  navigation={{
    items: navItems,
    loading: isMenuLoading,
  }}
  gameSelect={{
    routeModeRules: [{ rule: { path: '/overview', end: true }, mode: 'bypass' }],
    onChange: value => console.log('current game:', value),
  }}
>
  <KeepAliveOutlet />
</Layout>
```

### `GameSelectProps` 与路由模式类型

导入：

```ts
import type {
  GameSelectProps,
  GameSelectRouteMode,
  GameSelectRouteModeConfig,
  RouteMatchRule,
} from '@backend-platform/react-toolkit'
```

说明：

- `GameSelectProps<T>`：`filter`、`options`、`onChange`、`routeModeRules`
- `GameSelectRouteMode`：`'bypass' | 'locked' | 'default'`
- `GameSelectRouteModeConfig`：`{ rule: RouteMatchRule; mode: GameSelectRouteMode }`
- `RouteMatchRule`：`react-router` 的 `PathPattern` 或 `RegExp`

源码行为要点：

- `onChange` 实际拿到的是 `string`
- 当当前 `appId` 不在候选项里时，会自动选择第一个可用项
- 切换游戏时会先清空 `KeepAlive` 缓存，再失效除 `games.all` 之外的 React Query 查询

### `AuthButton`

导入：

```tsx
import { AuthButton } from '@backend-platform/react-toolkit'
```

作用：

- 根据权限码控制按钮的可用状态
- 内部基于 `useAuth` 自动发起权限请求

`AuthButtonProps` 继承 antd `ButtonProps`，并额外包含：

| 字段          | 类型                          | 说明                        |
| ------------- | ----------------------------- | --------------------------- |
| `code`        | `string \| string[] \| undefined` | 权限码，支持单个或多个 |
| `showLoading` | `boolean \| undefined`        | 请求中是否显示按钮 loading  |
| `config`      | `RequestOptions \| undefined` | 透传给 `useAuth` 的请求选项 |

源码行为要点：

- 多个权限码中任一通过即可启用按钮。
- `showLoading` 控制加载指示。按钮在权限不足时禁用，禁用时使用统一的无权限提示。

示例：

```tsx
<AuthButton code="user:create" type="primary">
  新建用户
</AuthButton>
```

### `RequireAuth`

导入：

```tsx
import { RequireAuth } from '@backend-platform/react-toolkit'
```

作用：

- 根据权限码决定是否渲染子树
- 加载时展示 `Spin`。权限数据未通过时保留当前 URL 并展示 403，返回按钮跳转到 `redirectPath`。

`RequireAuthProps`：

| 字段           | 类型                          | 说明                           |
| -------------- | ----------------------------- | ------------------------------ |
| `code`         | `string`                      | 单个权限码，必填               |
| `config`       | `RequestOptions \| undefined` | 请求选项                       |
| `redirectPath` | `string \| undefined`         | 403 页返回按钮目标，默认 `'/'` |
| `children`     | `ReactNode`                   | 仅检查允许时挂载               |

示例：

```tsx
<RequireAuth code="user:list" redirectPath="/dashboard">
  <UserListPage />
</RequireAuth>
```

### `RequireGame`

导入：

```tsx
import { RequireGame } from '@backend-platform/react-toolkit'
```

作用：

- 在开启游戏域时，阻止未选择游戏的页面继续渲染

`RequireGameProps`：

| 字段       | 类型                   | 说明                           |
| ---------- | ---------------------- | ------------------------------ |
| `bypass`   | `boolean \| undefined` | 是否跳过游戏校验，默认 `false` |
| `children` | `ReactNode`            | 子内容                         |

源码行为要点：

- 当 `gameScoped` 为 `false` 或 `bypass` 为 `true` 时，直接透传 children
- 当需要游戏域且正在拉取游戏列表时，会展示 `Spin`
- 当没有选中 `appId` 时，会展示空状态
- 当 `appId` 变化时，会用 `Fragment key={appId}` 强制重建子树

### `UserDropdown`

导入：

```tsx
import { UserDropdown } from '@backend-platform/react-toolkit'
```

作用：

- 渲染当前用户名称与退出登录菜单

参数：

- 无 props

源码行为要点：

- 展示的是 `user?.authorityId`
- 退出时调用 `toolkitStore.clear()`，再跳转到 `loginPath`。

### `useAuth`

导入：

```tsx
import { useAuth } from '@backend-platform/react-toolkit'
```

签名：

```ts
declare function useAuth(code?: string | string[], config?: RequestOptions): UseQueryResult<boolean | Record<string, boolean>>
```

作用：

- 调用权限校验接口
- 自动根据 `authConfig.checkEndpoint` 选择 `check` 或 `checkV2`

返回值：

- 保留 React Query 的常用字段，如 `isLoading`、`error`、`refetch`。
- `data` 的形状会根据参数变化：

| 调用方式                                  | `data` 类型               |
| ----------------------------------------- | ------------------------- |
| `useAuth('user:create')`                  | `boolean`                 |
| `useAuth(['user:create', 'user:update'])` | `Record<string, boolean>` |
| `useAuth()`                               | `true`，但不会发请求      |

源码行为要点：

- 未配置 `code` 或传空数组时直接允许且不发请求；空字符串仍作为权限码检查。
- 响应中的 `has_all` 为真时允许全部权限，否则读取对应权限码，缺失时返回 `false`。
- 权限请求使用内部客户端。查询键包含权限码、认证配置和 `isGlobalMode`，并追加 API、App-ID、类型和会话作用域；退出或换账号时清理旧缓存。请求失败可通过 `error` 读取，通过 `refetch` 手动重试。

示例：

```tsx
const { data: canCreate, isLoading, error, refetch } = useAuth('user:create')
```

### `useMenuList`

导入：

```tsx
import { useMenuList } from '@backend-platform/react-toolkit'
```

作用：

- 拉取顶部/侧边导航菜单数据

返回值：

- React Query 返回对象
- `data` 为 `MenuListItem[]`

源码行为要点：

- 请求地址固定为 `/api/usystem/menu/navbar`
- `APP_ID_HEADER` 会根据当前 `appId` 自动写入
- 当前路径等于 `loginPath` 时不会发请求

### `useGames`

导入：

```tsx
import { useGames } from '@backend-platform/react-toolkit'
```

`UseGamesOptions`：

| 字段      | 类型                   | 说明         |
| --------- | ---------------------- | ------------ |
| `enabled` | `boolean \| undefined` | 是否启用请求 |

源码行为要点：

- `enabled` 默认等于 `gameScoped === true`
- `useGameApiV2` 为 `true` 时，请求 `/api/game/list`
- 否则请求 `/api/usystem/game/all`
- 请求头始终带 `App-ID: global`

### `useAuthConfig` / `useAuthMode` / `useIs*`

导入：

```tsx
import {
  useAuthConfig,
  useAuthMode,
  useIsDirectRole,
  useIsGameScoped,
  useIsGroupBased,
  useIsRoleWithGame,
} from '@backend-platform/react-toolkit'
```

返回值：

| Hook                  | 返回         |
| --------------------- | ------------ |
| `useAuthConfig()`     | `AuthConfig` |
| `useAuthMode()`       | `AuthMode`   |
| `useIsDirectRole()`   | `boolean`    |
| `useIsGameScoped()`   | `boolean`    |
| `useIsGroupBased()`   | `boolean`    |
| `useIsRoleWithGame()` | `boolean`    |

用途：

- 页面根据认证模式切换字段和行为
- 路由模块、权限页、角色页读取当前生效模式

### 常量：`SSO_URL`、`APP_ID_HEADER`、`FRONTEND_ROUTE_PREFIX`

导入：

```ts
import { APP_ID_HEADER, FRONTEND_ROUTE_PREFIX, SSO_URL } from '@backend-platform/react-toolkit'
```

说明：

| 常量                    | 值                                                                        | 用途                             |
| ----------------------- | ------------------------------------------------------------------------- | -------------------------------- |
| `SSO_URL`               | `https://idaas.ifunplus.cn/enduser/api/application/plugin_FunPlus/sso/v1` | 内置登录页拼接 SSO 登录/登出地址 |
| `APP_ID_HEADER`         | `'App-ID'`                                                                | 游戏作用域请求头                 |
| `FRONTEND_ROUTE_PREFIX` | `'/console/'`                                                             | 前端路由前缀常量                 |

### 枚举与配置：`CheckEndpoint`、`AuthMode`、`AuthConfig`、`WILDCARD`

导入：

```ts
import { AuthMode, CheckEndpoint, WILDCARD, type AuthConfig } from '@backend-platform/react-toolkit'
```

说明：

- `CheckEndpoint.CHECK`：对应 `/api/usystem/user/check`
- `CheckEndpoint.CHECK_V2`：对应 `/api/usystem/user/checkV2`
- `AuthMode`：
  - `DIRECT_ROLE`
  - `DIRECT_ROLE_WITH_GAME`
  - `GAME_SCOPED`
  - `GROUP_BASED`
- `AuthConfig`：`{ mode: AuthMode; checkEndpoint: CheckEndpoint }`
- `WILDCARD`：字符串 `'*'`

## 列表与筛选

这一组 API 用于构建“筛选表单 + 表格 / 无限加载列表”的后台标准页面。

### `FilterFormWrapper`

导入：

```tsx
import { FilterFormWrapper } from '@backend-platform/react-toolkit'
```

作用：

- 统一渲染筛选区容器、确认按钮、重置按钮和附加操作

`FilterFormWrapperProps`：

| 字段           | 类型                                  | 说明                        |
| -------------- | ------------------------------------- | --------------------------- |
| `children`     | `ReactNode`                           | 筛选区表单内容              |
| `onConfirm`    | `() => void \| Promise<void>`         | 查询按钮回调                |
| `onReset`      | `() => void`                          | 重置按钮回调                |
| `extras`       | `{ key: Key; children: ReactNode }[]` | 查询按钮旁的额外操作        |
| `isConfirming` | `boolean`                             | 查询按钮是否禁用            |
| `buttonsAlign` | `'left' \| 'right' \| 'bottom'`       | 按钮区域位置，默认 `'left'` |
| `showReset`    | `boolean`                             | 是否展示重置按钮            |

### `QueryList`

导入：

```tsx
import { QueryList, QueryListAction } from '@backend-platform/react-toolkit'
```

作用：

- 封装分页列表常见的查询、分页、错误处理和状态同步逻辑

`QueryListProps<Item, Values, Data>` 在 antd `TableProps` 的基础上，去掉了 `pagination`、`dataSource`、`loading`、`footer`，并额外增加：

| 字段              | 类型                                        | 说明                                   |
| ----------------- | ------------------------------------------- | -------------------------------------- |
| `identifier`      | `string \| undefined`                       | 实例 id；外部跨组件调用 store 时依赖它 |
| `code`            | `string \| undefined`                       | 权限码；无权限不发起列表请求           |
| `form`            | `FormInstance<Values> \| undefined`         | 外部表单实例                           |
| `refreshInterval` | `number \| undefined`                       | 轮询间隔，`0` 表示不轮询               |
| `onePage`         | `boolean \| undefined`                      | 是否隐藏分页                           |
| `defaultSize`     | `number \| undefined`                       | 默认每页条数，默认 `10`                |
| `pageSizeOptions` | `number[] \| undefined`                     | 每页条数选项                           |
| `request`         | `QueryListRequestConfigType<Values>`        | 请求配置，支持字符串、对象、函数       |
| `tableExtra`      | `ReactNode \| ((form, data?) => ReactNode)` | 表格额外区域                           |
| `renderForm`      | `(form) => ReactElement`                    | 自定义筛选表单                         |
| `afterSuccess`    | `(action, form, data?) => void`             | 请求成功回调                           |
| `afterError`      | `(error, action, form) => void`             | 请求失败回调                           |
| `dataAdapter`     | `QueryListDataAdapterConfig<Item, Data>`    | 将响应适配成 `items + total`           |
| `footer`          | `(data) => ReactNode`                       | 自定义表格 footer                      |
| `errorConfig`     | `QueryListErrorConfig<Data>`                | 自定义错误格式化与业务错误提取         |
| `buttonsAlign`    | `'left' \| 'right' \| 'bottom'`             | 透传给 `FilterFormWrapper`             |
| `showReset`       | `boolean`                                   | 透传给 `FilterFormWrapper`             |

相关类型：

- `QueryListAction`：`Confirm`、`Reset`、`Jump`、`Init`
- `QueryListPayload<Values>`：`{ page: number; size: number; filters?: Values }`
- `QueryListRequestConfig`：`url`、`method`、`body`、`searchParams`、`headers`、`cacheTime`、`staleTime`、`isGlobalMode`
- `QueryListErrorConfig<Data>`：
  - `formatError(error, data?)`
  - `getErrorFromSuccess(data)`
- `QueryListRef<Item, Values, Data>`：`data`、`dataSource`、`form`

源码行为要点：

- `request` 为字符串时，等价于只给了一个 `url`
- 默认数据格式假设为 `{ code, data: { list, total }, msg }`
- `errorConfig.getErrorFromSuccess` 可把“HTTP 成功但业务失败”转换成错误态
- 默认不重复弹出请求错误通知，由项目拦截器负责。显式 `errorConfig.formatError` 返回非空文案时才显示列表自己的提示；返回 `null` 或空字符串不显示。
- 项目列表请求使用业务客户端；内置页面中的列表请求使用内部客户端，列表业务插槽不受内部请求标记影响。
- `identifier` 不传时会自动生成

示例：

```tsx
<QueryList<User, { keyword?: string }>
  identifier="user-list"
  rowKey="id"
  request={({ page, size, filters }) => ({
    url: '/api/users',
    method: 'GET',
    searchParams: {
      page,
      size,
      keyword: filters?.keyword,
    },
  })}
  columns={[
    { title: 'ID', dataIndex: 'id' },
    { title: '姓名', dataIndex: 'name' },
  ]}
  renderForm={form => (
    <Form form={form} layout="inline">
      <Form.Item name="keyword" label="关键词">
        <Input allowClear />
      </Form.Item>
    </Form>
  )}
/>
```

### `useQueryListStore`

导入：

```tsx
import { useQueryListStore } from '@backend-platform/react-toolkit'
```

作用：

- 管理所有 `QueryList` 实例
- 支持在任意组件中按 `identifier` 主动刷新列表或同步 payload

hook 返回状态与方法：

| 字段 / 方法                                    | 说明                                |
| ---------------------------------------------- | ----------------------------------- |
| `instances`                                    | 当前已注册实例                      |
| `registerInstance(instance)`                   | 注册实例                            |
| `unregisterInstance(id)`                       | 注销实例                            |
| `updatePayload(id, payload, syncToComponent?)` | 更新 payload                        |
| `getPayload(id)`                               | 获取当前 payload                    |
| `refetch(id, payload?)`                        | 刷新实例；传 payload 时会先同步状态 |
| `getInstance(id)`                              | 获取实例                            |
| `getAllInstances()`                            | 获取全部实例                        |

静态方法：

- `useQueryListStore.registerInstance(id, url, queryKey, refetch, syncCallback?)`
- `useQueryListStore.getQueryKey(id)`

示例：

```tsx
const { refetch } = useQueryListStore()

await refetch('user-list', { page: 1 })
```

### `InfiniteList`

导入：

```tsx
import { InfiniteList } from '@backend-platform/react-toolkit'
```

作用：

- 封装无限滚动 / 加载更多列表

`InfiniteListProps<Item, Values, Data, PageParamType>`：

| 字段               | 类型                                                         | 说明                         |
| ------------------ | ------------------------------------------------------------ | ---------------------------- |
| `identifier`       | `string \| undefined`                                        | 实例 id                      |
| `code`             | `string \| undefined`                                        | 权限码                       |
| `form`             | `FormInstance<Values> \| undefined`                          | 外部表单实例                 |
| `refreshInterval`  | `number \| undefined`                                        | 自动刷新间隔                 |
| `request`          | `InfiniteListRequestConfigType<Values, PageParamType>`       | 请求配置                     |
| `tableExtra`       | `ReactNode \| ((form, data?) => ReactNode)`                  | 表格额外区域                 |
| `renderForm`       | `(form) => ReactElement`                                     | 自定义筛选表单               |
| `afterSuccess`     | `(form, data?) => void`                                      | 请求成功回调                 |
| `afterError`       | `(error, form) => void`                                      | 请求失败回调                 |
| `dataAdapter`      | `InfiniteListDataAdapter<Item, Values, Data, PageParamType>` | 自定义数据提取与分页推进逻辑 |
| `initialPageParam` | `PageParamType \| undefined`                                 | 初始分页参数，默认 `0`       |
| `footer`           | `(data) => ReactNode`                                        | 自定义 footer                |
| `buttonsAlign`     | `'left' \| 'right' \| 'bottom'`                              | 透传给 `FilterFormWrapper`   |
| `showReset`        | `boolean`                                                    | 透传给 `FilterFormWrapper`   |

相关类型：

- `PageParam`：`number | string | Record<string, any> | undefined`
- `InfiniteListPayload<Values>`：`{ page: number; filters?: Values }`
- `InfiniteListRequestConfig<Values, PageParamType>`：
  - `url`
  - `method`
  - `body`
  - `searchParams`
  - `headers`
  - `isGlobalMode`
  - `cacheTime`
  - `staleTime`
- `InfiniteListDataAdapter<Item, Values, Data, PageParamType>`：
  - `items(data, form)`
  - `hasMore(lastPage, allPages)`
  - `nextPageParam(lastPage, allPages, pageParam)`
- `InfiniteListRef<Item, Values, Data>`：
  - `data`
  - `dataSource`
  - `form`
  - `refetch`
  - `fetchNextPage`
  - `hasNextPage`
  - `isFetchingNextPage`

源码行为要点：

- 默认适配器假设每页结果里有 `data.list` 与 `hasMore` / `has_more`
- 如果 `initialPageParam` 是数字，默认 `nextPageParam` 会做 `+1`
- 权限码无权限时不会继续发请求

### `useInfiniteListStore`

导入：

```tsx
import { useInfiniteListStore } from '@backend-platform/react-toolkit'
```

作用：

- 与 `useQueryListStore` 类似，但额外支持跨组件调用 `fetchNextPage`

静态方法：

- `useInfiniteListStore.registerInstance(id, url, queryKey, refetch, fetchNextPage, syncCallback?)`
- `useInfiniteListStore.fetchNextPage(id)`
- `useInfiniteListStore.getQueryKey(id)`

示例：

```tsx
const { fetchNextPage, refetch } = useInfiniteListStore()

await refetch('feed-list')
await fetchNextPage('feed-list')
```

### `SelectAll`

导入：

```tsx
import { SelectAll } from '@backend-platform/react-toolkit'
```

作用：

- 为 antd 多选 Select 增加“全选 / 取消全选”能力

`SelectAllProps<V>` 在 `SelectProps` 基础上，额外强调这些字段：

| 字段                   | 类型                                    | 说明                                      |
| ---------------------- | --------------------------------------- | ----------------------------------------- |
| `options`              | `SelectProps<V>['options']`             | 必填，支持分组                            |
| `value`                | `V[] \| undefined`                      | 当前值，不包含“全选”占位值                |
| `onChange`             | `(value: V[], option: unknown) => void` | 回调拿到的永远是真实业务值                |
| `mode`                 | `'multiple' \| 'tags'`                  | 默认 `'multiple'`                         |
| `allLabel`             | `ReactNode \| undefined`                | “全选”展示文案                            |
| `allValue`             | `string \| undefined`                   | “全选”占位值，默认 `'_select_all_value_'` |
| `includeDisabledInAll` | `boolean \| undefined`                  | 全选时是否包含 disabled 项                |

源码行为要点：

- 第一次点“全选”会选中全部候选值
- 已全选时再次点“全选”会清空
- 下拉已选 tags 不会包含“全选”占位值

## 弹层与可见性

这一组 API 用于搭建 modal / drawer 及其表单版本，并复用统一的可见性 store。

### `useModal`

导入：

```tsx
import { useModal } from '@backend-platform/react-toolkit'
```

`UseModalProps` 在 antd `ModalProps` 的基础上，去掉了 `open`、`confirmLoading`、`onOk`、`onCancel`，并新增：

| 字段         | 类型                                                         | 说明           |
| ------------ | ------------------------------------------------------------ | -------------- |
| `content`    | `ReactNode \| ((operation: UseModalOperation) => ReactNode)` | 内容或渲染函数 |
| `onConfirm`  | `() => void \| Promise<void>`                                | 点击确认时执行 |
| `afterOpen`  | `() => void \| Promise<void>`                                | 打开后执行     |
| `afterClose` | `() => void \| Promise<void>`                                | 关闭后执行     |

`UseModalOperation`：

| 字段     | 说明           |
| -------- | -------------- |
| `hide()` | 手动关闭 modal |

返回值：

| 字段     | 说明                  |
| -------- | --------------------- |
| `id`     | 当前实例 id           |
| `show()` | 打开 modal            |
| `hide()` | 关闭 modal            |
| `modal`  | 要渲染到 JSX 里的节点 |

源码行为要点：

- `onConfirm` 成功后会自动关闭 modal
- 点击取消时也会执行 `afterClose`

示例：

```tsx
const { show, modal } = useModal({
  title: '删除确认',
  content: '确认删除这条记录？',
  onConfirm: async () => {
    await removeItem()
  },
})
```

### `useFormModal`

导入：

```tsx
import { useFormModal } from '@backend-platform/react-toolkit'
```

作用：

- 在 `useModal` 基础上加了一层 antd `Form`

`UseFormModalProps<Values, ExtraValues>`：

| 字段         | 类型                                                   | 说明                  |
| ------------ | ------------------------------------------------------ | --------------------- |
| `formProps`  | `Omit<FormProps, 'form'>`                              | 表单 props            |
| `form`       | `FormInstance<Values> \| undefined`                    | 外部表单实例          |
| `content`    | `ReactNode \| ((extraValues, operation) => ReactNode)` | 表单内容              |
| `onConfirm`  | `(values, extraValues) => void \| Promise<void>`       | 会先 `validateFields` |
| `onSuccess`  | `() => void`                                           | 提交成功回调          |
| `afterClose` | `(form) => void`                                       | 关闭后回调            |

`show(options?)`：

| 字段            | 类型                                    | 说明                               |
| --------------- | --------------------------------------- | ---------------------------------- |
| `initialValues` | `RecursivePartial<Values> \| undefined` | 打开时设置表单值                   |
| `extraValues`   | `ExtraValues \| undefined`              | 传给内容函数和提交函数的附加上下文 |

源码行为要点：

- 如果 `ExtraValues` 是具体类型而不是默认空对象类型，TS 会要求你在 `show()` 时传入 `extraValues`
- 提交成功后会自动关闭 modal

### `useModalStore`

导入：

```tsx
import { useModalStore } from '@backend-platform/react-toolkit'
```

返回：

- `VisibilityState`

说明：

- 这是 modal 专用的可见性 store
- 内部延迟初始化，避免模块初始化顺序问题

### `useDrawer`

导入：

```tsx
import { useDrawer } from '@backend-platform/react-toolkit'
```

`UseDrawerProps` 在 antd `DrawerProps` 基础上，去掉了 `open`、`confirmLoading`、`onClose`、`footer`，并新增：

| 字段                 | 类型                                                          | 说明                             |
| -------------------- | ------------------------------------------------------------- | -------------------------------- |
| `content`            | `ReactNode \| ((operation: UseDrawerOperation) => ReactNode)` | 内容                             |
| `onConfirm`          | `() => void \| Promise<void>`                                 | 确认回调                         |
| `afterOpen`          | `() => void \| Promise<void>`                                 | 打开后回调                       |
| `afterClose`         | `() => void \| Promise<void>`                                 | 关闭后回调                       |
| `footer`             | `ReactNode \| null`                                           | 自定义底部；传 `null` 可隐藏底部 |
| `confirmText`        | `string \| undefined`                                         | 确认按钮文案                     |
| `cancelText`         | `string \| undefined`                                         | 取消按钮文案                     |
| `confirmButtonProps` | `ComponentProps<typeof Button> \| undefined`                  | 确认按钮 props                   |
| `cancelButtonProps`  | `ComponentProps<typeof Button> \| undefined`                  | 取消按钮 props                   |

返回值：

| 字段             | 说明                      |
| ---------------- | ------------------------- |
| `id`             | 当前实例 id               |
| `show()`         | 打开抽屉                  |
| `hide()`         | 关闭抽屉                  |
| `confirmLoading` | 当前确认按钮 loading 状态 |
| `drawer`         | 要渲染的 drawer 节点      |

源码行为要点：

- `useDrawer` 和 `useModal` 的最大差异是：`onConfirm` 成功后不会自动关闭抽屉
- `afterClose` 只会在真正关闭时执行

### `useFormDrawer`

导入：

```tsx
import { useFormDrawer } from '@backend-platform/react-toolkit'
```

作用：

- 在 `useDrawer` 基础上集成 antd `Form`

参数结构与 `useFormModal` 基本一致，差异点只有返回值中的渲染节点变成了 `drawer`。

源码行为要点：

- 提交前会先 `validateFields`
- 提交成功后不会自动关闭抽屉
- 如果希望成功后关闭，建议自己在内容区调用 `operation.hide()`，或完全自定义 footer

### `useDrawerStore`

导入：

```tsx
import { useDrawerStore } from '@backend-platform/react-toolkit'
```

返回：

- `VisibilityState`

说明：

- 这是 drawer 专用可见性 store
- 同样是延迟初始化

### `createVisibilityStoreConfig`

导入：

```ts
import { createVisibilityStoreConfig } from '@backend-platform/react-toolkit'
```

签名：

```ts
;() => StateCreator<VisibilityState, [], [], VisibilityState>
```

作用：

- 返回一份通用的可见性 store 配置，适合自己基于 `zustand.create()` 复用

`VisibilityState` 字段：

| 字段                    | 说明                                           |
| ----------------------- | ---------------------------------------------- |
| `open`                  | `Map<number, boolean>`，记录每个 id 的打开状态 |
| `usedIds`               | `Set<number>`，记录占用中的 id                 |
| `isOpen(uuid)`          | 判断是否打开                                   |
| `show(uuid)`            | 打开指定实例                                   |
| `hide(uuid)`            | 关闭指定实例                                   |
| `hideAll()`             | 关闭全部                                       |
| `checkUniqueness(uuid)` | 判断 id 是否未被占用                           |
| `registerIds(uuid)`     | 注册 id                                        |
| `cleanup(uuid)`         | 清理 id 与状态                                 |

### `generateId`

导入：

```ts
import { generateId } from '@backend-platform/react-toolkit'
```

作用：

- 生成数值型唯一 id

源码行为要点：

- 由时间戳 + 随机数 + 自增计数组合而成
- modal / drawer 内部就使用它生成实例 id

示例：

```ts
const id = generateId()
```

## 页面保活

这一组 API 用于在 React Router 场景下缓存页面子树，减少列表页往返时的状态丢失。

### `KeepAliveProvider`

导入：

```tsx
import { KeepAliveProvider } from '@backend-platform/react-toolkit'
```

`KeepAliveProviderProps`：

| 字段             | 类型                   | 说明                   |
| ---------------- | ---------------------- | ---------------------- |
| `children`       | `ReactNode`            | 子组件                 |
| `maxCache`       | `number \| undefined`  | 最大缓存数，默认 `10`  |
| `clearOnUnmount` | `boolean \| undefined` | 卸载时是否清空全部缓存 |

作用：

- 提供保活缓存上下文
- 内部基于 LRU cache 管理缓存数量

### `KeepAlive`

导入：

```tsx
import { KeepAlive } from '@backend-platform/react-toolkit'
```

`KeepAliveProps`：

| 字段          | 类型                   | 说明                    |
| ------------- | ---------------------- | ----------------------- |
| `cacheKey`    | `string \| undefined`  | 缓存 key                |
| `children`    | `ReactElement`         | 要缓存的子树            |
| `disabled`    | `boolean \| undefined` | 是否禁用保活            |
| `getCacheKey` | `(location) => string` | 自定义缓存 key 生成逻辑 |

源码行为要点：

- 基于 React 19 `Activity` 实现
- 默认 key 为 `pathname + search`
- 组件切换 hidden / visible 时，state 会保留，但 effect 会重新执行

### `KeepAliveOutlet`

导入：

```tsx
import { KeepAliveOutlet } from '@backend-platform/react-toolkit'
```

`KeepAliveOutletProps`：

| 字段                 | 类型                   | 说明                          |
| -------------------- | ---------------------- | ----------------------------- |
| `disabled`           | `boolean \| undefined` | 禁用缓存                      |
| `cacheKeyPrefix`     | `string \| undefined`  | 自定义缓存 key 前缀           |
| `enableTransition`   | `boolean \| undefined` | 是否启用切换过渡，默认 `true` |
| `transitionDuration` | `number \| undefined`  | 过渡时长，默认 `200`          |

源码行为要点：

- 适合放在 `Layout` 内部，而不是根级 `Outlet`
- 未包 `KeepAliveProvider` 时会退化成普通 `Outlet`
- 会按路由层级自动为缓存 key 加前缀

### `useKeepAliveContext`

导入：

```tsx
import { useKeepAliveContext } from '@backend-platform/react-toolkit'
```

返回值：

- `cache`
- `addCache`
- `removeCache`
- `clearCache`
- `activateCache`
- `deactivateCache`
- `getCache`

注意：

- 只能在 `KeepAliveProvider` 内使用
- 否则会直接抛错

### `useKeepAlive`

导入：

```tsx
import { useKeepAlive } from '@backend-platform/react-toolkit'
```

返回值：

- `cache`
- `removeCache`
- `clearCache`
- `clearCacheByPath(path)`
- `clearCurrentCache()`
- `getCacheKeys()`
- `getAllCache()`
- `getCache()`
- `activateCache()`
- `deactivateCache()`

源码行为要点：

- 没有 `KeepAliveProvider` 时也不会报错，而是返回 no-op 版本
- `clearCacheByPath('/list')` 会清掉该路径及其查询参数变体

### `KeepAliveCacheItem`

导入：

```ts
import type { KeepAliveCacheItem } from '@backend-platform/react-toolkit'
```

结构：

| 字段      | 类型        | 说明         |
| --------- | ----------- | ------------ |
| `element` | `ReactNode` | 被缓存的节点 |
| `active`  | `boolean`   | 当前是否激活 |

更多示例见：

- [KeepAlive 组件说明](https://gitlab-ee.funplus.io/backend-platform/flow/-/blob/main/packages/react-toolkit/src/components/keepAlive/README.md)

## 基础展示组件

这一组组件不依赖复杂状态，适合直接在业务页面中复用。

### `DynamicTags`

导入：

```tsx
import { DynamicTags } from '@backend-platform/react-toolkit'
```

`DynamicTagsProps`：

| 字段             | 类型                                       | 说明                     |
| ---------------- | ------------------------------------------ | ------------------------ |
| `initialTags`    | `string[] \| undefined`                    | 初始标签                 |
| `addable`        | `boolean \| undefined`                     | 是否允许新增             |
| `removable`      | `boolean \| undefined`                     | 是否允许删除             |
| `addCallback`    | `(addedTag: string) => Promise<boolean>`   | 返回 `true` 时才真正新增 |
| `removeCallback` | `(removedTag: string) => Promise<boolean>` | 返回 `true` 时才真正删除 |

源码行为要点：

- 内部支持双击标签进行编辑
- 编辑标签不会触发额外回调，只会更新本地状态
- `addCallback` / `removeCallback` 未传、返回 `false` 或 reject 时，都不会更新内部 tags

### `ExpandableParagraph`

导入：

```tsx
import { ExpandableParagraph } from '@backend-platform/react-toolkit'
```

`ExpandableParagraphProps`：

- 等价于 `Omit<ParagraphProps, 'ellipsis' | 'className'>`

源码行为要点：

- 固定两行省略
- 支持展开后再收起
- 自动带 `className="mb-0"`

### `Highlight`

导入：

```tsx
import { Highlight } from '@backend-platform/react-toolkit'
```

`HighlightProps`：

| 字段       | 类型          | 说明     |
| ---------- | ------------- | -------- | -------------------- |
| `texts`    | `Array<string | number>` | 需要高亮的关键词列表 |
| `children` | `ReactNode`   | 原始内容 |

源码行为要点：

- 内部会先把 children 渲染成 HTML 字符串，再替换匹配文本
- 最终通过 `dangerouslySetInnerHTML` 渲染
- 只适合展示可信内容，不适合直接处理用户输入的任意 HTML

### `Logo`

导入：

```tsx
import { Logo } from '@backend-platform/react-toolkit'
```

`LogoProps`：

- 等价于 `Omit<ImgHTMLAttributes<HTMLImageElement>, 'src' | 'alt'>`

说明：

- `src` 和 `alt` 已经内置
- 其他属性会透传给 `<img>`

## 国际化

### `useTranslation`

导入：

```tsx
import { useTranslation } from '@backend-platform/react-toolkit/locale'
```

返回值：

```ts
{
  t
}
```

其中：

```ts
t('global.back')
```

用法：

- `key` 是 `Locale` 的嵌套路径字符串
- `data` 会用于 lodash `template` 插值

源码行为要点：

- 底层是 `lodash-es` 的 `get + has + template`
- key 不存在时会原样返回 key

示例：

```tsx
const { t } = useTranslation()

return <span>{t('global.back')}</span>
```

### `Locale`

导入：

```ts
import type { Locale } from '@backend-platform/react-toolkit/locale'
```

作用：

- 描述整个内置文案包的结构

当前内置命名空间包括：

- `global`
- `SignIn`
- `NotFound`
- `FilterFormWrapper`
- `FormModal`
- `GameSelect`
- `RequireGame`
- `Permission`（`failedDescription`、`retry`）
- `UserDropdown`
- `User`
- `Role`
- `PermissionList`
- `RoleDetail`
- `InfiniteList`
- `Nav`

自行维护完整 `Locale` 对象的项目需要补充 `Permission.failedDescription` 与 `Permission.retry`；内置语言包已包含这两个字段。

`1.2.0` 新增必填字段 `PermissionList.searchPlaceholder`，用于权限名称或编码搜索。内置简体中文、英文、日文和韩文文案已补齐；自行维护完整 `Locale` 对象时也需要提供该字段。

### `locale/*`

导入：

```ts
import zhCN from '@backend-platform/react-toolkit/locale/zh_CN'
import enGB from '@backend-platform/react-toolkit/locale/en_GB'
import jaJP from '@backend-platform/react-toolkit/locale/ja_JP'
import koKR from '@backend-platform/react-toolkit/locale/ko_KR'
```

说明：

- 这些子路径都是 default export
- 每个文件都导出一份完整 `Locale` 对象

示例：

```tsx
<ToolkitProvider loginPath="/sign_in" locale={enGB}>
  <App />
</ToolkitProvider>
```

## 页面与路由片段

### `SignIn`

导入：

```tsx
import { SignIn } from '@backend-platform/react-toolkit'
```

参数：

| 字段         | 类型                         | 说明               |
| ------------ | ---------------------------- | ------------------ |
| `extra`      | `ReactNode \| undefined`     | 页面右上角额外内容 |
| `title`      | `string \| undefined`        | Logo 旁标题        |
| `titleStyle` | `CSSProperties \| undefined` | 标题样式           |

源码行为要点：

- 已登录时会直接 `Navigate` 到 `homePath`
- 内部会根据当前 URL 拼接 SSO 登录回跳地址
- `?unregistered=true` 时会展示未注册提示

### `NotFound`

导入：

```tsx
import { NotFound } from '@backend-platform/react-toolkit'
```

参数：

| 字段          | 类型                  | 说明                             |
| ------------- | --------------------- | -------------------------------- |
| `redirectUrl` | `string \| undefined` | 存在时展示返回按钮并跳转到该地址 |

### `OperationLogList`

导入：

```tsx
import { OperationLogList } from '@backend-platform/react-toolkit'
```

参数：

- 无 props

说明：

- 这是一个基于 `QueryList` 封装好的操作日志页
- 内部已经定义好字段、筛选项和接口适配逻辑

### `menuRoutes`

导入：

```tsx
import { menuRoutes } from '@backend-platform/react-toolkit'
```

作用：

- 返回一段 React Router `<Route>` 片段
- 包含菜单管理模块的 `index`、`create`、`update/:id`

示例：

```tsx
<Route path="menu/*">{menuRoutes}</Route>
```

### `permissionRoutes`

导入：

```tsx
import { permissionRoutes } from '@backend-platform/react-toolkit'
```

作用：

- 返回权限管理模块的 `<Route>` 片段
- 包含 `user`、`role` 以及它们的详情页

示例：

```tsx
<Route path="permission/*">{permissionRoutes}</Route>
```

### 挂载内置路由

```tsx
import { cdkRoutes, menuRoutes, permissionRoutes } from '@backend-platform/react-toolkit'
import { createRoutesFromElements, Route } from 'react-router'

const routes = createRoutesFromElements(
  <>
    <Route path="permission/*">{permissionRoutes}</Route>
    <Route path="menu/*">{menuRoutes}</Route>
    <Route path="cdk/*">{cdkRoutes}</Route>
  </>,
)
```

应用应在已配置 `ToolkitProvider` 和登录校验的路由下挂载这些片段。`Layout` 为延迟加载的页面提供 `Suspense`。CDK 页面可从包根入口具名导入 `CdkList` 和 `CdkExchangeList`。

### 内置角色权限编辑器

通过 `permissionRoutes` 的角色创建、编辑弹窗使用；下列编辑器属于路由内部实现，不是新增的公开组件导出。

- 支持按权限名称或编码搜索，忽略大小写并去除搜索词首尾空白。搜索时只展示匹配的权限及其分类，清空后显示完整列表。
- 创建、编辑和详情页的权限分类始终展开。编辑时，分类全选只操作当前搜索结果中该分类的权限，保留其他已选权限。
- 角色详情页使用只读 Checkbox 展示授权状态。
- 权限区域随内容增减高度，使用外层容器的滚动视口，仅渲染可见行及缓冲行。每行显示四项权限，长名称截断后可悬停查看完整文本。
- 在 `AuthMode.DIRECT_ROLE_WITH_GAME` 下，基础权限和游戏权限分区显示，每个已选游戏都直接显示权限类目，无需点击“编辑”；详情页的只读列表同样显示全部已选游戏的类目。编辑弹窗支持添加、选择和移除游戏权限。勾选权限时仅更新对应游戏行，打开游戏下拉框时才准备完整候选项，已被其他行选中的游戏保持禁用。
- 非游戏角色使用权限码数组；游戏角色使用按游戏 ID 分组的对象，其中 `global` 保存基础权限。提交格式沿用现有接口。
- 弹窗在确认时读取当前权限编辑值；关闭后重置表单。

权限结构示例（与角色接口的 `permissions` 字段对应）：

```ts
// 非游戏角色
const permissions = ['user.list', 'role.list']

// DIRECT_ROLE_WITH_GAME
const permissionsWithGame = {
  global: ['user.list'],
  '1001': ['report.view'],
}
```

内置权限列表继续调用 `/api/usystem/user/allPermssions` 或 `/api/usystem/user/allPermissionsV2`；仅 `DIRECT_ROLE_WITH_GAME` 使用后者。开发示例的 10,000 条权限来自 MSW Mock，不改变发布包的生产接口。

### `PermissionRoutesWrapper`

导入：

```tsx
import { PermissionRoutesWrapper } from '@backend-platform/react-toolkit'
```

说明：

- 从包根入口导出。内部包裹 `ToolkitProvider` 和 `Outlet`，嵌套时继承上层配置。

源码行为要点：

- 如果你需要自定义 `loginPath`、`locale`、`authConfig`，更建议自己写一层 wrapper，再把 `permissionRoutes` 塞进去

旧 `components/requirePermission` / `components/requireAuth` 包子路径已移除；统一从根入口使用 `RequireAuth`，通过 `redirectPath` 指定 403 页返回目标。

## 类型与工具

### 类型：`Permission`、`MenuListItem`、`RecursivePartial`、`JsonResponse`

导入：

```ts
import type { JsonResponse, MenuListItem, Permission, RecursivePartial } from '@backend-platform/react-toolkit'
```

说明：

| 类型                  | 结构 / 用途                                                         |
| --------------------- | ------------------------------------------------------------------- |
| `Permission`          | `{ label; value; route; method? }`，描述权限点                      |
| `MenuListItem`        | 菜单接口返回结构，包含 `permissions`、`front_route`、`order` 等字段 |
| `RecursivePartial<T>` | 深度可选类型，常用于 `show({ initialValues })`                      |
| `JsonResponse<T>`     | `{ code; message; data }` 通用接口包裹类型                          |

### `mixedStorage`

导入：

```ts
import { mixedStorage } from '@backend-platform/react-toolkit'
```

作用：

- 提供给 `zustand/middleware` 的 `StateStorage`

源码行为要点：

- 读取时优先 `sessionStorage`，再回退到 `localStorage`
- 写入和删除会同时操作两者

示例：

```ts
mixedStorage.setItem('debug-key', JSON.stringify({ value: 1 }))
```

## 子路径与导出映射

以发布包 `package.json#exports` 为准：

| 入口 | 内容 |
| --- | --- |
| `@backend-platform/react-toolkit` | 全部公开组件、Hooks、列表、请求客户端、服务、常量、类型、store、页面和路由 |
| `@backend-platform/react-toolkit/style.css` | 全局样式 |
| `@backend-platform/react-toolkit/locale` | `Locale`、国际化工具 |
| `@backend-platform/react-toolkit/locale/*` | 语言包及国际化模块；语言包如 `zh_CN` 为 default export |

根入口的重要导出：

- 组件：`AuthButton`、`DynamicTags`、`ExpandableParagraph`、`FilterFormWrapper`、`Highlight`、`KeepAlive`、`KeepAliveOutlet`、`KeepAliveProvider`、`Layout`、`Logo`、`RequireAuth`、`RequireGame`、`SelectAll`、`ToolkitProvider`、`UserDropdown`。
- Hooks：`useToolkitClient`、`useToolkitContext`、`useToolkitStore`、`useKeepAliveContext`、`useKeepAlive`、`useDrawer`、`useFormDrawer`、`useDrawerStore`、`useModal`、`useFormModal`、`useModalStore`、`useAuthConfig`、`useAuthMode`、`useIsDirectRole`、`useIsGameScoped`、`useIsGroupBased`、`useIsRoleWithGame`。
- 请求：`createKyClient`、`kyClient`、`HttpResponseError`、`AppIdPolicyError`、`resolveRequestAppId`；类型 `KyClient`、`KyClientOptions`、`RequestHooks`、`RequestErrorHook`、`RequestErrorContext`、`RequestOptions`、`ResponseType`、`ToolkitRequestScope`。
- 列表与服务：`QueryList`、`QueryListAction`、`useQueryListStore`、`InfiniteList`、`useInfiniteListStore`、`useAuth`、`useMenuList`、`useGames`。
- 状态：`toolkitStore`、`createToolkitStore`、`getToolkitSessionSignal`、`getToolkitRootContext`；状态、上下文及 App-ID 策略相关类型。
- 页面与路由：`SignIn`、`NotFound`、`OperationLogList`、`CdkList`、`CdkExchangeList`、`cdkRoutes`、`menuRoutes`、`permissionRoutes`、`PermissionRoutesWrapper`。
- 常量和工具：`SSO_URL`、`APP_ID_HEADER`、`FRONTEND_ROUTE_PREFIX`、`CheckEndpoint`、`AuthMode`、`WILDCARD`、`createVisibilityStoreConfig`、`generateId`、`mixedStorage` 等。

`useToolkitInternalClient`、列表内部请求标记、缓存实现及路由内部服务不是独立公开入口。不要导入包内 `src`、`lib` 或已移除的模块子路径。主包为压缩的单文件 ESM 构建并附带类型声明；语言包独立构建。
