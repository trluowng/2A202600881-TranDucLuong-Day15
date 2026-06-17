# PHẦN B - BUỔI CHIỀU: Chọn hướng chuyên sâu

**Họ tên:** Trần Đức Lương &nbsp;&nbsp;&nbsp;&nbsp; **Pathway:** A - Tìm / chuyển việc &nbsp;&nbsp;&nbsp;&nbsp; **Track nghiêng về:** T3 · AI Engineering

---

## B1 · Research thị trường tương lai

> Nguồn tham khảo chính: WEF Future of Jobs 2025, Microsoft Work Trend Index, PwC AI Jobs Barometer, Stanford HAI AI Index, ITviec Vietnam IT Market 2025-2026.

### 1. Nhóm nghề / kỹ năng đang tăng nhanh

| Kỹ năng / nghề | Tín hiệu mình ghi nhận |
|---|---|
| AI / LLM Engineer | Nhiều công ty chuyển từ thử nghiệm chatbot sang build AI feature thật, nên nhu cầu engineer hiểu LLM tăng mạnh. |
| RAG & Knowledge Systems | Gần như mọi bài toán enterprise AI đều cần đưa dữ liệu nội bộ vào câu trả lời, vì vậy RAG vẫn là kỹ năng lõi. |
| Prompt Engineering + Evaluation | Prompt không còn chỉ là "viết câu hỏi hay", mà gắn với test case, benchmark và kiểm soát regression. |
| Agent / Multi-agent Orchestration | Các framework như LangGraph, AutoGen, CrewAI làm nhu cầu thiết kế workflow agent tăng nhanh. |
| AI Reliability / Guardrails | Khi AI vào production, doanh nghiệp cần người biết kiểm thử, phát hiện hallucination, fallback và red-team. |
| LLMOps / MLOps | Nhiều team đã có prototype nhưng thiếu năng lực deploy, monitor, đo cost và duy trì chất lượng lâu dài. |

### 2. Nhóm kỹ năng đang khan

- **Production-grade AI Engineer:** Nhiều người gọi được API, nhưng ít người build được hệ thống có logging, eval, retry, fallback và monitoring.
- **AI Evaluation Engineer:** Biết tạo golden set, judge rubric, regression test, đo faithfulness/relevancy và đọc failure case.
- **Vietnamese-domain AI specialist:** Hiểu dữ liệu tiếng Việt, hành vi người dùng Việt Nam, từ viết tắt, lỗi dấu, và các domain như giáo dục/y tế/pháp lý.
- **AI Security / Red-teaming:** Prompt injection, jailbreak, data leakage và guardrail bypass đang tăng nhanh nhưng nguồn nhân lực còn mỏng.

### 3. Điều bất ngờ

- **Điều 1:** "Biết code" vẫn cần, nhưng không còn đủ khác biệt. Giá trị cao hơn nằm ở khả năng review code AI tạo ra, debug hệ thống và thiết kế kiến trúc an toàn.
- **Điều 2:** Cùng một title Software Engineer, người biết dùng AI để tăng năng suất và biết build AI feature có thể được định giá cao hơn rõ rệt.
- **Điều 3:** Ở Việt Nam, fresher có portfolio AI thật có lợi thế lớn hơn người chỉ có bài tập CRUD thông thường, nhất là nếu project có README, demo và metric.

### 4. Một câu kết luận

> Thị trường tương lai thưởng cho người không chỉ biết dùng AI, mà còn biết biến AI thành hệ thống có thể đo, debug, bảo vệ và vận hành.

---

## B2 · Research role hai chiều

**Role chọn:** AI/LLM Application Engineer  
**Tên gọi gần tương đương:** AI Engineer, LLM Engineer, Conversational AI Developer, AI Backend Engineer chuyên LLM.

**JD tham khảo:** Các mô tả tuyển dụng từ nhóm công ty công nghệ Việt Nam, trung tâm AI và startup AI/automation.

---

### Bên ngoài - Role này đang đòi hỏi gì?

#### 1. Kỹ năng xuất hiện nhiều trong JD

| # | Kỹ năng | Nhận xét |
|---|---|---|
| 1 | Python, API backend, async basics | Gần như là điều kiện nền tảng cho mọi JD AI Engineer. |
| 2 | RAG pipeline: chunking, embedding, retrieval, reranking | Xuất hiện dày vì doanh nghiệp cần AI trả lời từ dữ liệu riêng. |
| 3 | LangChain / LlamaIndex / LangGraph | Không phải lúc nào cũng bắt buộc, nhưng biết các framework này giúp vào việc nhanh hơn. |
| 4 | Prompt design và tool calling | JD thường yêu cầu biết thiết kế system prompt, schema tool và xử lý multi-turn. |
| 5 | Vector database: Chroma, Pinecone, Weaviate, pgvector | Cần cho RAG, semantic search và knowledge assistant. |
| 6 | Evaluation, guardrails, logging | Đang tăng vì công ty bắt đầu hỏi "AI sai thì biết bằng cách nào?". |

#### 2. Seniority và kỳ vọng portfolio

- **Fresher / Junior:** Không nhất thiết cần kinh nghiệm công ty, nhưng cần 1-2 project end-to-end có thể chạy được và giải thích được.
- **Portfolio nên có:** Một RAG app có citation, một agent có tool calling, một eval report có số đo, và README chỉ rõ cách chạy.
- **Điểm nhiều người bỏ qua:** Nhà tuyển dụng không chỉ hỏi "model trả lời được không", mà hỏi "khi model sai, hệ thống phát hiện và phục hồi thế nào".

---

### Bên trong - Đối chiếu với chính mình

#### 1. Kỹ năng đã chạm trong Phase 1

| Kỹ năng JD đòi | Mình đã chạm chưa? | Artifact / trải nghiệm |
|---|---|---|
| Python + API/LLM SDK | Có | Các lab gọi OpenAI/Gemini/Anthropic, xử lý token và streaming. |
| Agent + tool calling | Có | D3 ReAct agent, D4 research-agent router và tool schema. |
| RAG pipeline | Có | D7-D8 chunking, embedding store, retrieval, citation. |
| Multi-agent workflow | Có mức cơ bản | D9 supervisor-worker, routing và worker separation. |
| Evaluation | Có nhưng cần đào sâu | D7 retrieval score, D8 eval heuristic, D14 regression gate. |
| Guardrails / safety | Có | D11 defense-in-depth, Day 6 red-flag path, Day 4 confirmation boundary. |
| Observability / deployment | Có nền tảng | D12 deployment checklist, D13 alert/dashboard spec. |

#### 2. Kỹ năng cần đào sâu tiếp

- **LLM Evaluation chuyên nghiệp:** RAGAS/DeepEval/LangSmith, judge calibration, golden set và release gate.
- **Production reliability:** retry/backoff, graceful fallback, cost guard, rate limit, health check.
- **Advanced retrieval:** hybrid search, reranking, metadata filtering, semantic chunking.
- **Fine-tuning / alignment:** LoRA, QLoRA, DPO ở mức cơ bản để hiểu khi nào cần fine-tune thay vì chỉ prompt/RAG.

#### 3. Kỹ năng còn thiếu rõ

- GraphRAG và knowledge graph.
- MCP ở mức production, không chỉ concept.
- CI/CD riêng cho AI system: eval chạy trong pipeline, chặn release khi regression.
- Thiết kế feedback loop để dữ liệu người dùng quay lại cải thiện model an toàn.

#### 4. Phần công việc cho mình năng lượng

- **Có năng lượng:** Debug agent, thiết kế tool schema, tìm vì sao retrieval sai, đọc trace, sửa prompt dựa trên test case.
- **Ít năng lượng hơn:** Phần business pitch quá dài hoặc stakeholder communication thuần túy, nếu không có dữ liệu/kỹ thuật đi kèm.

### Một câu kết

> Role AI/LLM Application Engineer hợp với T3 vì nó nằm đúng giao điểm giữa backend, RAG, agent, evaluation và reliability - những phần mình đã chạm và muốn đào sâu tiếp.

---

## B3 · Track Decision Memo

```text
TRACK DECISION MEMO - Day 15
Họ tên: Trần Đức Lương
Pathway: A - Tìm / chuyển việc
```

---

### 1. Định hướng role hướng tới

| Job / role | Kỹ năng cần chuẩn bị |
|---|---|
| AI/LLM Application Engineer | Python, RAG, LangChain/LangGraph, prompt design, vector DB, eval. |
| AI Agent Developer | ReAct, multi-agent orchestration, tool calling, memory, MCP, guardrails. |
| AI Backend Engineer | API design, async service, deployment, LLMOps, logging, monitoring, CI/CD. |

---

### 2. Đối chiếu bản thân từ Phase 1

**Những việc mình đã làm được:**

- Gọi LLM API, hiểu streaming, token/cost và basic latency.
- Build ReAct agent và thiết kế tool calling.
- Làm RAG pipeline từ chunking, embedding, retrieval đến generation có citation.
- Thử supervisor-worker pattern trong multi-agent.
- Viết guardrail, test failure path, refusal, confirmation boundary.
- Chạm vào evaluation, release gate, deployment và observability ở các lab sau.

**Loại công việc mình muốn làm tiếp:**

> Mình muốn tiếp tục làm phần agent/RAG có đo lường: vừa build được, vừa biết khi nào nó sai, sai ở retrieval hay generation, và sửa bằng evidence thay vì cảm giác.

---

### 3. Kỹ năng mình định phát triển tới

**Ba kỹ năng ưu tiên:**

1. **LLM/RAG Evaluation:** golden set, RAGAS/DeepEval, LLM-as-Judge, regression gate.
2. **Production Agent Reliability:** fallback, retry, rate limit, guardrails, logging, monitoring.
3. **Advanced RAG / Agent Workflow:** hybrid retrieval, rerank, LangGraph flow phức tạp hơn, MCP.

**Gap lớn nhất và artifact sẽ build:**

> Gap lớn nhất của mình là biến một demo AI thành hệ thống có đo lường ổn định. Artifact tiếp theo nên là một RAG/agent project có `eval/`, golden dataset, báo cáo failure analysis, và release gate đơn giản để chứng minh chất lượng qua số liệu.

---

### 4. Quyết định track

**Track chọn:** T3 · AI Engineering

**Lý do chọn:**

> Trong Phase 1, phần mình thấy cuốn nhất là D3-D4 về agent/tool calling và D7-D9 về RAG/multi-agent. Những phần này đều là lõi của T3. Ngoài ra, thị trường đang cần người không chỉ gọi API mà còn biết build hệ thống AI có eval, guardrail và vận hành được. Đây là hướng vừa hợp năng lượng cá nhân, vừa có lợi thế portfolio.

**Track đã cân nhắc nhưng chưa chọn:**

> **T1 · AI Product** cũng hấp dẫn vì cần người hiểu cả user lẫn AI. Tuy nhiên, hiện tại nền tảng kỹ thuật của mình đang là điểm có thể phát triển nhanh hơn. Mình chọn đi sâu T3 trước; khi đã có kinh nghiệm build hệ thống thật, pivot sang Product sau sẽ có nền tốt hơn.

**Dấu hiệu khiến mình xem lại lựa chọn:**

> Nếu sau một thời gian học sâu T3, mình nhận ra mình thích đặt câu hỏi về user/problem/market hơn là debug retrieval, trace và system behavior, thì mình sẽ cân nhắc chuyển dần sang T1.

---

### 5. Định hướng và chuẩn bị

**Việc sẽ làm tiếp:**

- Hoàn thiện một RAG/agent project có evaluation layer rõ ràng.
- Chuẩn hóa GitHub portfolio: README, demo flow, metric, failure cases, cách chạy.
- Đọc sâu hơn LangGraph, RAG evaluation và production reliability.
- Ghi lại decision log cho mỗi project: chọn chunking, retrieval, threshold, guardrail vì sao.

**Câu hỏi còn mở:**

- Nên ưu tiên production reliability hay fine-tuning trước nếu thời gian/GPU hạn chế?
- Làm thế nào để portfolio T3 không chỉ "nhiều project", mà thể hiện được khả năng debug và đo chất lượng?
- Multi-agent production-grade khác gì so với lab D9, và cần artifact nào để chứng minh mình hiểu phần đó?
