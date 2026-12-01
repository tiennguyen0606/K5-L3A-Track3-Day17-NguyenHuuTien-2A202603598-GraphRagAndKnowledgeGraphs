# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Nguyễn Hữu Tiến · **MSSV:** 2A202603598 · **Provider / model:** `LLM_PROVIDER=openai` (Gemini OpenAI-compatible), `MODEL_STRONG=gemini-3.5-flash-lite`, `MODEL_FAST=gemini-3.1-flash-lite`, `WORKERS=1`. `gemini-3.8-flash` trả 503; free-tier hay 429 nên dùng flash-lite và backoff dài hơn trong `kb/llm.py`.

## 0. Đọc repo

1. Cả sáu hệ thống dùng cùng `llm.chat`, model mạnh để sinh câu trả lời và judge, cùng giới hạn output; khác nhau ở ngữ cảnh truy hồi. `llm.usage()` lưu theo thread; `llm.imap()` gộp usage của worker vào bộ đếm của thread gọi qua `_merge`, còn benchmark reset bộ đếm trước và sau mỗi câu để tách chi phí hệ thống khỏi judge.
2. Mỗi trang có `url`, `title`, `section`, `prev`, `next`, `links`, `symbols`, `slug`, `markdown`. `links`/`next` phục vụ agent follow links và cạnh graph; `symbols` tạo node/cạnh API; `prev` mô tả thứ tự điều hướng và hiện chưa được dùng để dựng cạnh.
3. Bộ 25 câu gồm `single_hop`, `multi_hop`, `cross_component`, `conflict`, `aggregation`, `unanswerable`. Giả thuyết ban đầu: flat khó ở `conflict` và `cross_component`. Sau benchmark: flat đạt 100% `cross_component` nhưng chỉ 50% ở `conflict` (q11), khớp một nửa giả thuyết.

## 1. Khám phá corpus

| Section | Số trang |
|---|---:|
| timeline-js | 24 |
| timeline-react | 21 |
| examples | 13 |
| features | 12 |
| installing | 10 |
| basics | 8 |
| best-practices | 7 |
| integrations | 6 |
| about | 5 |
| graph-nexus | 3 |
| site | 1 |

Trang dài nhất: `graph-nexus-timeline-js-api` (41.246 ký tự); ngắn nhất: `examples-teammessages` (105 ký tự). Có 16 trang gần trùng theo Jaccard shingle 5 từ, ngưỡng 0,5, chỉ so giữa section khác nhau. Symbol phổ biến: `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8). Cặp Timeline JS/React lặp thông tin; API và giới hạn nằm rải nhiều trang. q11 có ba trang gold trái nhau về PDF.

## 2. Chunking, BM25, flat RAG

Đo recall top-6 trên 23 câu có gold: `fixed` 92,0% (19/23 đủ mọi gold), `heading` 93,5% (20/23). Khác biệt tập trung ở q11: heading đủ ba trang mâu thuẫn, fixed chỉ hai. Breadcrumb đưa tên trang/heading vào chunk; tokenizer tách `camelCase` và symbol có dấu chấm.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---:|---|---|
| q01 | 1 | search ban đầu → judge `answer` | đủ ngữ cảnh ngay |
| q07 | 2 | search → search (centrality/direction) → `answer` | đủ sau bước bổ sung |
| q25 | 3 | search → search → search → `answer` | đủ sau khi xác nhận không có Svelte |

Trong 25 câu lần chạy này controller không gọi `follow_links`/`open_page`; thiếu thông tin được bù bằng `search` lại. So với flat: trung bình **2,2** lời gọi LLM / câu vs **1,0**; **1919/129** token vào/ra vs **1051/69**; latency **9,66 s** vs **1,78 s**. Accuracy gần bằng flat (94% vs 96%); q07 agentic abstain nhầm (0) trong khi flat được 0,5.

## 4. Compiled wiki

- Dòng CONFLICT PDF trong `data/wiki/export.md`: *"Nexus PDF export needs no dependency" [graph-nexus-features-pdf-export] vs "PDF export requires the PDFKit library" [graph-nexus-integrations-third-party-libraries] … [graph-nexus-about-security]*. Kiểm tra gốc: `pdf-export` ghi “The PDF writer is built into Nexus”; `about-security` và `third-party-libraries` yêu cầu PDFKit. `_lint.md` có thêm 10 CONFLICT khác (a11y Timeline, obfuscation, map deps…).
- Chi phí index wiki: **122** lời gọi, **181629 / 34207** token vào/ra, **563,1 s** LLM (`out/index_costs.json`).

## 5. Knowledge graph

| Loại / quan hệ | Số lượng | Lớp |
|---|---:|---|
| Node Symbol / Page / Option / Feature / … | 266 / 110 / 80 / 51 / … (661 tổng) | det + llm |
| MENTIONS, LINKS_TO, MEMBER_OF, IN_SECTION, NEXT | 434 / 347 / 256 / 110 / 95 | deterministic |
| CONFIGURED_BY, PART_OF, REQUIRES, DEFAULT_IS, … | 128 / 85 / 62 / 44 / … (352 cạnh llm) | llm |
| MENTIONED_IN, RELATED | 492 / 322 | derived |
| **Tổng cạnh** | **2408** | |

- Lọc trên ~367 triple thô trong cache: ontology fail **0,3%**, evidence fail **1,4%**, giữ **98,4%** (352 dòng `out/triples.jsonl`).
- Triple hữu ích: `map mode -[REQUIRES]-> Leaflet` (`about-security`); `aggregateLinks -[CONFIGURED_BY]-> aggregateBy`; `Rendering graphics -[DEFAULT_IS]-> WebGL`.
- Triple sai lọt lưới: `Supplier network -[PART_OF]-> Hierarchy` với evidence chỉ `"Hierarchy"` — chuỗi có trong trang layout nhưng quan hệ PART_OF không đúng nghĩa sản phẩm/ví dụ.

## 6. GraphRAG

- q11 (hub cut-off `HUB_DEGREE=40`): subgraph **167 node / 362 cạnh**; top trang ngữ cảnh gồm đủ ba gold: `…-third-party-libraries`, `…-about-security`, `…-features-pdf-export` (cùng flat heading top-6). Vẫn chỉ 0,5 điểm vì generator chọn một phía PDFKit, không nêu mâu thuẫn.
- Bỏ hub cut-off: **263 node / 619 cạnh**; ngữ cảnh trang không đổi rõ (vẫn cắt `MAX_PAGES=6`). Độ nhiễu đồ thị tăng, không cải thiện q11 trên lần chạy này.

## 7. Benchmark

Generator/judge = `gemini-3.5-flash-lite`. `PRICE_*=0` (free-tier placeholder).

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 40% | 0% | 3.52 | 1.0 | 41 / 79 | 0.0000 | 0 |
| flat | 96% | 93% | 1.78 | 1.0 | 1051 / 69 | 0.0000 | 0 |
| agentic | 94% | 92% | 9.66 | 2.2 | 1919 / 129 | 0.0000 | 0 |
| wiki | 66% | 86% | 3.95 | 1.0 | 1306 / 43 | 0.0000 | 0 |
| graph | 88% | 96% | 4.43 | 1.0 | 2482 / 53 | 0.0000 | 0 |
| hybrid | 84% | 96% | 3.41 | 1.0 | 2492 / 51 | 0.0000 | 0 |

1. **Theo loại câu:** flat/agentic thắng `single_hop`/`multi_hop`/`cross_component` (100%). Wiki là hệ duy nhất được **1,0** ở `conflict` q11 nhờ CONFLICT đã biên dịch; flat/graph/hybrid chỉ 0,5. `aggregation` q07 khó cho mọi hệ (flat 0,5; còn lại 0).
2. **Recall vs accuracy:** graph/hybrid recall 96% nhưng accuracy 88%/84% — q03 graph/hybrid/wiki = 0 trong khi flat = 1 (đủ trang chưa đủ trả lời đúng). q11: recall cao, accuracy 0,5 vì không nêu contradiction.
3. **Hoà vốn (theo token, vì USD = 0):** wiki tốn thêm ~229 token/câu so với flat và index 215836 token → **không bao giờ** hoà vốn nếu mục tiêu là tiết kiệm token. Graph thêm ~1415 token/câu + index 158311 → cũng **không hoà vốn**. Wiki/graph chỉ “đáng tiền” nếu ưu tiên CONFLICT (wiki@q11) hoặc cạnh quan hệ, không phải chi phí hỏi.
4. **Kiểm tra tay 5 câu (flat):** q01 judge 1 đồng ý; q07 judge 0,5 đồng ý (thiếu betweenness); q11 judge 0,5 đồng ý (chọn một phía); q14 judge 1 đồng ý; q24 judge 1 đồng ý. **5/5** khớp tay. Thiên lệch: judge cùng model với generator, dễ đồng thuận wording.

Giới hạn: 25 câu, một lần chạy, free-tier flash-lite, giá token placeholder, rate-limit 429 làm latency tường có lúc cao hơn LLM time thật.

## 8. Khuyến nghị

Với bộ tài liệu SDK kiểu Graph Nexus (BM25 heading đã ~93% recall gold), tôi chọn **flat RAG** làm mặc định: accuracy cao nhất (96%), rẻ và nhanh nhất lúc hỏi, không cần index LLM. Giữ **wiki compile** như lớp kiểm tra mâu thuẫn offline (q11) chứ không thay retrieval chính (wiki chỉ 66%). Graph hữu ích khi cần duyệt quan hệ API/`REQUIRES`, nhưng trên benchmark này chưa bù được chi phí index hay token/câu so với flat.
