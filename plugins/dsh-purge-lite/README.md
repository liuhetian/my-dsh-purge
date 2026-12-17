在 DSH 源码仓库根目录执行 `pnpm dsh web --patch /绝对路径/plugins/dsh-purge-lite/cordis.patch.yml` 启动，然后在界面里新开会话并选择「无限制模式」即可生效。若移动了本目录，请把 `cordis.patch.yml` 末尾 `purge-prompt` 的 `name` 改成 `index.mjs` 的新绝对路径。
