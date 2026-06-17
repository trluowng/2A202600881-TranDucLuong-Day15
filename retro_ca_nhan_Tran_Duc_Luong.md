# Retro cá nhân - Trần Đức Lương

**Ngày:** 2026-06-17  
**Bối cảnh:** Day 15 - mở lại artifact thật của hành trình 14 ngày và viết retro cá nhân.

## 0. Những artifact mình đã mở lại

| Mốc | Artifact | Điều mình dùng làm bằng chứng |
|---|---|---|
| D1-D4 | `../Day1/llm-foundation-trluowng-Day1/README.md`, `../Day2/.../01-problem-scan.md`, `../Day2/.../02-deep-dive-report.md`, `../Day4/.../starter_v0/artifacts/REPORT.md` | Từ gọi LLM API, đo token/latency, đóng khung bài toán, đến prompt/tool routing có metric. |
| D5-D6 | `../Day5/.../idea.md`, `../Day5/.../02-group-spec/user-review-evidence.md`, `../Day6/.../spec/thin-spec.md`, `../Day6/.../spec/test-cases-luong.md`, `../Day6/.../spec/flow-core.md` | Từ evidence của user/review thành spec và test path cho symptom triage. |
| D7-D10 | `../Day7/.../report/REPORT.md`, `../Day8/.../group_project/README.md`, `../Day8/.../group_project/evaluation/results.md`, `../Day9/.../Lab-Solution.md` | Embedding, chunking, vector store, RAG chatbot, guardrail, citation, eval và multi-agent. |
| D11-D14 | `../Day11/.../REPORT.md`, `../Day12/.../DEPLOYMENT.md`, `../Day13/.../docs/alerts.md`, `../Day14/.../reflection_Tran_Duc_Luong.md`, `../Day14/.../reports/summary.json` | Defense-in-depth, deploy/readiness, observability, regression release gate, LLM judge và cost. |
| Project cuối | `../AI Project/README.md`, `../AI Project/REPORTS.md`, `../AI Project/REPORTS/model_card.md`, `../AI Project/REPORTS/data_quality_report.json` | Learning Guard AI: pipeline ML, model card, anti-leakage, explainability, FE/backend/API. |

## 1. Mình đã học được gì?

Điều lớn nhất mình học được là một sản phẩm AI chạy được không bắt đầu từ "gọi model nào", mà bắt đầu từ việc đóng khung bài toán, có metric, có ranh giới, có dữ liệu, có cách debug, có cách đo và có cách vận hành.

Cụ thể hơn:

- **LLM API là tầng đầu tiên, không phải sản phẩm.** Day 1 giúp mình hiểu call API, streaming, token, chi phí và latency. Từ đó mình thấy mỗi câu trả lời của model đều có giá vận hành.
- **Problem framing quan trọng hơn ý tưởng lớn.** Day 2 bắt mình viết problem card, actor, workflow, bottleneck, success metric và boundary. Bài "Xanh SM xử lý sự cố sạc pin" có metric rõ: giảm từ 15 phút xuống dưới 3 phút, 98% đúng trạm sạc phù hợp, AI chỉ draft và có HITL.
- **Prompt tốt là prompt có routing, boundary và eval.** Day 4 report cho thấy prompt/tool routing từ v0 accuracy 0.65 lên v3 accuracy 1.00. Cải tiến đến từ missing-info rule, confirmation boundary, cancellation rule và exact argument conventions.
- **Product phải đi qua evidence.** Day 5-6 về symptom triage dạy mình rằng user không chỉ cần "đoán bệnh"; họ cần triage, next action, confidence, disclaimer và correction path.
- **RAG không chỉ là vector search.** Day 7-8 cho thấy chunking, metadata, filtering, rerank, citation và evaluation mới tạo ra hệ thống có thể tin hơn.
- **Safety phải nhiều lớp.** Day 11 defense-in-depth giúp mình hiểu regex, topic filter, output guardrail, judge, audit, monitoring mỗi lớp bắt một kiểu lỗi khác nhau.
- **Deploy và observability là một phần của sản phẩm.** Day 12-13 nói rõ production không chỉ "chạy local": cần Docker, Redis, health/ready, API key, rate limit, log, trace, dashboard, SLO và alert.
- **Evaluation cần thành release gate.** Day 14 giúp mình chuyển "điểm benchmark" thành quyết định release/rollback có điều kiện: quality, retrieval, agreement, cost, latency.
- **Trong project cuối, LLM nên dùng đúng vai.** Learning Guard AI dùng ML/rule để quyết định risk score, Gemini chỉ diễn đạt nguyên nhân và khuyến nghị từ evidence. Đây là một thay đổi tư duy rất quan trọng.

## 2. Điều gì mình còn nhớ rõ nhất?

Mình nhớ rõ nhất khoảnh khắc chuyển từ demo "có vẻ thông minh" sang hệ thống "có thể kiểm tra được".

Ở Day 6, phần red-flag path của symptom triage là ví dụ rõ nhất. Chỉ cần user nói "đau ngực và khó thở", AI không được hỏi tiếp mà phải escalate ngay và hiện "Gọi 115". Test case mình phụ trách yêu cầu red flag pass 6/6 trước khi demo. Lúc đó mình thấy guardrail không còn là câu nói chung chung nữa, mà thành điều kiện pass/fail cụ thể.

Sang Day 14, cảm giác đó lặp lại ở release gate: V2 không được release chỉ vì câu trả lời nghe hay hơn. Nó phải qua avg_score, hit rate, MRR, agreement, latency và cost. Trong `reports/summary.json`, Agent V2 đạt avg_score 4.4232 so với V1 3.8618, pass rate 0.85 so với 0.6667, hit rate 1.0, MRR 0.95, cost giảm 39.08%, và release gate quyết định "Release". Đây là lúc mình thấy evaluation có thể trở thành một công tắc an toàn cho sản phẩm.

## 3. Đã tạo ra artifact nào?

Những artifact đáng kể nhất:

| Nhóm artifact | File / thư mục | Giá trị |
|---|---|---|
| Problem framing | `../Day2/.../01-problem-scan.md`, `../Day2/.../02-deep-dive-report.md` | 5 problem cards, deep dive Xanh SM, metric và HITL boundary. |
| Prompt/tool agent | `../Day4/.../starter_v0/artifacts/system_prompt.md`, `../Day4/.../starter_v0/artifacts/REPORT.md` | Research-agent router có tool rules, action boundary và eval v3 đạt 1.00. |
| Product spec | `../Day6/.../spec/thin-spec.md`, `../Day6/.../spec/evidence-pack.md`, `../Day6/.../spec/flow-core.md` | Spec cho Conversational Symptom Triage Assistant, 4 paths và failure mode. |
| Test pack | `../Day6/.../spec/test-cases-luong.md` | 15 test cases cho happy, low-confidence, red flag, correction; red flag phải 6/6. |
| RAG/data foundation | `../Day7/.../report/REPORT.md` | Sentence chunker, embedding store, metadata filter, 42/42 tests, 5/5 retrieval relevant top-3. |
| RAG chatbot | `../Day8/.../group_project/README.md`, `../Day8/.../group_project/evaluation/results.md` | DrugLaw RAG chatbot có Streamlit, guardrail, citation, logs, golden dataset và A/B eval. |
| Guardrail pipeline | `../Day11/.../REPORT.md` | Defense-in-depth pipeline cho banking assistant: rate limit, input/output guardrail, judge, audit, monitoring. |
| Deployment notes | `../Day12/.../DEPLOYMENT.md` | Production verification cho An Symptom Triage: checker 32/32, API tests 5 passed, Docker/Redis/Nginx healthy local. |
| Observability docs | `../Day13/.../docs/alerts.md`, `../Day13/.../docs/dashboard-spec.md` | Alert rules, runbook, dashboard 6 panels, latency/error/cost/token/quality SLO. |
| Evaluation benchmark | `../Day14/.../reports/summary.json`, `../Day14/.../analysis/cost_optimization.md` | Regression gate, 60-case benchmark, cascade judge giảm 54.1% chi phí judge. |
| Final project | `../AI Project` | Learning Guard AI: data validation, labeling, feature engineering, KMeans, Model A/C, threshold, FE/backend/API, model card. |

## 4. Có "thắng lợi nhỏ" nào?

Có. Nhiều thắng lợi nhỏ nhưng rất đáng nhớ:

- Day 4: sửa prompt và tool schema đến mức base accuracy, tool routing accuracy và argument accuracy đều đạt 1.00.
- Day 6: biến "red flag y tế" thành test suite cụ thể, không để prototype trả lời tùy cảm tính.
- Day 7: 42/42 tests passed; `SentenceChunker` đạt 10/10 retrieval score với 162 chunks, ít hơn fixed-size 212 chunks và recursive 282 chunks.
- Day 8: RAG chatbot có scope guardrail, refusal message, citation, JSONL logs và golden dataset 16 câu.
- Day 11: nhận ra một prompt attack có thể bị nhiều lớp chặn, và mỗi lớp nên có vai trò riêng.
- Day 12: local production verification khá đầy đủ: 32/32 readiness checks, 5 API tests passed, Docker compose có Redis/Nginx/3 replicas healthy.
- Day 14: release gate V2 passed trên 60 case; cascade multi-judge giảm 54.1% chi phí judge mà avg_score không giảm.
- AI Project: Learning Guard có model card rõ ràng: Model C ROC-AUC 0.8821, PR-AUC 0.7478, recall-risk 0.6883; Model A micro-F1 0.5803; dữ liệu được clean từ 81,822 rows xuống 13,011 rows trên 221 sinh viên và 60 môn.

## 5. Mình từng vướng ở đâu?

Mình từng vướng ở những chỗ sau:

- **Hay bắt đầu bằng solution trước khi đóng khung bài toán.** Day 2 sửa lại thói quen này bằng problem card, success metric và operational boundary.
- **Để prompt đoán thay mình.** Day 4 cho thấy nếu user thiếu URL/account/source thì agent phải `clarify`, không được đoán placeholder.
- **RAG dễ bị "đúng mà chưa đủ".** Day 7-8 có lúc top-1 sai hoặc answer ngắn. Lesson là top-k, chunking, metadata và eval phải đi chung.
- **Multi-agent/reporting chưa đồng bộ.** Một số artifact Day 9-Day 10 còn đang ở dạng template/placeholders. Nếu xem đây là project thật, cần commit artifact đã điền đầy đủ trace và decision.
- **Rate limit khi benchmark.** Day 14 reflection ghi pipeline V1+V2 ban đầu bị chậm và khi tăng batch_size lên 15 thì gặp 429; sau đó chốt batch_size=8 cùng retry/backoff.
- **Deployment chưa có public URL cuối cùng.** Day 12 đã có local production verification tốt, nhưng `DEPLOYMENT.md` vẫn để public URL là `PENDING`.
- **Tài liệu có dấu vết conflict.** `Day14/.../analysis/failure_analysis.md` còn marker `<<<<<<< HEAD` và hai bộ số liệu khác nhau. Đây là lỗi quy trình cần sửa trước khi nộp/chia sẻ chính thức.

## 6. Hiểu nhầm nào đã được sửa?

- **Hiểu nhầm 1: LLM là bộ não quyết định.** Sau Learning Guard, mình thấy trong hệ thống có rủi ro cao, LLM nên diễn đạt evidence, không tự quyết định risk score.
- **Hiểu nhầm 2: Guardrail là một regex.** Day 11 sửa lại: safety cần rate limiter, input guardrail, output guardrail, LLM-as-Judge, audit và monitoring.
- **Hiểu nhầm 3: RAGAS/Judge score cao là đủ.** Day 14 sửa lại: release gate cần tách quality, retrieval, agreement, latency và cost; không gom tất cả thành một điểm duy nhất.
- **Hiểu nhầm 4: Chunk càng nhỏ càng tốt.** Day 7 cho thấy recursive tạo 282 chunks nhưng retrieval score thấp hơn sentence chunking trong domain y tế tiếng Việt; cần cân bằng context và cost.
- **Hiểu nhầm 5: Deploy là đưa code lên cloud.** Day 12-Day13 sửa lại: deploy còn là health/readiness, secret, rate limit, Redis, replica, graceful shutdown, log, alert và runbook.
- **Hiểu nhầm 6: Eval chỉ để chấm bài.** Day 14 sửa lại: eval có thể trở thành công cụ regression và release decision.

## 7. Cách làm nào nên giữ?

Mình nên giữ các cách làm sau:

- Bắt đầu mỗi lab/project bằng **Problem - User - Metric - Boundary**.
- Viết spec có **4 paths**: happy, low-confidence, failure/red-team, correction.
- Biến mỗi rủi ro thành **test case có pass/fail**, nhất là red flag, prompt injection, missing info và hallucination.
- Giữ **decision log**: vì sao chọn model, threshold, chunking strategy, retrieval config.
- Dùng **metric tách lớp**: data quality, retrieval, generation, safety, latency, cost.
- Luôn có **fallback**: LLM fail thì rule-based recommendation; API key thiếu thì local fallback; out-of-scope thì refusal.
- Viết **model card** và giới hạn đạo đức sớm, không để đến cuối.
- Trước khi release, chạy **regression gate** trên cùng dataset và cùng judge để so sánh công bằng.
- Dọn tài liệu trước khi nộp: không để placeholder, conflict marker, public URL pending nếu đây là bản final.

## 8. Câu hỏi nào vẫn còn mở?

Những câu hỏi mình vẫn muốn tiếp tục trả lời:

- Learning Guard nên cân bằng recall và precision như thế nào để vừa không bỏ sót sinh viên cần hỗ trợ, vừa không làm giảng viên bị quá tải cảnh báo?
- Model A có những label support rất thấp, ví dụ "Thực tập - Khóa luận - Tốt nghiệp" chỉ có rất ít mẫu. Nên gộp label, bỏ label, hay thu thập thêm dữ liệu?
- Feedback của giảng viên trong FE nên đi vào retraining pipeline như thế nào để không tạo bias hoặc data leakage?
- Cần thêm fairness/privacy check nào cho dữ liệu sinh viên, nhất là khi có trường dân tộc, tôn giáo, ngày sinh và trạng thái?
- Nếu đưa Learning Guard lên production thật, SLO nên là bao nhiêu cho latency, alert accuracy, false alarm rate và chi phí mỗi tháng?
- Gemini recommendation nên được judge/rubric hóa như thế nào để đảm bảo nó không thêm nguyên nhân không có trong evidence?
- Nên chọn cách nào để hợp nhất các artifact bị chuyển hướng giữa symptom triage, DrugLaw RAG và Learning Guard thành một portfolio gọn gàng?

## Kết luận ngắn

Sau 14 ngày, mình thấy mình không chỉ học "dùng AI" mà học cách biến AI thành một hệ thống có ranh giới: có dữ liệu, có metric, có test, có guardrail, có deploy, có observability và có release gate. Bài học quan trọng nhất là: sản phẩm AI đáng tin không phải sản phẩm trả lời hay nhất, mà là sản phẩm biết khi nào nên trả lời, khi nào nên hỏi lại, khi nào nên từ chối, và khi nào không được release.
