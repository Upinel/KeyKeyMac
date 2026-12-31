<div align="center">
  <img src="docs/assets/keykey-logo.png" alt="KeyKey for macOS 標誌" width="108" height="108" />
  <h1>KeyKeyMac: Upinel Edition</h1>
  <p>英文＋速成＋英譯中混打輸入法</p>
  <p><strong>目標：成為你電腦上唯一需要的輸入法，連中英切換都不用。</strong></p>
  <p>
    <strong>繁體中文</strong> &nbsp;|&nbsp; <a href="README.en.md"><strong>English</strong></a>
  </p>
  <p>
    <a href="https://github.com/Upinel/KeyKeyMac/releases/latest"><img src="docs/assets/badge-release.svg" alt="最新版本 v1.1.3.2" height="24" /></a>
    <a href="#下載及安裝"><img src="docs/assets/badge-platform.svg" alt="macOS 13+: Apple Silicon 與 Intel" height="24" /></a>
    <a href="#私隱"><img src="docs/assets/badge-privacy.svg" alt="離線輸入法引擎、零追蹤" height="24" /></a>
    <a href="LICENSE.txt"><img src="docs/assets/badge-license.svg" alt="MIT 開源授權" height="24" /></a>
  </p>
</div>

英文、速成五代、英文翻譯成中文，全部在同一個模式內完成。打英文就出英文，打速成碼就選中文，想不起速成碼就直接打英文找中文。

> **這是獨立發展的變體版本。** 本專案源自 Keith Li 的 [keithligh/KeyKeyMac](https://github.com/keithligh/KeyKeyMac)（v1.1.3），之後按自己的方向發展。原版以粵語輸入優先，並與 Windows、Linux 版保持一致；本版專注 macOS 上的英文＋速成＋英譯中混打。
>
> **分支紀錄：** 速成混打功能最初以 [keithligh/KeyKeyMac PR #10](https://github.com/keithligh/KeyKeyMac/pull/10) 提交給原版。因跨平台架構及產品方向不同，該 PR 沒有合併，並於 2026 年 12 月 31 日關閉，本專案由此獨立發展。

## 作者的話

呢個係由 Keith Sir 嘅 KeyKeyMac 變體出嚟，可以唔轉輸入法，**英文＋速成＋英譯中**直接連打。

Keith Sir 本身係做**倉頡＋粵語＋英譯中**連打，中文行先，打英文要按 `Enter` 送出，打長句英文通常都要轉輸入法。我喺呢個基礎上面，改做**英文（直接 `Space`（有空格）／`Enter`（無空格）式連打）＋速成（詞語連打）＋英譯中**咁混合連打。

最主要嘅取捨，係正常速成嘅 1 號位變咗做 2 號位，1 號位畀咗英文自然連打用。所以速成選字會向後移一個位，換嚟英文可以直接咁打出嚟。

— Upinel

## 打法

以下是「**混合輸入（速成五代＋英譯）**」的預設行為，`␣` 代表空白鍵，`⏎` 代表 Enter 鍵：

| 想打 | 按鍵 | 結果 |
| :--- | :--- | :--- |
| 英文 | `hello` `␣` | `hello`（自動補空格） |
| 網址 | `google.com` `⏎` | `google.com`（無空格） |
| 寫程式，或任何不想在後面加空格的英文 | `console.log` `⏎` | `console.log`（無空格） |
| 在瀏覽器網址列開啟網站 | `google.com` `⏎` `⏎` | 第一下送出 `google.com`，第二下前往網站 |
| 速成單字 | `ha` `2` | 香 |
| 速成連打出詞 | `hion` `2` | 我們 |
| 四字詞 | `dwjjmwlp` `2` | 東南西北 |
| 英譯中 | `but` `2` | 但係 |

**中英混合長句：** `I go to school by bus, and 今日天氣好好`，全程不用切換輸入法。

| 部分 | 按鍵 | 結果 |
| :--- | :--- | :--- |
| 英文 | `I` `␣` `go` `␣` `to` `␣` `school` `␣` `by` `␣` `bus,` `␣` `and` `␣` | `I go to school by bus, and `（每個字自動補空格） |
| 速成單字 | `on` `3` `a` `2` | 今日 |
| 英譯中 | `weather` `2` | 天氣 |
| 速成連打出詞 | `vdvd` `2` | 好好 |

- **第 1 位永遠是你打的英文，** 按空白鍵直接送出；中文候選由 `2` 開始。
- **連打速成碼直接出詞：** 支援詞庫內的二至四字詞，以及你的自訂聯想詞。選過的詞會自動提前。
- **英譯中：** 例如 `forget` 可找到「唔記得」，`lift` 可找到「𨋢」。也可以匯入自己的 `CustomEnglishTranslation.txt`。
- **固定半形：** 標點鍵一律輸出半形，不受全形模式或 `Shift+Space` 影響。中文標點可用速成的 `z` 碼，例如 `zb` 再按 `2` 出「，」。

### 打英文句子

每個字按一下空白鍵，就會送出英文並自動補上空格，和平時打英文一樣。直接按標點則不會多出空格，例如 `but,`。

| 「選取英文原文（空白鍵／1）後自動加空格」 | 按鍵 |
| :--- | :--- |
| 開啟（預設） | `I␣go␣to␣school` |
| 關閉 | `I␣␣go␣␣to␣␣school` |

這個設定在「**偏好設定 → 倉頡/速成 → 混合輸入**」。從 v1.1.3.1 或之前升級時，會保留你已儲存的選擇。

同一頁還可以設定按 `Enter` 送出英文後自動加空格，或關閉「英文排第 1 位」。

## 兩個速成混打模式

| 模式 | 內容 |
| :--- | :--- |
| **混合輸入（速成五代＋英譯）** | 本版的重點：英文、速成五代、英譯中 |
| **混合輸入（速成五代＋粵語＋英譯）** | 同上，另加粵語拼音候選 |

兩者的英文輸入、連打出詞、半形標點和設定完全相同。全新安裝只會啟用這兩個模式，並預設使用深色主題和橫式候選窗。

原版的 12 種輸入法全部保留，包括智慧粵語、倉頡、五筆畫、漢語拼音和注音，可在「**偏好設定 → 一般**」啟用；自訂 `.cin` 碼表同樣支援。

## 下載及安裝

需要 macOS 13 或以上，Apple Silicon 及 Intel 通用。

| 檔案 | 說明 |
| :--- | :--- |
| **[KeyKeyMac-1.1.3.2.pkg](https://github.com/Upinel/KeyKeyMac/releases/download/v1.1.3.2/KeyKeyMac-1.1.3.2.pkg)** | 安裝程式（建議） |
| [KeyKeyMac-1.1.3.2-Universal.dmg](https://github.com/Upinel/KeyKeyMac/releases/download/v1.1.3.2/KeyKeyMac-1.1.3.2-Universal.dmg) | 磁碟映像檔，內附安裝程式及解除安裝工具 |
| [SHA256SUMS.txt](https://github.com/Upinel/KeyKeyMac/releases/download/v1.1.3.2/SHA256SUMS.txt) | 校驗碼 |

1. **安裝：** 執行 `.pkg`。安裝檔未經 Apple 公證，如被阻擋，請到「**系統設定 → 隱私權與安全性**」點按「**強制打開**」。
2. **切換到 KeyKey：** 按 `⌃Space` 或 `🌐`。如果找不到，到「**系統設定 → 鍵盤 → 文字輸入 → 輸入來源 → 編輯…**」加入 KeyKey，或登出再登入一次。
3. **開始打字：** 全新安裝預設使用「**混合輸入（速成五代＋英譯）**」。按 `Ctrl + \` 可切換到加入粵語拼音的版本。

從舊版或原版升級會保留你的設定；如仍在使用其他輸入法，請按選單列的 KeyKey 圖示選擇混打模式。

> **與原版只能擇一安裝。** 兩者的 App 名稱和安裝位置相同，後安裝的會取代先安裝的，個人詞庫和設定會保留。

**更新：** 到「偏好設定 → 關於 → 立即檢查更新」，會檢查本專案的版本，不會更新到原版。

**解除安裝：** 執行 `.dmg` 內的 `Uninstall KeyKeyMac.command`。個人詞庫預設會保留。

## 離目標還差甚麼

「完全不用切換」是目標，目前仍有以下限制：

- **夾數字的英文：** 候選窗開着時，數字鍵用來選字，所以 `mp3` 這類字可能會選中候選字。
- **含單鍵字的詞：** 「一個」、「大家」等詞暫時不能連打，要逐字輸入。
- **速成萬用字元：** `?` 和 `*` 在混打模式是標點，不是萬用字元。

歡迎以 [Pull Request](https://github.com/Upinel/KeyKeyMac/pulls) 一起改善。

## 介面

以下截圖來自原版，展示兩個版本共用的介面，未包括新的速成混打模式。

<img src="docs/assets/hero-showcase.png" alt="KeyKey 浮動狀態列、候選窗、符號表及反查提示" width="100%" />

<details>
<summary><strong>更多截圖</strong></summary>
<br />
<img src="docs/assets/imk-tools-showcase.png" alt="螢幕標點符號鍵盤、符號表、橫式候選窗及選單列圖示" width="100%" />
<table>
  <tr>
    <td width="50%"><img src="docs/assets/prefs-cangjie.png" alt="倉頡與速成設定" width="100%" /></td>
    <td width="50%"><img src="docs/assets/prefs-cantonese.png" alt="智慧粵語設定" width="100%" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/prefs-generic-cin.png" alt="通用及自訂 .cin 碼表設定" width="100%" /></td>
    <td width="50%"><img src="docs/assets/prefs-appearance.png" alt="外觀設定" width="100%" /></td>
  </tr>
</table>
</details>

## 私隱

輸入法完全離線運作，不含網路程式碼，打字內容和個人詞庫不會離開你的電腦。只有在你點按「立即檢查更新」時，偏好設定程式才會連線到 GitHub。

## 從原始碼編譯

需要 Xcode Command Line Tools 及 Rust。

```bash
rustup target add aarch64-apple-darwin x86_64-apple-darwin

# 編譯、執行全部測試並打包 .pkg 及 .dmg
./Tools/build-macos.sh --package

# 編譯並安裝到自己的帳號
./Tools/build-macos.sh --install-user
```

- **輸入法引擎：** `EngineRust/`，純 Rust，沒有外部套件。
- **macOS 介面：** `MacOS/`，使用 InputMethodKit、AppKit 及 SwiftUI。
- **不要直接執行 `Tools/sync-from-keykeywin.sh`：** 它會用原作者的引擎覆寫 `EngineRust/`，令速成混打消失。

## 原作者與相關專案

KeyKeyMac 由 **Keith Li** 創作（[LinkedIn](https://www.linkedin.com/in/keithlihk/)、[keithli.com](https://keithli.com)）。本版的引擎、詞庫和 macOS 介面都建基於這份作品，謹此致謝。英文＋速成混打變體由 [Upinel](https://github.com/Upinel) 維護，相關問題請勿向原作者回報。

如果你主要打粵語，或需要其他平台，請使用原作者的版本：

- [KeyKeyMac](https://github.com/keithligh/KeyKeyMac)：macOS 原版，粵語優先
- [KeyKeyWin](https://github.com/keithligh/KeyKeyWin)：Windows 11
- [KeyKeyLinux](https://github.com/keithligh/KeyKeyLinux)：Ubuntu
- [NewYale](https://github.com/keithligh/NewYale)：新耶魯粵語拼音方案

## 授權

本專案採用 [MIT 授權條款](LICENSE.txt)。詞庫來源及授權見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

<sub>本專案為獨立的開源社群專案，與香港特別行政區政府教育局（EDB）及 Yahoo 均無任何隸屬、官方合作、認可或贊助關係。</sub>
