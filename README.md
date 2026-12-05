# 香港 AI 分流

| 客戶端 | 配置 |
| --- | --- |
| Clash Meta for Android、Clash Verge Rev、iOS 版 Clash | [HongKong.yaml](https://raw.githubusercontent.com/EricHe03/Rules/main/HongKong.yaml) |
| Shadowrocket | [HongKong.conf](https://raw.githubusercontent.com/EricHe03/Rules/main/HongKong.conf) |

## Clash 配置

1. 下載 `HongKong.yaml`，在本機把 `proxy-providers.subscription.url` 換成自己的 Clash／Mihomo 節點訂閱網址。訂閱須提供包含 `proxies:` 的 YAML。請妥善保管填有私人訂閱網址的檔案。
2. 按客戶端匯入改好的 YAML。

   | 客戶端 | 匯入和啟用 |
   | --- | --- |
   | Clash Meta for Android | 在配置頁新增本機檔案，然後選取該配置並啟動 VPN |
   | Clash Verge Rev | 將 YAML 拖到訂閱頁，或使用匯入本機配置功能。切換至該配置後啟用系統代理或 TUN |
   | iOS 版 Clash | 在 Profiles 從檔案匯入 YAML，選取該配置，然後連接 VPN |

3. 在客戶端選擇「規則」模式，並在 `PROXY` 組選擇一個可用節點。

代理節點由配置中的訂閱定期更新。要更新分流規則，下載最新的 `HongKong.yaml`，填回自己的訂閱網址再匯入。

### Windows 與 Clash Verge Rev

先前的網域規則會優先匹配。Windows 版 ChatGPT 及其內附的 Codex 程序若尚未命中其他規則，就會走 `PROXY`。在 Clash Verge Rev 可啟用 TUN，接管 Windows App 的連線。

Clash Verge Rev 的代理模式由「代理」頁控制。若出現 `mode` 已被捨棄的提示，從全局或訂閱的擴展覆寫配置及腳本中移除對 `mode` 的設定。若曾將整份 `HongKong.yaml` 貼到全局擴展，更新時也要同步該副本的 `rules`。擴展中的規則清單會覆蓋訂閱內的清單。 [Clash Verge Rev 擴展配置說明](https://www.clashverge.dev/guide/extend.html)

## Shadowrocket

將上表的 `HongKong.conf` URL 加入配置，選用該配置及代理節點，然後將全局路由設為「配置」。

## Google Antigravity（香港）

截至 2026-12-05，Google 官方已將香港列為 Antigravity 支援地區。兩份配置中的 Antigravity 專用網域會按預設規則直連。 [Google 官方支援地區](https://antigravity.google/docs/faq/#what-is-google-antigravitys-geographical-availability)

`aicode.googleapis.com`、`cloudaicompanion.googleapis.com`、`cloudcode-pa.googleapis.com` 和 `daily-cloudcode-pa.googleapis.com` 仍走 `PROXY`。Antigravity 使用這些共用 API 時，相應的請求也會經代理。
