# 國二理化題庫套件（science_qbank）

從《Science Fight 1》v4.5 獨立出來的題庫，給其他小遊戲共用。

- **範圍：** 分「二上」「二下」兩個學期，共 2,487 題（易 876、中 1,311、難 300）。
  - 二上：第 3～6 章、19 個小節，2,385 題。
  - 二下：第 1 章 化學反應（1-1 常見的化學反應：易 37、中 65），之後陸續新增。章節代號加「下」，例：`下1`、小節 `下1-1`、題號 `下1-1-easy-01`。
- **來源：** 易、中題來自老師提供的題庫；第 3～5 章的難題是 Claude 依會考題型原創；第 6 章暫無難題。

| 章（二上） | 小節 | 易 | 中 | 難 |
|---|---|---|---|---|
| 第3章 聲波 | 3-1～3-4 | 192 | 224 | 100 |
| 第4章 光 | 4-1～4-5 | 207 | 311 | 100 |
| 第5章 溫度與熱 | 5-1～5-5 | 180 | 382 | 100 |
| 第6章 物質的基本結構 | 6-1～6-5 | 260 | 329 | 0 |
| （二下）第1章 化學反應 | 下1-1 | 37 | 65 | 0 |

## 檔案

| 檔案 | 用途 |
|---|---|
| `question_bank.js` | 完整題庫＋QB 工具（約 10.4 MB）。網頁用 `<script src>` 載入即可使用 |
| `question_bank.json` | 完整題庫純資料（給其他程式或日後轉換用） |
| `chapters/qbank_ch3.js`～`qbank_ch6.js`、`qbank_ch下1.js` | 分章題庫＋QB 工具（1.9～3.7 MB）。可同時載入多個，會自動合併 |
| `sample_questions.json` | 小樣本（每個小節每種難度 1～2 題，圖片已省略，約 65 KB）。**給 Claude 看格式用** |
| `demo.html` | 示範小遊戲「理化快問快答」，可當範本 |

## 題目格式（schema v4）

```
QUESTION_BANK = {
  meta, chapters:[{id:'3', term:'二上', title:'第3章 聲波'}, …, {id:'下1', term:'二下', title:'第1章 化學反應'}],
  sections:[{id:'3-1', chapter:'3', title:'波動與波的傳播', easy:[題…], mid:[題…], hard:[題…]}, …]
}
題 = {id:'3-1-easy-01', question:HTML, options:[HTML×3~4], answer:0~3, answer_letter:'Ａ'~'Ｄ', explanation:HTML（可空）}
```

- `question`、`options`、`explanation` 都是 **HTML 字串**，可能含 `<img>`（圖片與公式以 data URI 內嵌）、`<u>`、`<sub>`、`<sup>`、`<table>`。顯示時要用 `innerHTML`，並限制圖片最大寬度。
- 約 23% 的題目含圖片。只能顯示純文字的遊戲（例如掉落字、打字遊戲）請用 `noImages:true` 排除。

## QB 工具（載入題庫檔後即可使用 `window.QB`）

```js
QB.terms()                          // [{id:'二上', chapters:[…]}, {id:'二下', chapters:[…]}]
QB.chapters('二下')                 // [{id:'下1', term:'二下', title:'第1章 化學反應'}]（不給參數＝全部）
QB.get({terms:['二下']})            // 只取二下的題目
QB.sections('3')                    // [{id:'3-1', chapter:'3', title, counts:{easy,mid,hard}}, …]（不給章＝全部）
QB.get({                            // 抽題，回傳複本陣列
  chapters:['3','6'],               // 或 sections:['3-1','6-2']；都不給＝全部
  levels:['easy','mid'],            // 'easy' 易／'mid' 中／'hard' 難（預設易＋中）
  count:10,                         // 題數（預設全部）
  shuffle:true,                     // 打亂題目順序（預設 true）
  shuffleOptions:true,              // 打亂選項並自動修正 answer（預設 true）
  noImages:false                    // true＝排除含圖片的題目
})
const d = QB.deck({sections:['5-3'], levels:['mid']});  // 不重複發題的牌堆
d.next(); d.left(); d.reset();      // 發完會自動重新洗牌
QB.check(q, 選的索引)                // 是否答對
QB.byId('4-2-mid-07')               // 依 ID 取題（原始選項順序）
QB.plain(html)                      // HTML 轉純文字（圖片會變成「[圖]」）
QB.hasImage(q)                      // 是否含圖片
```

每題回傳 `{id, term, chapter, section, level, question, options, answer, answer_letter, explanation}`。

## 放到其他遊戲的兩種做法

### 做法 A：放在 GitHub Pages，大家共用（推薦）
1. 把整個 `science_qbank` 資料夾上傳到你的 GitHub Pages 儲存庫，例如放在 `https://你的帳號.github.io/你的儲存庫/science_qbank/`。
2. 每個小遊戲的 HTML 加一行：
   ```html
   <script src="https://你的帳號.github.io/你的儲存庫/science_qbank/question_bank.js"></script>
   ```
   只需要部分章節時，改成載入 `chapters/qbank_ch3.js` 等分章檔。
3. 好處：題庫只要改一個地方，所有遊戲一起更新；每個遊戲的 HTML 也很小。

### 做法 B：題庫直接放進遊戲的 HTML（單一檔案）
把 `question_bank.js`（或分章檔）的內容放進 `<script>…</script>`，取代 `<script src>` 那一行。這適合需要單一檔案、可以離線使用的遊戲。

> **Claude 網址（artifact）的限制：** Claude 的網頁不能載入 github.io 上的檔案，所以要發布成 Claude 網址的遊戲只能用做法 B，而且整個檔案要在 16 MB 以內。完整題庫約 10.4 MB，若遊戲本身也很大，請改用分章檔。

## 請 Claude 做新遊戲時可以貼的提示詞

上傳 `README.md` 和 `sample_questions.json`（**不要上傳 10 MB 的完整題庫給 Claude 讀**），然後貼上：

```
我有一份理化題庫套件（說明見 README.md，格式範例見 sample_questions.json）。
請幫我設計一個「（遊戲類型，例如：打地鼠答題／賽車問答／太空射擊）」的單一 HTML 小遊戲：
1. 用 <script src="（你的題庫網址）/science_qbank/question_bank.js"></script> 載入題庫，透過 window.QB 取題，不要把題目內容寫進程式。
2. 開始畫面讓玩家用 QB.chapters()／QB.sections() 選章節、小節與難度。
3. 出題用 QB.deck() 或 QB.get()；答案判斷用 QB.check()。
4. 題目、選項、解析是 HTML（可能有圖片），用 innerHTML 顯示，並設定 img{max-width:100%}；答錯時顯示解析。
5. （如果遊戲只能顯示文字）抽題時加上 noImages:true。
6. 介面請用繁體中文，平板可操作。
```

如果要的是 Claude 網址版或單一檔案版，把第 1 點改成：「題庫先用 sample_questions.json 測試；做好後請把 question_bank.js 的內容整段嵌入 HTML 的 `<script>`」。

## 用 Science Fight 1 老師端新增題目（v4.6 起）
1. 老師登入 → 「📚 題庫管理」→「📥 匯入題本」，拖入 Word（.docx）或 PDF 題本（可一次多個）。
2. 檔名或題本第一行有「章-節」與「易／中／難」會自動分類，例如 `網頁遊戲用題庫-1-2-易.docx`、`二下1-3中.pdf`。
3. 新章節（例：代號「下1」、章名「二下 第1章 …」）可在匯入時或「📖 章節與題目」建立。
4. 新題目先存在老師電腦的瀏覽器；到「🚀 發布給學生」下載新的 `question_bank.js`，上傳到 GitHub 的 `science_qbank` 資料夾取代舊檔，學生重新整理即可。
