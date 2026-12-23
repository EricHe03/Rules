# 香港 AI 分流

| 客戶端 | 配置 |
| --- | --- |
| Clash Meta for Android、Clash Verge Rev、iOS 版 Clash | [HongKong.yaml](https://raw.githubusercontent.com/EricHe03/Rules/main/HongKong.yaml) |
| Shadowrocket | [HongKong.conf](https://raw.githubusercontent.com/EricHe03/Rules/main/HongKong.conf) |

## Clash 配置

本配置採用 Mihomo 規則，不含節點或訂閱網址。`PROXY` 會自動收集同一份配置內的節點及代理集合。若沒有可用節點，命中 `PROXY` 的連線會被拒絕。

### 加入節點

已有 Mihomo 訂閱配置時，保留原有的 `proxies` 或 `proxy-providers`，合併本配置的 `proxy-groups`、`rule-providers` 及 `rules`。相同名稱的群組或規則集只保留一份，並將 `MATCH,DIRECT` 放在所有規則末尾。

使用獨立檔案時，可在 `HongKong.yaml` 頂層加入以下區段，將範例網址換成提供 `proxies:` 清單的 Mihomo 訂閱網址。含私人訂閱網址的配置應保留在本機。

```yaml
proxy-providers:
  subscription:
    type: http
    url: "https://example.com/subscription.yaml"
    path: ./providers/subscription.yaml
    interval: 86400
```

### 匯入配置

| 客戶端 | 匯入和啟用 |
| --- | --- |
| Clash Meta for Android | 在配置頁新增本機檔案，然後選取該配置並啟動 VPN |
| Clash Verge Rev | 將 YAML 拖到訂閱頁，或使用匯入本機配置功能。切換至該配置後啟用系統代理或 TUN |
| iOS 版 Clash | 在 Profiles 從檔案匯入 YAML，選取該配置，然後連接 VPN |

啟用「規則」模式，在 `PROXY` 組選擇可用節點。範例中的節點訂閱和 ChatGPT 語音 IP 清單每 24 小時更新一次。主配置內的分流規則需另行更新，更新時保留本機節點或訂閱設定。

### Windows 與 Clash Verge Rev

先前的網域規則會優先匹配。Windows 版 ChatGPT 及其內附的 Codex 程序若尚未命中其他規則，就會走 `PROXY`。在 Clash Verge Rev 可啟用 TUN，接管 Windows App 的連線。

Clash Verge Rev 的代理模式由「代理」頁控制。若出現 `mode` 已被捨棄的提示，從全局或訂閱的擴展覆寫配置及腳本中移除對 `mode` 的設定。若曾將整份 `HongKong.yaml` 貼到全局擴展，更新時也要同步該副本的 `rules`。擴展中的規則清單會覆蓋訂閱內的清單。 [Clash Verge Rev 擴展配置說明](https://www.clashverge.dev/guide/extend.html)

## Shadowrocket

將上表的 `HongKong.conf` URL 加入配置，選用該配置及代理節點，然後將全局路由設為「配置」。

## Google Antigravity（香港）

截至 2026-12-23，Google 官方已將香港列為 Antigravity 支援地區。兩份配置中的 Antigravity 專用網域會按預設規則直連。 [Google 官方支援地區](https://antigravity.google/docs/faq/#what-is-google-antigravitys-geographical-availability)

`aicode.googleapis.com`、`cloudaicompanion.googleapis.com`、`cloudcode-pa.googleapis.com` 和 `daily-cloudcode-pa.googleapis.com` 仍走 `PROXY`。Antigravity 使用這些共用 API 時，相應的請求也會經代理。
