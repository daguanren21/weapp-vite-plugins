# weapp-vite-plugins

面向 [`weapp-vite`](https://github.com/weapp-vite/weapp-vite) 的社区插件集合，聚焦多生态兼容、第三方组件库适配与真实小程序构建探针验证。

## 插件列表

| 目录 | 包名 | 说明 |
| --- | --- | --- |
| [`packages/compat`](./packages/compat) | `weapp-vite-compat` | 统一多生态兼容层，支持 `target: 'taro'`（`@tarojs/taro` + `@tarojs/components` + NutUI 按需改写）与 `target: 'uni'`（`@dcloudio/uni-app` 生命周期转发至 `wevu` + `uni` API 代理） |

## 生态探针示例

| 目录 | 验证生态 | 说明 |
| --- | --- | --- |
| [`apps/react-taro-compat-demo`](./apps/react-taro-compat-demo) | Taro + NutUI (`@nutui/nutui-react-taro`) | React 19 + `weappCompat({ target: 'taro', designWidth: 375, nutui: true })` 按需组件与 CSS 重写 |
| [`apps/react-taro-ui-compat-demo`](./apps/react-taro-ui-compat-demo) | Taro + Taro UI (`taro-ui`) | React 19 + `weappCompat({ target: 'taro', designWidth: 750 })` + `AtButton` / `AtList` / `AtInput` / `WebView` |
| [`apps/uni-compat-demo`](./apps/uni-compat-demo) | uni-app + `@uni-helper/uni-use` + `wot-design-uni` | Wevu + `weappCompat({ target: 'uni' })` + `installUniGlobal()` + `wd-button` / `wd-divider` / `wd-tag` |

## 开发与验证

```sh
pnpm install
pnpm build
pnpm typecheck
pnpm test
pnpm test:types
pnpm lint
pnpm build:demos
```

## License

[MIT](./LICENSE)
