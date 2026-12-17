# 小五科學科學習遊戲（第二段考）

A single-file browser game for Primary 5 Science (科學科) second-term exam
revision. It runs offline by opening `index.html`; no build step is needed to
play, no frameworks and no CDN.

## What it teaches

- **第5課 顯微鏡下的微生物** — 病毒、細菌、真菌、藻類；微生物在大自然和人類生活中的作用；抗生素與耐藥性
- **第6課 環境問題與可持續發展** — 污染類型與來源、監測污染科技、氣候變化、生物多樣性、生態安全、綠色生活
- **第7課 科技創造未來** — 科學與科技、人工智能、大數據、物聯網、創新科技的影響
- **第二段考預測模擬卷** — 按第一段考 9 節題型推理的 80 分模擬卷（非學校官方試卷）

## Summary Enhancement

Every lesson and the 隨機小測 finish with a **學習報告**:

- skill-by-skill performance (e.g. 微生物分類, 污染類型與來源, 人工智能);
- weak skills with a matching 溫習卡 and a short improvement tip;
- a review of the questions she got wrong (her answer, correct answer and
  explanation);
- a **「立即加強練習」** button that replays the missed questions and then serves
  related questions from a built-in practice bank, with a before/after
  comparison by skill.

Reports are shown after the lesson only; stars are saved between sessions.
The predicted paper keeps its existing per-section scores and 錯題再練.

## Modes

- **單人模式** — 自己挑戰，收集星星。
- **親子對戰** — 家長與孩子輪流出戰。
- **三個單元 + 隨機小測** — 每課先看溫習卡，再答 22–24 題；小測從三課隨機抽 20 題。
- **第二段考預測模擬卷** — 80 分、9 節、建議 25 分鐘，題型依次為不供詞填充、簡答、問答、填表、Venn、實驗、生活情境、資料分析、填圖。
- **考試分析與攻略** — 列出第一段考題型分佈、第二段考預測和每節答題技巧。
- **錯題再練** — 模擬卷完成後，可把錯題變成點選式 MC 再練。

All answers are tap-only (MC, multi-select, word bank, matching, ordering,
Venn, table); children never need to type Chinese.

## How to play

1. Open `index.html` in any modern browser, or visit:
   <https://kennethgame2021-hub.github.io/p5-science-game/>
2. Enter the family password (ask a parent).
3. Pick a unit or the predicted paper. Read the review cards, then answer.
4. After a unit, read the 學習報告, then press 「立即加強練習」 to practise the
   weak skills straight away.
5. Stars are saved in the browser with `localStorage`.

## Exam inference

The first Science exam is 80 marks, 25 minutes, with 9 fixed sections:

| 節 | 題型 | 分數 | 第一段考內容 |
|---|---|---|---|
| 一 | 不供詞填充 | 6% | 空氣佔有空間、氮氣 |
| 二 | 簡答題 | 6% | 肺、鼻 |
| 三 | 問答題 | 8% | 水的可逆轉變化、睾丸和卵巢功能 |
| 四 | 填表題 | 12% | 可逆轉 vs 不可逆轉的變化 |
| 五 | 比較異同（Venn） | 12% | 青春期男女的身體變化 |
| 六 | 實驗題 | 12% | 呼吸系統模型、紙包飲品氣壓 |
| 七 | 生活情境 | 6% | 真空和充氣包裝 |
| 八 | 資料分析 | 6% | 早餐營養、青春期影響因素 |
| 九 | 填圖題 | 12% | 呼吸系統器官 |

The predicted paper mirrors the same 9-section/80-mark pattern for lessons 5–7
and is clearly labelled as an inference, not an official school paper.

## 溫習資源（題庫與模擬卷）

Printable materials generated from the uploaded workbook pages, mock papers and
the 2026-27 first-exam paper (no student names or scores included):

- [P.5科學科_題庫.md](題庫/P.5科學科_題庫.md) — 320 questions with answers,
  difficulty, topic and source ([CSV](題庫/P.5科學科_題庫.csv) /
  [JSON](題庫/P.5科學科_題庫.json)), covering workbook lessons 5–7, unit
  revision 3・4, mock papers 1–2, the first-exam paper and 37 extra questions.
- [第二段考預測分析.md](題庫/第二段考預測分析.md) — first-exam format breakdown
  and second-exam prediction for lessons 5–7.
- [P.5科學科_第二段考_模擬試卷.pdf](模擬試卷/P.5科學科_第二段考_模擬試卷.pdf) —
  5-page, 80-mark, 25-minute mock paper matching the first-exam 9-section
  format ([Markdown](模擬試卷/P.5科學科_第二段考_模擬試卷.md)).
- [P.5科學科_第二段考_模擬試卷_答案.pdf](模擬試卷/P.5科學科_第二段考_模擬試卷_答案.pdf)
  — answer key, marking notes and common mistakes
  ([Markdown](模擬試卷/P.5科學科_第二段考_模擬試卷_答案.md)).

## Extending for later lessons

The content is data-driven so later lessons can be added without redesigning the
interface:

```
build-sources/p5-science-game/
  units.js        # add u8, u9... and append the key to UNIT_KEYS
  paperSecond.js  # add a paper to PAPERS / PAPER_KEYS and update ANALYSIS
  shell.html      # engine and UI (rarely needs changes)
  build.js        # combines the files into games/p5-science-game/index.html
```

Give each new unit a `cls` of `uc1`–`uc6` to reuse the existing card colours
(the quiz keeps `ucm`). Any new paper should keep the same 9-section/80-mark
prediction pattern unless the school confirms a different format.

After editing, run:

```powershell
node C:\Users\kenya\learning-games\build-sources\p5-science-game\build.js
node C:\Users\kenya\learning-games\build-sources\tests\test_p5_science.js
```

When the school confirms the exam scope, add the new unit(s) and, if needed, a
new paper following the same 9-section/80-mark pattern.

## Notes

- Exam content is adapted for private revision; student names, classes and
  scores were removed.
- Open-ended question types are converted to tap-only MC options.
- The game stores progress only in the current browser; 「重設全部進度」 clears it.
- Sound is on by default and can be muted; all visuals are inline (no external
  images or fonts).
