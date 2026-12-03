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

3. 使用 `Rule` 模式，在 `PROXY` 組選擇一個可用節點。

代理節點由配置中的訂閱定期更新。要更新分流規則，下載最新的 `HongKong.yaml`，填回自己的訂閱網址再匯入。

## Shadowrocket

將上表的 `HongKong.conf` URL 加入配置，選用該配置及代理節點，然後將全局路由設為「配置」。

## Google Antigravity（香港）

根據 [2026-12-03 香港媒體報道](https://www.newmobilelife.com/2026/12/03/hong-kong-access-google-antigravity-without-vpn/)，香港用戶可能已可直接使用 Antigravity。因此，Shadowrocket 及 Mihomo 配置只把 **Antigravity 專用網域**改為 `DIRECT`。

`aicode.googleapis.com`、`cloudaicompanion.googleapis.com`、`cloudcode-pa.googleapis.com` 和 `daily-cloudcode-pa.googleapis.com` 是可能與 Gemini Code Assist 共用的 API，暫時保留 `PROXY`。**這不是 Antigravity 完全直連**：登入或模型請求仍可能經代理，亦未針對 Claude 模型作個別分流。

截至 2026-12-03，[Google 官方支援地區名單](https://antigravity.google/docs/faq)仍未列出香港。以上修改是有限度的路由調整，不代表 Google 已官方確認香港帳戶可用；實際可用性須以香港直連網絡的登入、模型請求及連線紀錄驗證。
