# brew-intel-bottles

用 GitHub Actions 在 Intel（x86_64）macOS runner 上从源码编译最新版 Homebrew formulae，并打包成 bottle。

Homebrew 官方从 2026 年 9 月起不再为 Intel macOS 提供预编译瓶（bottle），本地 `brew install` 只能源码编译。
这个仓库借助 GitHub Actions 的 `macos-15-intel` runner 代劳。

## 用法

1. 进入 Actions → **Build Intel Homebrew bottles** → **Run workflow**
2. 在 `formulae` 里填空格分隔的 formula 名（默认 `fzf fd bat ripgrep zoxide`）
3. 跑完后下载 artifact `bottles-macos15-intel`，里面是 `*.bottle.tar.gz`

## 工作流做了什么

- 如 runner 上没有 Rust / Go 工具链则先装（rustup / go.dev 官方包）
- 在 superenv 的 shim 目录里放 `go` / `cargo` / `rustc` 转发脚本（brew 构建时会重置 PATH）
- `brew install --build-bottle --ignore-dependencies <formulae>`
  （`--build-bottle` 即源码编译并准备打瓶；跳过 brew 里同样没有瓶的 rust/go 依赖，直接用 PATH 里的工具链编译）
- 单个 formula 失败不中断其它 formula；`bat` 因依赖 oniguruma 会走回退：`cargo install bat --locked` 打独立二进制包
- 浅克隆 homebrew-core tap（与 API 数据同一 commit）后 `brew bottle <formula>` 生成 `.bottle.tar.gz`
- 全部产物上传为 artifact `bottles-macos15-intel`

## 在本机安装（自定义前缀 `~/.local/opt/homebrew`）

```bash
gh run download <run-id> -D dist
cd dist/bottles-macos15-intel
for b in *.bottle.tar.gz; do tar -xzf "$b" -C ~/.local/opt/homebrew/Cellar; done
for f in fzf fd ripgrep zoxide; do brew link --overwrite "$f"; done
tar -xzf bat-standalone-macos-x86_64.tar.gz -O bin/bat > ~/.local/bin/bat && chmod +x ~/.local/bin/bat
```

