# 《天文醫案》（三喜齋昌純，安永二年，千葉大學附屬圖書館亥鼻分館，國書 300055487） / Tenbun ian — A Japanese Medical Casebook Attributed to Sankisai (1773 Edition)

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25650477)

本版由 AI 參照原圖補校 1 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

《天文醫案》是題三喜齋昌純的日本醫書，千葉大學藏本為安永二年（1773）刊本，扉頁題大阪星文堂，列若山立意評註、加藤玄順校正。上卷以辨別寒熱起筆，下卷從中風起述。敬齋在附言說明本書如何改寫原稿的平假名和行草字，也交代書名與傍註的來歷。讀者可據此比較片假名正文、旁列漢字與後加按語，研究醫學語彙如何隨刊印而改變。

一冊 70 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。疑讀另標，未經人工全文校訂。

Tenbun ian is a Japanese medical work attributed to Sankisai. Chiba University’s 1773 edition names the Osaka bookseller Seibundō and credits Wakayama 立意 and Katō 玄順 with commentary and correction. The upper volume opens with distinctions between cold and heat, the lower with chūfū. The editorial remarks explain how the editors recast a cursive manuscript in printed katakana and kanji. The juxtaposition of vernacular expressions, marginal characters and editorial commentary supports research on the history of medical language in Japan.

All 70 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.1** · [本版下載](https://github.com/poplolioi11/chiba-300055487-tenbun-ian/releases/tag/v0.2.1) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055487) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055487/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055487-tenbun-ian)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

全冊 70 幅。003 右面是扉頁，左面起〈敘〉，005 左面起〈序〉。007 左面至 008 為〈附言〉，說明刊本如何處理假名與傍註。009 左面起上卷，045 左面有天文十八年的題署。046 左面起下卷。067 左面至 068 右面可見行草，068 有刊記與版印，069 右面為書目。各幅印記、書眉與紙損見[逐幅註](frames.tsv)。

The title leaf is on the right in 003. The two prefaces begin on the left in 003 and 005. The editorial remarks in 007–008 discuss the use of kana and glosses. The upper volume begins in 009 and ends in 045. The lower volume begins in 046. Cursive text spans 067–068. The imprint appears in 068 and the bookseller’s catalogue in 069.

〖 〗為暫讀，□ 為未辨。逐欄本以〔 〕記小字、旁訓、訓點與返點。閱讀本略去旁訓、訓點與返點，保留正文假名、重文、合文、句讀與正文數量。夾註及書目小字用圓括號，｜分隔原有小行。 逐欄本共 899 欄。閱讀本收有轉錄欄的 003–069，共 67 幅、899 欄。先右面再左面，各面由右至左。069 書目先上段再下段。PDF 頁邊標原欄號，長欄分行，頁首連至原圖。雙行夾註由右至左，註內另有音訓時也略去音訓。區分旁訓與主列小字屬編輯判讀，請對讀逐欄本及原圖。

Read the right side first, then the left, with columns running from right to left. In 069 read the upper row before the lower. Each PDF page links to its scan. Long columns wrap under one column ID. The reading edition retains kana in the main text, iteration marks, ligatures, punctuation and smaller numerals in the text. It omits side glosses and reading marks. Parentheses enclose retained annotations and catalogue details. The sign ｜ separates subcolumns. Compare the scans and column edition for editorial choices. The symbols 〖 〗 indicate tentative readings and □ an unread character.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 3508 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- Small-text offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 160 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 151 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300055487-tenbun-ian/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。依原欄保留漢字、假名、句圈、訓點與雙行夾註。旁訓多隨所註詞末列出，原圖位置以影像為準。閱讀本保留本文與句讀，簡省旁訓。透字與印記分列幅註，蟲損與行草難辨處標疑。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The column edition records kanji, kana, punctuation, reading marks and interlinear text. Glosses usually follow the word they accompany. Consult the scans for exact placement. The reading edition retains punctuation and omits side glosses. Frame notes distinguish seals and show-through. Uncertain readings include damaged and cursive text.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館藏，DIG-CBUL-11104，81642。國書資料庫題「天文医案」。第 003 幅扉題作「天文毉案」，第 007 幅序末署明和八年（1771），第 045 幅上卷末有天文十八年（1549）年款，第 046 幅始下卷。各年款與館目所記安永二年刊年分列。未附館方影像。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-11104, 81642. Source DOI 10.20730/300055487. NIJL title 天文医案. The title leaf reads 天文毉案 (003). The dates in the preface (1771, frame 007) and at the end of the upper volume (1549, frame 045) are distinct from the catalogue date of 1773. The lower volume begins in frame 046. Library images are excluded.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu，GitHub [poplolioi11](https://github.com/poplolioi11)）整理。Chu, Chen-Yu (2026). *《天文醫案》（三喜齋昌純，安永二年，千葉大學附屬圖書館亥鼻分館，國書 300055487） / Tenbun ian — A Japanese Medical Casebook Attributed to Sankisai (1773 Edition)*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300055487-tenbun-ian/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055487-tenbun-ian/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
