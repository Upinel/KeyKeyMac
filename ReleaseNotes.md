## KeyKeyMac: Upinel Edition v1.1.3.2

源自原作者 [keithligh/KeyKeyMac](https://github.com/keithligh/KeyKeyMac) v1.1.3 的獨立變體，專注英文＋速成＋英譯中混打。
An independent variant that diverged from [keithligh/KeyKeyMac](https://github.com/keithligh/KeyKeyMac) v1.1.3, focused on mixed English + Quick + En2Zh typing.

### 繁體中文

- **英文送出後自動加空格，現在預設開啟：** 打英文時每個字只需按一次空白鍵。直接按標點不會多出空格，例如 `but,`。適用於所有混合輸入。
- **如何關閉：** 偏好設定 → 倉頡/速成 → 混合輸入。已儲存過偏好設定的用戶會保留原來的選擇，如要使用請自行開啟。
- **全新安裝只啟用兩個速成混打模式：** 預設使用「混合輸入（速成五代＋英譯）」、深色主題及橫式候選窗。其他輸入法仍然保留，可在「偏好設定 → 一般」啟用。升級會保留原有設定。
- **說明文件改寫：** README 改為介紹本變體的打法、目標和已知限制。

### English

- **A space after typed English is now on by default:** press Space once per word. Punctuation typed straight after a word gets no extra space, as in `but,`. This applies to all mixed modes.
- **To turn it off:** Preferences → Cangjie, under mixed input. If you have saved preferences before, your existing choice is kept, so turn it on there if you want it.
- **New installs enable only the two Quick mixed modes:** they start in Mixed (Quick 5 + EN) with the dark theme and a horizontal candidate window. The other input methods are still included and can be enabled in Preferences → General. Upgrades keep existing settings.
- **Rewritten documentation:** the README now covers how this variant works, its goal and its known limits.

### 下載 / Downloads

- `KeyKeyMac-1.1.3.2.pkg`：安裝程式（建議）/ Installer (recommended)
- `KeyKeyMac-1.1.3.2-Universal.dmg`：磁碟映像檔，內附安裝程式及解除安裝工具 / Disk image with the installer and uninstaller
- `SHA256SUMS.txt`：校驗碼 / Checksums

支援 macOS 13 或以上，Apple Silicon 及 Intel 通用。安裝檔未經 Apple 公證；首次開啟如被阻擋，請到「系統設定 → 隱私權與安全性」選擇強制打開。個人詞庫及偏好設定會保留。
Requires macOS 13 or later, Apple Silicon or Intel. The installer is not notarized by Apple; if it is blocked, use **Open Anyway** in System Settings → Privacy & Security. Your phrases and preferences are kept.

原作者 / Original author: Keith Li. MIT License.

---

## KeyKey for macOS v1.1.3.1（Upinel 分支版）

以原作者 [keithligh/KeyKeyMac](https://github.com/keithligh/KeyKeyMac) v1.1.3 為基礎。
Based on [keithligh/KeyKeyMac](https://github.com/keithligh/KeyKeyMac) v1.1.3.

### 繁體中文

- **新增「混合輸入（速成五代＋粵語＋英譯）」及「混合輸入（速成五代＋英譯）」。** 後者不顯示粵語拼音候選，其餘規則相同。
- **連打速成碼出詞：** 如 `hion` → 我們、`dwjjmwlp` → 東南西北，支援二至四字詞。含單鍵字的詞（如「一個」、「大家」）暫不支援。
- **英文直接輸入：** 空白鍵送出第 1 位的英文原文，速成由 `2` 開始（可關閉）；`google.com`、`don't` 可整串輸入。
- **固定半形輸出：** 兩種速成混合輸入不受全形模式及 `Shift+Space` 影響。
- **新增兩項設定（預設關閉）：** 按 `Enter` 送出英文後加空格；選取英文原文（空白鍵／`1`）後加空格。位置：偏好設定 → 倉頡/速成 → 混合輸入。
- **「檢查更新」改為檢查本分支的版本，** 以免更新至不含上述模式的原版。

### English

- **Two new modes:** Mixed (Quick 5 + Cantonese + EN) and Mixed (Quick 5 + EN). The second omits Cantonese romanization candidates; everything else is the same.
- **Words from concatenated Quick codes:** `hion` → 我們, `dwjjmwlp` → 東南西北 (2–4 characters). Words containing a single-key character, such as 一個 and 大家, are not supported yet.
- **Direct English typing:** Space commits the typed English at `1` and Quick starts at `2` (can be turned off). `google.com` and `don't` can be typed in one go.
- **Always half-width** in both Quick 5 mixed modes, regardless of Full-Width mode or `Shift+Space`.
- **Two new settings, off by default:** add a space after English committed with `Enter`, or with Space / `1`.
- **Check for Updates now uses this fork's releases,** so an update does not remove these modes.

### 下載 / Downloads

- `KeyKeyMac-1.1.3.1.pkg`：安裝程式（建議）/ Installer (recommended)
- `KeyKeyMac-1.1.3.1-Universal.dmg`：磁碟映像檔，內附安裝程式及解除安裝工具 / Disk image with the installer and uninstaller
- `SHA256SUMS.txt`：校驗碼 / Checksums

支援 macOS 13 或以上，Apple Silicon 及 Intel 通用。安裝檔未經 Apple 公證；首次開啟如被阻擋，請到「系統設定 → 隱私權與安全性」選擇強制打開。個人詞庫及偏好設定會保留。
Requires macOS 13 or later, Apple Silicon or Intel. The installer is not notarized by Apple; if it is blocked, use **Open Anyway** in System Settings → Privacy & Security. Your phrases and preferences are kept.

原作者 / Original author: Keith Li. MIT License.

---

## KeyKey for macOS v1.1.3

本版本以繁體中文與英文雙語發佈版本說明。
KeyKey for macOS publishes bilingual Traditional Chinese and English release notes.

### 繁體中文

- **修正 `混合輸入（倉頡＋粵語＋英譯）` 精確字碼後之倉頡字首延伸候選（解決 KeyKeyMac #6，同步上游 KeyKeyWin v1.1.3）：**
  - 於 `EngineRust` 共用核心抽出單一 `collect_blended_cangjie_prefix_hits` 收集器，在 `混合輸入`（`BlendedMixed`，徽章 `混`）中新增 Layer 3.5：當已輸入的 3 至 4 碼已有精確倉頡字（例如 `rrr` → `#1 品`、`rsh` → `#1 叨`）時，亦會於粵語（`粵`）與英譯（`英譯`）候選之後、結尾英文原文（`EN`）之前，補上最多 12 個 `BIG5-HKSCS` 雙碼倉頡字首延伸候選字並附 `(+字根) · 倉` 提示（例如 `rrr` 完整列出 `品` 及 `喿 (+木)`、`噪 (+木)`、`𠻝 (+竹)`、`嘽 (+十)`、`碞 (+口)`、`㗊 (+口)`、`㗁 (+尸)`、`喦 (+山)`、`嵒 (+山)` 與結尾 `rrr`）。
  - 同時以 `cj_prefix_tail_start` 將 Layer 3.5 排除於 Step 5 `#2+` 二元詞加權重排之外，確保 `#1` 精確倉頡字（空白鍵直接送出 `品`）、`#2` 粵語／英譯候選（例如 `tlw` → `#1 苖`、`#2 銅鑼灣`，即使前文為 `香` 亦不會被字首候選 `黄` 擠下）、Layer 1b（無精確倉頡碼時維持上限 6 筆）、`BIG5-HKSCS` 預設字集（`but` → `但係`）與 `Enter` 送出英文原文皆完整不變。
  - 獨立的經典 `倉頡三代` 與 `倉頡五代（香港）` 維持原汁原味 Yahoo! KeyKey 精確取碼手感（需要字首查詢時可繼續使用 `*` 萬用字元，例如 `rrr*`）。
- **測試與跨平台版本對齊：**
  - 通過全部 114 項 Rust 核心單元測試（含 `test_v113_blended_mixed_post_exact_cangjie_prefix_tail`，零編譯警告）及 `KeyKeyMacTests`（新增 `S13u` 真實 `KeyKeyLexicon.klm` 回歸測試驗證 `rrr`、`rsh`、`tlw` + 二元詞保護、`but` 與 `abc`），並與 `KeyKeyWin` `v1.1.3` 對齊版本號。
- **升級方式：** 已安裝舊版本的用戶可透過浮動語言列齒輪圖示的 **「檢查更新…」**（或 **「偏好設定 → 關於 → 立即檢查更新」**）或直接執行下方 `KeyKeyMac-1.1.3.pkg` 升級（完整保留 `~/Library/Application Support/KeyKey` 內的個人詞庫、自訂 `.cin` 碼表與偏好設定）。若安裝後舊版進程仍駐留於已開啟之應用程式，請重新開啟該應用程式或登出再登入一次。

### English

- **Live Post-Exact Cangjie Prefix Completions in Mixed Mode (Resolves KeyKeyMac #6, Synced from Upstream KeyKeyWin v1.1.3):**
  - Refactored dual-code Cangjie prefix collection in `EngineRust` into a single-owner `collect_blended_cangjie_prefix_hits` helper and added Layer 3.5 to `BlendedMixed` (`混合輸入（倉頡＋粵語＋英譯）`, badge `混`): when a 3-to-4-key radical sequence already has an exact Cangjie character (such as `rrr` -> `#1 品` or `rsh` -> `#1 叨`), `BlendedMixed` now appends up to 12 `BIG5-HKSCS` dual-code Cangjie prefix completions with dynamic `(+radical) · 倉` hints (for `rrr`: `品`, `喿 (+木)`, `噪 (+木)`, `𠻝 (+竹)`, `嘽 (+十)`, `碞 (+口)`, `㗊 (+口)`, `㗁 (+尸)`, `喦 (+山)`, `嵒 (+山)`, followed by trailing `rrr`) strictly after Cantonese (`粵`) and English (`英譯`) candidates and before trailing `EN`.
  - Recorded `cj_prefix_tail_start` to exclude Layer 3.5 from Step 5 `#2+` bigram reordering, preserving locked `#1` exact Cangjie (`Space` commits `品`), `#2` Cantonese and English ordering (`tlw` keeps `#1 苖` and `#2 銅鑼灣` ahead of `黄`/`蔞` even after `香`), Layer 1b's 6-item cap when `cj_exact_count == 0`, `BIG5-HKSCS` filtering (`but` -> `但係`), and `Enter` raw-English commit from Page 1.
  - Standalone classic `Cangjie 3` and `Cangjie 5 (HK)` remain 100% authentic Yahoo! KeyKey exact-code behavior (with explicit `*` wildcard lookup such as `rrr*`).
- **Verification & Cross-Platform Alignment:**
  - Verified all 114 Rust unit tests (including `test_v113_blended_mixed_post_exact_cangjie_prefix_tail` with 0 compiler warnings) and `KeyKeyMacTests` (new cooked-KLM `S13u` regression test covering `rrr`, `rsh`, `tlw` + bigram guard, `but`, and `abc`), and aligned all macOS bundle/package metadata to `v1.1.3`.
- **Upgrade Path:** Upgrade via **Floating Bar gear → Check for Updates…** (or **Preferences → About → Check for Updates**) or run `KeyKeyMac-1.1.3.pkg` directly while preserving `~/Library/Application Support/KeyKey` user phrases, custom `.cin` tables, and preferences. If an already-open app retains an earlier session, reopen that app or log out and back in once.

### 下載與校驗 / Downloads & Checksums

- **安裝及一鍵升級程式 / Recommended Installer & Upgrader:** `KeyKeyMac-1.1.3.pkg` (~24 MiB, Universal macOS 13+ Apple Silicon `arm64` & Intel `x86_64`)
- **通用磁碟映像檔 / Universal Disk Image:** `KeyKeyMac-1.1.3-Universal.dmg` (~24 MiB, bundles `.pkg`, `Uninstall KeyKeyMac.command`, `README`, and License Notices)
- **SHA-256 校驗碼 / Checksums:** `SHA256SUMS.txt`

KeyKeyMac created by Keith Li, follow me on [LinkedIn](https://www.linkedin.com/in/keithlihk/) or [keithli.com](https://keithli.com/). Sister editions: [KeyKeyWin](https://github.com/keithligh/KeyKeyWin) (Windows 11) · [KeyKeyLinux](https://github.com/keithligh/KeyKeyLinux) (Ubuntu Linux) · Default Cantonese scheme: [NewYale (新耶魯)](https://github.com/keithligh/NewYale). MIT License.

**Full Changelog**: https://github.com/keithligh/KeyKeyMac/compare/v1.1.2...v1.1.3
