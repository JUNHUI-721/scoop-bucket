# Scoop bucket · ShipHub

自建 bucket，清单由 ShipHub 发版中台自动写入，**无需任何审核**。

```powershell
scoop bucket add junhui https://github.com/JUNHUI-721/scoop-bucket
scoop install <app>
scoop update
```

## 说明

- 清单位于 `bucket/<app>.json`，含 `checkver` 与 `autoupdate`，新版本发布后自动跟随。
- 应用下载地址指向 GitHub Releases 的固定资产 URL，SHA256 与产物指纹一致。
- 只服务于本 bucket 自有应用；不使用 scoop-main / extras，避免受审核排队影响。

## 目录

```
bucket/        应用清单（ShipHub 自动写入）
```
