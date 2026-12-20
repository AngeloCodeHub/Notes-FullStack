
- [10種DNS記錄類型](https://www.facebook.com/reel/1033732059773373)
- [20 個 DNS 記錄及其作用](https://www.facebook.com/reel/1499639968965880)
- [Resolve-DnsName: Master DNS Record Lookup in PowerShell](https://adamtheautomator.com/resolve-dnsname/)
- [DNS資源紀錄(Resource Record)介紹](https://dns-learning.twnic.tw/bind/intro6.html)
- [DNS Record Types](https://www.facebook.com/photo/?fbid=1277123114414410)

---
在 DNS 設定中，**`@` 符號代表「根網域」（Root Domain）或「裸網域」（Apex Domain），也就是不帶任何子網域前綴的原始網域名稱本身**。 [[1](https://www.cloudflare.com/zh-tw/learning/dns/dns-records/dns-a-record/), [2](https://realnewbie.com/posts/what-is-a-record-in-dns-pointing-domain-to-your-server-ip)]

在 [Cloudflare DNS A 記錄說明](https://www.cloudflare.com/zh-tw/learning/dns/dns-records/dns-a-record/) 中，將 A 記錄的主機名稱填寫為 `@`，等同於直接指向你的主網域（例如 `example.com`）。 [[1](https://realnewbie.com/posts/what-is-a-record-in-dns-pointing-domain-to-your-server-ip), [2](https://www.cloudflare.com/zh-tw/learning/dns/dns-records/dns-a-record/)]

常見填寫方式對照

假設你購買的網域是 `example.com`，主機的 IP 位址是 `192.0.2.1`： [[1](https://www.cloudflare.com/zh-tw/learning/dns/dns-records/dns-a-record/), [2](https://realnewbie.com/posts/what-is-a-record-in-dns-pointing-domain-to-your-server-ip)]

| 紀錄類型 (Type) | 名稱 / 主機 (Name / Host) | 指向的值 (Value) | 實際生效的網址                    |
| ----------- | --------------------- | ------------ | -------------------------- |
| **A**       | **`@`**               | `192.0.2.1`  | `example.com`（不加 www）      |
| **A**       | **`www`**             | `192.0.2.1`  | `www.example.com`（加上 www）  |
| **A**       | **`blog`**            | `192.0.2.1`  | `https://example.com`（子網域） |

設定時的注意事項

- **兩者通常需同時設定**。為了確保訪客無論輸入 `example.com` 或 `www.example.com` 都能連上網站，實務上通常會同時建立 `@` 與 `www` 兩筆紀錄（或將 `www` 用 CNAME 指向 `@`）。

- **部分代管商介面差異**。大多數 DNS 管理後台（如 Cloudflare、GoDaddy、Namecheap）都支援使用 `@` 代表根網域；少數系統若不支援 `@`，則需將該欄位**留白**或直接輸入完整的 `example.com`。

- **生效時間（TTL）**。新增或修改 A 記錄後，全球 DNS 快取更新需要一點時間（視 TTL 秒數而定，常見預設為 300 秒至 14400 秒不等）。 [[1](https://www.cloudflare.com/zh-tw/learning/dns/dns-records/dns-a-record/), [2](https://www.cloudflare-cn.com/learning/dns/dns-records/dns-a-record/)]

如果你正在設定網站或網域，可以告訴我：

- 你使用的 **DNS 代管商**（如 Cloudflare、GoDaddy、中華電信等）
- 想達到的 **連線目標**（例如讓加不加 `www` 都能連到同一台主機，或指向特定雲端平台）

我可以提供更精確的欄位填寫建議。
