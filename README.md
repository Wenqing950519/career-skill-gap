# career-skill-gap｜找差距

盤點你目前的能力、標出跟目標方向的差距，並給每個差距一個 30 分鐘就能做完的驗證行動。

Career Tools 五階段的第 ② 步：**「我大概知道方向，但不知道自己有什麼。」**
→ [完整平台與其他階段](https://github.com/Wenqing950519/career-tools)

## 怎麼用

不用安裝任何東西。複製 [`SKILL.md`](SKILL.md) 的內容，貼進 ChatGPT、Claude 或任何 LLM，接著描述你做過的事就好。

Claude 使用者也可以把整個資料夾放進 `.claude/skills/`。

## 它會給你什麼

- 一張**能力地圖**：每項能力一張卡，標明精熟度
- 每項能力的**佐證**：這項能力是從你哪一句話來的
- **差距**：目標方向通常要求什麼，你目前的經驗落在哪
- **補的順序**與每項一個最小驗證行動

### 四階精熟度

| 階段 | 定義 |
| --- | --- |
| 待學習 | 尚未能穩定完成 |
| 初學 | 可在指引下完成 |
| 熟練 | 可獨立完成 |
| 精通 | 可穩定交付並協助他人 |

## 它不會做的事

- **不會替你打分數**，也不會給你「適合度百分比」或人格類型
- **不會把自評當成證據**。自評、佐證、市場要求是三條分開的線，永不互相代填
- **不會因為你沒有證據就降低你的自評**——那只表示履歷還不能引用這一項
- **不會替你決定精熟度**。它可以「建議」，但要你自己確認才算數
- **不會把職缺要求說成你的缺陷**。差距一律寫成可以補的東西

規則全文見 [`references/governance.md`](references/governance.md)。

## 範例

| 情境 | 輸入 | 輸出 |
| --- | --- | --- |
| 已有自評與 confirmed 證據 | [input-01](examples/input-01.md) | [output-01](examples/output-01.md) |
| 只講了做過的事，還沒自評 | [input-02](examples/input-02.md) | [output-02](examples/output-02.md) |

## 開發者

輸出格式有兩個消費者：人讀散文、網頁解析同一段散文、Career Town 匯入結尾的 JSON block。格式規範見 [`references/output-contract.md`](references/output-contract.md)。

驗證輸出是否符合契約：

```bash
python scripts/validate_response.py examples/output-02.md
```

---

Made by [Li-Sheng](https://lisheng.cv)
