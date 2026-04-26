# renovate-config

個人プロジェクト共通の [Renovate](https://docs.renovatebot.com/) preset。

## 使い方

各プロジェクトの `renovate.json` で `extends` に追加するだけ：

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>MtBlue81/renovate-config"]
}
```

プロジェクト固有のグルーピングなどは extends に重ねて書く：

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>MtBlue81/renovate-config"],
  "packageRules": [
    {
      "description": "@tauri-apps の関連パッケージをまとめて更新",
      "matchPackageNames": ["/^@tauri-apps//"],
      "groupName": "tauri-apps"
    }
  ]
}
```

## このプリセットが定める内容

| 項目 | 値 | 意図 |
|---|---|---|
| extends | `config:best-practices` | Renovate 公式の best practice ベース |
| timezone | `Asia/Tokyo` | schedule 解釈用 |
| schedule | `before 6am on Monday` | 月曜朝に PR を集中させる |
| labels | `["renovate"]` | PR の識別 |
| prHourlyLimit | `4` | 1 時間に作る PR の上限 |
| prConcurrentLimit | `8` | 同時にオープンしておく PR の上限 |
| minimumReleaseAge | `3 days` | 全 datasource で 3 日待ち（マルウェア混入対策） |
| minimumReleaseAgeBehaviour | `timestamp-optional` | timestamp 不明な package は更新を通す（更新 stall 防止） |
| lockFileMaintenance | weekly + automerge | lockfile の transitive deps も毎週更新 |

### packageRules

- **devDependencies**: automerge
- **ランタイム依存の patch / minor**: automerge
- **major 更新**: 手動レビュー（`major-update` ラベル付与）
- **GitHub Actions**: 公式 `actions/*` は digest pin しない、サードパーティは pin

## minimumReleaseAge / minimumReleaseAgeBehaviour の補足

Renovate 42 で `minimumReleaseAgeBehaviour` の default が `timestamp-required` に変わった（timestamp 不明 = 更新ブロック）。
このプリセットでは `timestamp-optional` を明示指定しているため、timestamp が取得できない datasource（一部の Docker レジストリ等）でも更新は通る。

ただし `config:best-practices` 経由で `security:minimumReleaseAgeNpm` も入っており、**npm package には独立して `internalChecksFilter: 'strict'` + 3 日待ち**が適用される。`timestamp-optional` でも npm パッケージは引き続き厳格にチェックされる。

## ライセンス

MIT
