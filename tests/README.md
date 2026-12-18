# 验证入口

仓库根目录运行 `pnpm run typecheck`、`pnpm vitest run`、`pnpm run build`。根级契约用例保留在此目录，模块用例保留在各包。工作台组件模拟可单跑 `pnpm vitest run packages/client-workbench/tests/app.spec.tsx`。

浏览器用例放在 `tests/` 子目录，命名为 `*.live.cjs`。安装 Playwright 和 Edge 后，在本目录运行 `node --test tests/<用例名>.live.cjs`。

前后端共享输出放在 `tests/artifacts/`，按运行分目录，可在不再需要证据后删除。认证状态放在忽略的 `tests/.auth/`。实机用例不进入默认 Vitest 集合。
