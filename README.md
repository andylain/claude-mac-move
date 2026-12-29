# claude-mac-move

換新 Mac 的時候，把 Claude Code 整個搬過去：對話、專案、記憶、規則、skill。搬完打開 Claude App，左邊就看得到以前的對話，可以接著聊。

Move Claude Code from an old Mac to a new one: conversations (including the Claude desktop app's sidebar list), project folders, memory, rules and skills. See [English](#english) below.

> **測試版，非官方工具**，和 Anthropic 無關。目前在一台真的換機的 Mac 上搬過，其他是用模擬資料測的。舊電腦的資料請先留著，不要急著清掉。

圖文教學：[換新 Mac，把整個 Claude 搬過去](https://blog.andylain.com/2026/12/move-claude-code-to-new-mac.html)

裡面有兩個小工具，可以分開用：

| 檔案 | 做什麼 |
| --- | --- |
| [`move-claude.command`](move-claude.command) | 把舊 Mac 的 Claude 搬到新 Mac |
| [`mac-app-picker.html`](mac-app-picker.html) | 勾選要裝的 Mac 軟體，產生一行安裝指令（[線上直接用](https://host.andylain.com/mac-app-picker/)） |

## 搬 Claude

### 先確認

- 兩台都是 Mac，都在手邊，連同一個 Wi-Fi
- 新電腦裝好 [Claude](https://claude.ai/download)，登入和舊電腦**一樣的帳號**
- 你記得舊電腦的解鎖密碼

### 1. 舊電腦

1. 系統設定 → 一般 → 共享 → 打開「遠端登入」
2. 按旁邊的 ⓘ，打開「允許遠端使用者取用完整磁碟」
3. 系統設定 → Wi-Fi → 目前網路的「詳細資訊」→ 記下 IP 位址
4. 打開「終端機」，輸入 `whoami`，記下帳號名稱
5. 按 Cmd+Q 關掉 Claude，螢幕不要闔上

### 2. 新電腦

按 Cmd+Q 關掉 Claude，打開「終端機」，貼上這兩行：

```bash
curl -fsSL https://raw.githubusercontent.com/andylain/claude-mac-move/main/move-claude.command -o ~/Downloads/move-claude.command
caffeinate -i zsh ~/Downloads/move-claude.command
```

照畫面輸入 `帳號名稱@IP 位址`（像 `amy@192.168.1.20`）和舊電腦的密碼。看到專案清單後按 Enter，就會開始搬。

### 3. 搬完

1. 打開 Claude → Code，點左邊一段舊對話，問「我們上次做到哪？」
2. 回到舊電腦，把「遠端登入」**關掉**

中間斷掉或有東西沒搬到，再跑一次就好，搬過的會跳過。

## 會搬什麼

| 會搬 | 不會搬 |
| --- | --- |
| 所有 Claude Code 對話 | 登入狀態 |
| Claude App 左邊的對話清單 | 外接工具（MCP）的設定和金鑰，只列出名稱 |
| 專案資料夾，放在一樣的位置 | `node_modules` |
| 每個專案的記憶 | `settings.json`、外掛、排程 |
| `~/.claude` 裡的 `CLAUDE.md`、skill、agents、commands | 雲端硬碟裡的檔案（登入雲端硬碟就會有） |
| git 的名字和信箱（新電腦還沒設定時） | 家目錄以外的專案檔案，會提醒你手動複製 |

claude.ai 網頁上的一般聊天本來就存在雲端，登入就看得到，不用搬。

## 它會動到什麼

- **舊電腦只讀取**，不修改、不刪除
- 新電腦比較新的檔案不會被蓋掉；被取代的舊檔會備份在 `~/Claude舊專案/搬家前備份/`
- 新電腦的 `~/.claude/settings.json` 會把 `cleanupPeriodDays` 設成 3650，避免舊對話被自動清掉
- 新電腦的 `~/.claude/CLAUDE.md` 最後會加一小段，告訴 Claude 去哪裡查舊專案
- 會多一個 `~/Claude舊專案/`：索引、整理成文字的舊對話、搬家報告
- 要不要讓新電腦插電時不休眠，會先問你

檔案直接在兩台電腦之間傳，不經過其他伺服器。專案資料夾是整個複製，裡面如果有 `.env` 或金鑰，也會一起過去。

## 小提醒

- 對話檔和 App 左邊的清單，都是 Claude 自己的內部格式，之後改版可能會失效
- 兩台搬完之後不會同步，選一台當主力
- 企業部署的 Claude Desktop 有[官方的匯出匯入](https://claude.com/docs/third-party/claude-desktop/move-to-new-device)，管理員有打開的話，用官方的
- 習慣用終端機、想自己控制每一步，可以看 [claude-code-migrate](https://github.com/emreonal11/claude-code-migrate)

## 一次裝好 Mac 軟體

打開 **[線上版](https://host.andylain.com/mac-app-picker/)**，勾選軟體，複製那行指令貼到「終端機」。也可以下載 [`mac-app-picker.html`](mac-app-picker.html)，用瀏覽器打開。

它用的是 [Homebrew](https://brew.sh/)，還沒裝的話會先裝。想加別的軟體，到 [Homebrew 的清單](https://formulae.brew.sh/cask/)找代號，加進檔案裡的 `APPS`。

## English

**Beta and unofficial.** Not affiliated with Anthropic. Verified on one real Mac-to-Mac move plus simulated data. Keep your old Mac's data until you've checked everything. The interface is in Traditional Chinese.

**`move-claude.command`** runs on the *new* Mac and pulls from the old one over SSH and rsync. The old Mac is only read.

1. On the old Mac, turn on **System Settings → General → Sharing → Remote Login**, and allow full disk access for remote users under ⓘ. Quit Claude.
2. On the new Mac, install Claude, sign in to the same account, then quit it.
3. Run the two commands above in Terminal. Enter `user@ip-address`, then the old Mac's password, then press Enter to start.
4. Open Claude → Code and pick an old conversation. Turn Remote Login off on the old Mac.

It copies transcripts, the desktop app's sidebar list, project folders (without `node_modules`), memory, `CLAUDE.md`, skills, agents and commands. It doesn't copy sign-ins, MCP servers, plugins, scheduled tasks or `settings.json`. On the new Mac it sets `cleanupPeriodDays` to 3650 and adds a short section to `~/.claude/CLAUDE.md`. It's safe to run again. Transcripts and the sidebar list are internal formats, so a Claude update may break this.

**`mac-app-picker.html`** lets you tick Mac apps and gives you one Homebrew command to install them. [Use it online](https://host.andylain.com/mac-app-picker/).

## 授權 License

[MIT](LICENSE)。由[安迪連](https://blog.andylain.com/)和 Claude 一起做的。
