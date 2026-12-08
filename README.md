# hermes-config

Hermes 运行时的**低频配置**。

这个仓库只放「可以被任何人看到也不影响安全」的东西。密钥、token、任何能推出密钥的材料，都不会出现在这里。

## 谁在读它

Cloudflare Worker `hermes-key-svc`（`hermes-key.1ttf.asia`）。

Worker → GitHub 是**服务端到服务端**的请求，发生在 Cloudflare 边缘节点上。客户端（也就是 F12 能看到的那一层）完全看不到这个请求，也不知道这个仓库存在。

仓库地址写在 Worker 的环境变量里，不进代码、不进产物。

## 里面有什么

### `manifest.json`

```json
{
  "v": 1,
  "updated": <unix>,
  "builds": {
    "<build_id>": {"created": <unix>, "revoked": false, "note": "..."}
  },
  "policy": {...}
}
```

Worker 每次签发密钥时会检查 `builds[<build_id>].revoked`。

**撤销生效时间**：Worker 对这份文件做 600 秒边缘缓存，所以最多 10 分钟生效。如果遇到需要立刻止血的情况，去 Cloudflare 后台清缓存，或者临时把 `CONFIG_URL` 指向一个全撤销的清单。

### `pubkey.json`

响应验签公钥的占位。现在 Worker 不签响应，这个文件是空壳。

要做的话：Worker 用私钥签 `{"k":...}`，客户端用这里的公钥验。它能挡「装了假 CA 的 MITM」，但挡不住同机 hook。

### `builds/`

诱饵。里面是假的 build 记录。

如果有人摸到了这个仓库，他会看到十几个看起来同样合理的构建条目，分不清哪个是目标。成本几乎为零。

## 为什么不放密钥

这个仓库是 public。

放进去的东西 = 全世界可读。密钥一旦公开，"加密"就只是个编码问题。

密钥在 Cloudflare KV 里，只能凭有效 token 换。

## 怎么改

改 `manifest.json`，提交，推上来。Worker 10 分钟内会拉到新的。

撤销某个构建：把它的 `revoked` 改成 `true`，`reason` 写清为什么。不需要重新部署 Worker。
