# fluxtorrent-lzcapp

FluxTorrent 的**懒猫微服打包仓**。

- 源码 fork：https://github.com/itgo067/FluxTorrent （分支 `lazycat`）
- 镜像：`ghcr.io/itgo067/fluxtorrent`，由 fork CI 在推 `v*` tag 时构建

## 工作流

```
上游 jodacame/FluxTorrent 发新版
    ↓ 手动 git merge（冲突在此暴露）
itgo067/FluxTorrent 分支 lazycat
    ↓ 打 tag vX.Y.Z → fork CI 构建镜像
ghcr.io/itgo067/fluxtorrent:X.Y.Z
    ↓ 本仓 Action 按镜像版本源跟版
自动 bump → 打包 → 镜像复制到懒猫仓 → 提交审核
```

## 移植改动（在 fork 里）

| 提交 | 内容 |
|---|---|
| feat(engine) | 启动时恢复全部磁盘模式任务（原来只恢复 keepSeed） |
| feat(config) | 默认不再播放/做种后删文件 |
| feat(i18n) | 中文语言包并设为默认 |
| chore | 忽略 lpk 产物 |

## 必需 Secret

`LZC_API_TOKEN`，必须显式映射：

```yaml
secrets:
  LZC_API_TOKEN: ${{ secrets.LZC_API_TOKEN }}
```

## 注意

- 应用信息已过审，Action 不重复上传，故无 `application` 块
- 上游自带的 `Publish Docker image` workflow 已在 fork 里禁用
