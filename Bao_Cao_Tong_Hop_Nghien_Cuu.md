# Báo Cáo Tổng Hợp Nghiên Cứu: Đánh Giá Độ Tin Cậy Của Kiểm Thử API Sinh Bởi AI Trong Kỷ Nguyên Ứng Dụng Đám Mây

> **Mục tiêu tài liệu:** Tổng hợp có hệ thống toàn bộ **6 bài báo khoa học** trong thư mục [`md/`](./md/), đồng thời đặt nền tảng ngữ cảnh về **Ứng dụng Đám mây (Cloud Applications)** và thiết lập cầu nối trực tiếp giữa hai nhánh nghiên cứu cốt lõi — *(1) Prompt Engineering & Đánh giá độ tin cậy sinh test bằng AI* và *(2) Tự động hóa kiểm thử REST API bằng LLM* — hướng tới đề tài khóa luận tốt nghiệp: **Evaluating the Reliability of AI-Generated API Tests**.

---

## Mở Đầu: Bản Đồ Tổng Quan 6 Bài Báo Trong Dự Án

Trước khi đi sâu vào từng nghiên cứu, bảng dưới đây cung cấp bức tranh toàn cảnh về 6 tài liệu hiện có trong thư mục `md/`, được phân chia thành **2 nhóm chủ đề** bổ trợ chặt chẽ cho nhau:

| STT | File nguồn | Tiêu đề bài báo | Tác giả / Năm / Nơi công bố | Nhóm chủ đề | Trọng tâm đóng góp |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | [`llm_prompt.md`](./md/llm_prompt.md) | *LLMs and Prompting for Unit Test Generation: A Large-Scale Evaluation* | Ouédraogo et al. (2024, ASE '24 — 2 trang) | **Chủ đề 1:** Prompting & Độ tin cậy AI Test | Bản công bố hội nghị ngắn giới thiệu thí nghiệm 216.300 tests trên 690 lớp Java (4 LLMs $\times$ 5 prompts vs. EvoSuite). |
| 2 | [`Prompt_Engineering.md`](./md/Prompt_Engineering.md) | *Prompt Engineering in LLMs for Automated Unit Test Generation: A Large-Scale Study* | Ouédraogo et al. (arXiv:2407.00225v4, Mar 2026 — 55 trang) | **Chủ đề 1:** Prompting & Độ tin cậy AI Test | Bản mở rộng đầy đủ của bài số 1: phân rã 7 câu hỏi nghiên cứu (RQ0–RQ6), 26 phát hiện thực nghiệm, phân loại 22 lỗi biên dịch do ảo giác và 20 loại test smells. |
| 3 | [`does_prompt_engineering.md`](./md/does_prompt_engineering.md) | *Does Prompt Engineering Really Impact LLM-Generated Unit Tests? An Empirical Study Based on Mutation Testing* | Cabral, Morais, & Pinto (SBES 2026 — 12 trang) | **Chủ đề 1:** Prompting & Khả năng bắt lỗi | Dùng **Mutation Testing** (189 mutants qua PIT) kiểm chứng 1.200 bộ test đơn lượt; phát hiện prompt ít tác động lên trung vị nhưng giúp giảm rủi ro đuôi và bóc tách 3 điểm mù bắt lỗi. |
| 4 | [`trustworthiness.md`](./md/trustworthiness.md) | *A Formal Trustworthiness Construct for Large Language Model-Based Test Generation: A Multidimensional Index Empirically Evaluated Through a Multi-Agent Study* | Slotkienė & Makaris (MDPI *Electronics* 2026 — 24 trang) | **Chủ đề 1:** Khung đo lường Độ tin cậy | Đề xuất chỉ số đa chiều **T-UTG** (5 chiều dựa trên ISO/IEC 25010 & Dependability) đánh giá 450 bộ test C# qua hệ thống 5 tác tử (multi-agent) so với test của con người. |
| 5 | [`RestIFAI.md`](./md/RestIFAI.md) | *RESTifAI: LLM-Based Workflow for Reusable REST API Testing* | Kogler, Ehrhart, Dornauer, & Enoiu (ICSE 2026 Demo / arXiv:2512.08706v1 — 4 trang) | **Chủ đề 2:** Kiểm thử REST API bằng LLM | Kiến trúc workflow sinh test **tái sử dụng cho CI/CD** (Postman) theo hướng *Happy Path (2xx)* $\rightarrow$ *Negative Cases (4xx)*, kiểm chứng cả quy tắc nghiệp vụ ngoài OpenAPI. |
| 6 | [`RestAPITesting.md`](./md/RestAPITesting.md) | *REST API Testing with Verified LLM-Inferred Dependencies and Response-Driven Refinement* | Tu Nguyen, Thanh Nguyen, Huy Nguyen, Viet Nguyen, Tien N. Nguyen, & Vu Nguyen (**APIPILOT**, arXiv:2608.17546v2, Aug 2026 — 12 trang) | **Chủ đề 2:** Kiểm thử REST API bằng LLM | Coi suy luận LLM chỉ là giả thuyết; **kiểm chứng phụ thuộc bằng thực thi thật**, xây dựng đồ thị luồng tất định top-$k$ và tinh chỉnh 3 tầng trên 16 REST API thực tế. |

Sơ đồ dưới đây minh họa cách **bối cảnh Ứng dụng Đám mây** kết nối **Chủ đề 1** (cung cấp phương pháp luận đo độ tin cậy & đánh giá chất lượng test) với **Chủ đề 2** (cung cấp kiến trúc & thách thức đặc thù của REST API) để hình thành khung nghiên cứu của khóa luận:

```mermaid
flowchart TD
    Cloud["Bối cảnh: Ứng dụng Đám mây (Cloud Applications & Microservices)"] --> Need["Nhu cầu: Kiểm thử REST API tự động, tin cậy, chạy được trong CI/CD"]
    T1["Chủ đề 1: Prompting, Mutation Testing & Chỉ số Trustworthiness (T-UTG)"] --> Bridge["Hội tụ: Khung Đánh giá Độ tin cậy AI-Generated API Tests"]
    T2["Chủ đề 2: Kiểm thử REST API bằng LLM (RESTifAI & APIPILOT)"] --> Bridge
    Need --> Bridge
    Bridge --> Goal["Đầu ra Khóa luận: Thước đo đa chiều + Phát hiện ảo giác/Oracle yếu + Thống kê lặp lại"]
```

---

## Phần 1: Tổng Quan Về Ứng Dụng Đám Mây (Cloud Applications) & Vai Trò Của Kiểm Thử API

### 1.1. Ngữ cảnh: Sự chuyển dịch kiến trúc và "mạch máu" REST API
Trong thập kỷ qua, phần mềm hiện đại đã dịch chuyển mạnh mẽ từ mô hình **nguyên khối (Monolithic)** — nơi mọi chức năng nằm chung trong một khối mã nguồn và giao tiếp qua lời gọi hàm nội bộ — sang kiến trúc **Ứng dụng Đám mây (Cloud Applications)** và **Vi dịch vụ (Microservices)**. Một ứng dụng đám mây điển hình không chạy trên một máy đơn lẻ, mà được cấu thành từ hàng chục đến hàng trăm dịch vụ nhỏ độc lập (quản lý người dùng, thanh toán, tồn kho, thông báo...), triển khai phân tán trên hạ tầng đám mây và tích hợp thêm các dịch vụ bên thứ ba.

Để các dịch vụ tách rời này phối hợp được với nhau, **REST API (Representational State Transfer Application Programming Interface)** đóng vai trò như "mạch máu giao tiếp" thông qua giao thức HTTP (`GET`, `POST`, `PUT`, `DELETE`). Nhằm chuẩn hóa cách mô tả API, các đội ngũ phát triển thường sử dụng **OpenAPI Specification (OAS)** (trước đây gọi là Swagger) — một bản "hợp đồng kỹ thuật" bằng YAML/JSON quy định đường dẫn endpoint, tham số đầu vào, kiểu dữ liệu, cấu trúc thân yêu cầu (request body) và các mã phản hồi kỳ vọng (`2xx` thành công, `4xx` lỗi phía client, `5xx` lỗi sập server).

Tuy nhiên, như nghiên cứu [`RestIFAI.md`](./md/RestIFAI.md) và [`RestAPITesting.md`](./md/RestAPITesting.md) chỉ ra, **có bản hợp đồng OpenAPI không đồng nghĩa với việc API hoạt động đúng**. Trong môi trường đám mây, các dịch vụ được cập nhật liên tục thông qua quy trình **CI/CD (Continuous Integration / Continuous Deployment — Tích hợp và Triển khai liên tục)**. Một thay đổi ngầm ở mã nguồn hoặc cấu hình hạ tầng của một dịch vụ có thể âm thầm phá vỡ hành vi của dịch vụ khác.

### 1.2. Kiến trúc Cloud Application và các điểm phát sinh rủi ro API

```mermaid
flowchart LR
    Client["Client / Web / Mobile"] --> GW["API Gateway & Auth (API Key / RBAC)"]
    GW --> S1["Service A (Ví dụ: Projects / Orders)"]
    GW --> S2["Service B (Ví dụ: Commits / Inventory)"]
    S1 -->|"REST API + JSON Payload"| S2
    S1 --> DB1["Database & State"]
    S2 --> DB2["Database & External Cloud APIs"]
```

Từ góc độ kiểm thử phần mềm, kiến trúc Cloud Application tạo ra **5 thách thức đặc thù** mà kiểm thử hàm đơn lẻ (Unit Test) truyền thống không gặp phải:

1. **Phụ thuộc có trạng thái đa tầng (Stateful Multi-Level Dependencies):** Một lời gọi API hiếm khi đứng một mình. Để kiểm thử `GET /projects/{id}/repository/commits/{sha}` trong GitLab (ví dụ từ [`RestAPITesting.md`](./md/RestAPITesting.md)), hệ thống phải gọi theo chuỗi **producer–consumer (sinh–tiêu thụ)**: lấy danh sách dự án để có `id` $\rightarrow$ lấy danh sách commit để có `sha` $\rightarrow$ truy vấn chi tiết commit. Chỉ cần sai thứ tự hoặc ghép nhầm `sha` của dự án này với `id` của dự án khác, yêu cầu sẽ thất bại.
2. **Sai lệch đặc tả – thực thi (Specification–Execution Drift):** Tài liệu OpenAPI thường mô tả cấu trúc cú pháp (kiểu chuỗi, số nguyên, giới hạn độ dài), nhưng lại **bỏ sót các quy tắc nghiệp vụ ngầm** (ví dụ: ngày kết thúc `valid_until_date` phải sau ngày bắt đầu `valid_from_date`) hoặc bị lỗi thời so với code đang chạy trên cloud.
3. **Tính bất định và phụ thuộc môi trường (Statefulness & Flakiness):** Kết quả một API test phụ thuộc vào trạng thái cơ sở dữ liệu hiện có, dữ liệu khởi tạo sẵn (như `company_id` cố định), khóa xác thực (Authentication/Authorization) và độ trễ mạng. Nếu không reset trạng thái DB trước mỗi lượt test, bộ test dễ trở nên **chập chờn (flaky)**.
4. **Hạn chế của công cụ truyền thống (Fuzzers vs. Nghiệp vụ):** Các công cụ kiểm thử tự động cổ điển như EvoMaster hay các bộ fuzzer thường tạo dữ liệu đột biến ngẫu nhiên để săn mã lỗi sập server **`500` (`5xx`)**. Chúng rất giỏi tìm lỗi crash, nhưng gần như "mù" trước lỗi logic nghiệp vụ — chẳng hạn khi API nhận dữ liệu sai mà vẫn trả về **`200 OK`** thay vì **`400 Bad Request`** (lỗi thực tế được ghi nhận trong [`RestIFAI.md`](./md/RestIFAI.md)).
5. **Yêu cầu tái sử dụng trong CI/CD:** Hàng trăm nghìn request ngẫu nhiên từ fuzzer không thể đưa vào pipeline CI/CD để chạy kiểm thử hồi quy (regression testing) mỗi lần có bản cập nhật mới trên cloud.

### 1.3. Insight cốt lõi: Cầu nối tới Độ tin cậy của AI-Generated API Tests
Sự bùng nổ của **Mô hình Ngôn ngữ Lớn (LLMs)** mở ra kỳ vọng dùng AI đọc tài liệu OpenAPI để tự động sinh ra các bộ kiểm thử API thông minh, hiểu ngữ nghĩa nghiệp vụ và tái sử dụng được. Nhưng chính đặc thù khắc nghiệt của Cloud Applications lại phóng đại mọi điểm yếu của AI: nếu AI bị **ảo giác** tên trường, đoán sai chuỗi gọi có trạng thái, hoặc sinh ra các bài test chỉ kiểm tra qua loa `status == 200` (oracle yếu), thì bộ test đó sẽ tạo ra **cảm giác an toàn giả tạo** và tốn kém chi phí sửa lỗi cho kỹ sư. Do đó, bài toán trọng tâm không chỉ là *"AI có sinh được API test không"*, mà là **"Làm thế nào để đánh giá một cách khoa học độ tin cậy của các API test do AI sinh ra?"**.

---

## Phần 2: Từ Điển Ngữ Cảnh — Các Khái Niệm Cốt Lõi Trước Khi Đọc 6 Bài Báo

Để tránh tình trạng choáng ngợp trước mật độ thuật ngữ dày đặc trong 6 bài báo, phần này giải thích ngắn gọn và trực quan 4 nhóm khái niệm nền tảng trước khi đi vào số liệu thực nghiệm.

### 2.1. Nhóm kỹ thuật Prompt Engineering (Kỹ thuật thiết kế câu lệnh cho LLM)
- **Zero-Shot Learning (ZSL):** Giao thẳng đề bài (ví dụ: mã nguồn lớp hoặc file OpenAPI) và yêu cầu AI viết test ngay, không kèm ví dụ mẫu hay hướng dẫn từng bước.
- **One-Shot / Few-Shot Learning (OSL / FSL):** Đưa kèm 1 hoặc vài ví dụ mẫu (cặp input–output chuẩn) vào câu lệnh để AI bắt chước định dạng và phong cách.
- **Chain-of-Thought (CoT — Chuỗi suy nghĩ):** Yêu cầu AI suy luận tuần tự từng bước trước khi viết code cuối cùng (ví dụ: bước 1 liệt kê hàm $\rightarrow$ bước 2 viết test cơ bản $\rightarrow$ bước 3 tìm trường hợp biên $\rightarrow$ bước 4 ghép thành file test).
- **Tree-of-Thoughts (ToT — Cây suy nghĩ):** Mô phỏng nhiều "chuyên gia ảo" (ví dụ 3 chuyên gia kiểm thử) cùng đề xuất phương án độc lập, đối chiếu và loại bỏ phương án sai trước khi chốt kết quả cuối.
- **Guided Tree-of-Thoughts (GToT):** Kết hợp **CoT + ToT** — ép nhóm chuyên gia ảo phải tuân theo một danh sách kiểm tra tuần tự chặt chẽ.
- **Self-Consistency (SC) & Template-Based (TB) & Combined (Comb):** *SC* cho AI tự sinh nhiều luồng suy luận rồi chọn phương án nhất quán nhất; *TB* ép AI điền đúng khung mẫu chuẩn (như *Arrange–Act–Assert*); *Comb* kết hợp cả ví dụ mẫu, suy luận, đa ứng viên và khung mẫu.
- **Program of Thoughts (PoT) & Chain of Code (CoC):** Xuất hiện trong [`does_prompt_engineering.md`](./md/does_prompt_engineering.md), tích hợp lý thuyết **luồng dữ liệu (data-flow: `def-use`, `p-use`, `c-use`)**. *PoT* buộc AI xuất ra một bản kế hoạch kiểm thử dạng **JSON** trước khi viết code; *CoC* buộc AI mô phỏng từng bước biến đổi trạng thái dữ liệu (`DS1 → DS2 → DS3`) như đang chạy thử chương trình trong đầu.

### 2.2. Nhóm thước đo khả năng thực thi, độ phủ và khả năng bắt lỗi
- **Phễu thực thi (Execution Funnel):** Một bài test do AI sinh ra phải vượt qua nhiều cửa ải mới dùng được:
  - **MSR (Match Success Rate):** Tỷ lệ đầu ra thô có chứa đoạn mã khớp định dạng yêu cầu (ví dụ nằm trong thẻ đánh dấu).
  - **CSR (Code Extraction Success Rate):** Tỷ lệ trích xuất được thành một file mã nguồn sạch (đủ ngoặc đóng mở, không dính rác Markdown/HTML).
  - **Compilability / TSER (Test Suite Eligibility Rate):** Tỷ lệ bộ test vừa biên dịch thành công vừa chạy được không bị gãy giữa chừng.
- **Độ bao phủ (Code Coverage vs. Operation Coverage):**
  - *White-box Coverage (Hộp trắng, đo bằng JaCoCo):* Đo % số dòng (**LC**), nhánh rẽ (**BC**), phương thức (**MC**) trong mã nguồn server được thực thi.
  - *Black-box API Coverage:* Đo **Operation Coverage (OC)** (% số endpoint gọi được thành công ít nhất một lần mã `2xx`), **2xx Coverage** và **4xx Coverage**.
- **Mutation Testing & Mutation Score (Kiểm thử đột biến):** Đây là thước đo "sức mạnh bắt lỗi thật" quan trọng nhất ở Chủ đề 1. Hãy hình dung bạn cố tình tạo ra hàng loạt lỗi giả trong mã nguồn gốc — gọi là các **mutant (bản đột biến)** — ví dụ sửa `<` thành `<=` hoặc sửa `*` thành `/`. Sau đó bạn chạy bộ test của AI trên từng bản đột biến đó: nếu bộ test phát hiện ra sai khác và báo FAIL, mutant bị **"giết" (killed)**; nếu bộ test vẫn báo PASS như bình thường, mutant **"sống sót" (survived)**. Tỷ lệ % mutant bị giết gọi là **Mutation Score (MS)** — thước đo trực tiếp xem bộ test có thực sự sắc bén hay chỉ chạy cho có.
- **Test Oracle & Bẫy Tautological Oracle:** *Test Oracle* là "đáp án chuẩn" (lệnh `assert`) dùng để phán định kết quả chạy là Đúng hay Sai. Một bẫy cực kỳ nguy hiểm ở AI là **Tautological Oracle (Oracle tự tham chiếu)**: AI lười tính đáp án độc lập mà lấy chính hàm đang cần test (hoặc lặp lại y hệt công thức của hàm đó) để tính ra giá trị kỳ vọng. Kết quả là test luôn PASS, kể cả khi hàm gốc bị sửa sai logic!

### 2.3. Nhóm lỗi đặc trưng của AI: Ảo giác & Test Smells
- **Ảo giác mã nguồn / API (Hallucinations):** AI tự bịa ra tên hàm, tên lớp, gói thư viện hoặc tên trường API không hề tồn tại. Trong Java, điều này bộc lộ rõ qua các lỗi biên dịch như `CFS` (*Cannot Find Symbol* — không tìm thấy ký hiệu), `PDNE` (*Package Does Not Exist*), `PAI` (*Private Access Issue* — gọi nhầm thành phần private). Trong REST API, ảo giác biểu hiện thành sai endpoint, sai tên tham số JSON, hoặc ghép nhầm ID.
- **Test Smells ("Mùi" mã nguồn xấu trong test):** Những thói quen viết code làm bộ test khó đọc, khó bảo trì hoặc vô dụng:
  - *Magic Number Test (MNT):* Dùng số trần không giải thích ý nghĩa.
  - *Assertion Roulette (AR):* Nhồi nhiều lệnh `assert` liên tiếp không có thông báo lỗi, khi hỏng không biết dòng nào sai.
  - *Empty Test (EM) / Unknown Test (UT):* Thân hàm test rỗng hoặc chạy lệnh nhưng **không có bất kỳ câu lệnh `assert` kiểm tra nào** (nhưng vẫn báo PASS!).

### 2.4. Độ tin cậy (Reliability) vs. Tính đáng tin cậy đa chiều (Trustworthiness)
Dựa trên lý thuyết **Dependability** (*"accepted dependence"* — sự phụ thuộc có thể chấp nhận được một cách chính đáng) và chuẩn chất lượng phần mềm **ISO/IEC 25010:2023**, một bộ test đáng tin cậy không thể chỉ nhìn vào một con số như Coverage. Nó đòi hỏi sự cân bằng đồng thời giữa: **tính ổn định khi chạy (Reliability)**, **khả năng chống ảo giác (Hallucination Resistance)**, **dễ bảo trì (Maintainability)**, **độ đầy đủ chức năng (Functional Completeness)** và **tính tương đồng chuẩn mực với kỹ sư (Human Alignment)**.

---

## Phần 3: Chủ Đề 1 — Prompt Engineering, Khả Năng Bắt Lỗi & Đo Lường Độ Tin Cậy Của Test Sinh Bởi AI

> **Ngữ cảnh chung của Chủ đề 1:** Trước khi đánh giá độ tin cậy của AI trên các hệ thống API phức tạp, cộng đồng nghiên cứu kỹ nghệ phần mềm đã tiến hành các thực nghiệm quy mô lớn trên **Unit Test** — nơi dễ kiểm soát mã nguồn, đo độ phủ trắng và chạy kiểm thử đột biến nhất. Bốn bài báo thuộc nhóm này mang lại nền tảng phương pháp luận chặt chẽ và những cảnh báo thực nghiệm mang tính "giải ảo" về khả năng thực sự của LLM.

### 3.1. Nghiên cứu quy mô lớn về LLM & Prompting ([`llm_prompt.md`](./md/llm_prompt.md) & [`Prompt_Engineering.md`](./md/Prompt_Engineering.md))

#### Ngữ cảnh & Bài toán đặt ra
Nhiều nghiên cứu trước đây báo cáo tỷ lệ biên dịch thành công của test sinh bởi LLM rất cao (50–70%+). Tuy nhiên, Ouédraogo và cộng sự chỉ ra một sự thật bị che khuất: các nghiên cứu đó thường chỉ yêu cầu AI viết test cho từng hàm riêng lẻ, hoặc âm thầm **tiêm sẵn lệnh `import`** và **chạy công cụ tự sửa lỗi** trước khi chấm điểm. Nhóm tác giả đặt ra câu hỏi: *Nếu đưa toàn bộ mã nguồn một lớp Java cho LLM và **không can thiệp sửa ngầm**, liệu các kỹ thuật Prompt Engineering có giúp LLM sinh ra bộ test sạch, biên dịch được, dễ đọc và phủ mã tốt hơn công cụ tìm kiếm truyền thống EvoSuite hay không?*

#### Thiết kế thực nghiệm
- **Quy mô:** **216.300 bộ test** sinh ra cho **690 lớp Java** từ 3 tập dữ liệu:
  - *SF110* (182 lớp từ 74 dự án) và *Defects4J* (477 lớp từ 16 dự án lỗi thực tế).
  - *Custom Mini Dataset — CMD* (31 lớp từ 2 dự án mới sau tháng 5/2023 là **OceanBase ODC** và **Conductor OSS**) để chống **rò rỉ dữ liệu huấn luyện (data leakage)** — tránh trường hợp LLM "học thuộc lòng" bộ test cũ trên GitHub.
- **Mô hình & Chiến lược:** 4 LLM (`GPT-3.5-turbo`, `GPT-4`, `Mistral 7B`, `Mixtral 8x7B`; giới hạn đầu vào 4.096 token; `temperature = 0.7`; lặp **30 lần** mỗi cặp lớp–prompt) $\times$ 5 kỹ thuật prompt (**ZSL, FSL, CoT, ToT, GToT**), đối chiếu với **EvoSuite** (thuật toán DynaMOSA). *(Lưu ý: GPT-4 và Mixtral 8x7B chỉ chạy trên CMD do giới hạn ngân sách).*
- **Đánh giá qua 7 câu hỏi nghiên cứu (RQ0–RQ6):** Tách bạch rành mạch từ khả năng trích xuất mã (MSR/CSR), cú pháp & biên dịch, chất lượng tĩnh (Checkstyle, PMD, SpotBugs), độ dễ đọc (mô hình Scalabrino), độ phủ (JaCoCo) đến test smells (TsDetect).

#### Kết quả chính & Số liệu nổi bật
1. **Cú rơi tự do qua phễu thực thi (RQ0–RQ2):**
   - Trong 216.300 đầu ra thô, **88,13%** (190.619 file) trích xuất được mã test; **89,81%** số file trích xuất đúng cú pháp Java.
   - Nhưng khi đưa vào trình biên dịch thật (không tiêm import, không sửa tay), **chỉ 7,2% tổng số bộ test sinh ra** (tương đương **12%** số file đúng cú pháp) biên dịch thành công! Trong khi đó, **EvoSuite** biên dịch thành công **100%** trên SF110 và **98,1%** trên Defects4J.
2. **Ảo giác thống trị lỗi biên dịch (22 loại lỗi):**
   - Lỗi phổ biến nhất là **`CFS` (Cannot Find Symbol)** — AI tự bịa tên hàm/biến/lớp — chiếm tới **86,48%** lỗi biên dịch của GPT-3.5 trên CMD, **84,21%** trên Defects4J, **76,99%** ở GPT-4 CMD và **67,91%–82,0%** ở Mistral/Mixtral. Tiếp theo là **`PDNE` (Package Does Not Exist)** lên tới **23,13%** (Mistral CMD) và **`PAI` (Private Access Issue)** tới **11,67%**.
   - Các prompt suy luận (`CoT`, `GToT`) giúp giảm lỗi truy cập private (`PAI`) và sai tham số constructor (`CAM`), nhưng **bất lực trong việc xóa bỏ ảo giác `CFS`**.
3. **Đánh đổi giữa các chiến lược Prompt:**
   - **GToT** (kết hợp mới do tác giả đề xuất) đứng đầu về tuân thủ định dạng (MSR), tỷ lệ biên dịch (đạt 9,67% chuẩn hóa trên SF110 với GPT-3.5), độ dễ đọc (**84,75%** trên D4J+SF110 so với **50,77%** của EvoSuite — LLM dễ đọc hơn EvoSuite **21–40%**), ổn định độ phức tạp (100% độ phức tạp nhận thức thấp theo PMD) và giảm mạnh *Assertion Roulette* (còn 13,98% ở GPT-4 CMD).
   - **Nghịch lý ẩn của GToT & CoT:** Tuy cấu trúc rất đẹp và giảm AR, cả CoT và GToT lại làm bùng phát **Empty Tests** (tới **78,80%** ở GPT-3.5+CoT CMD; **58,90%** ở GToT CMD) và **Unknown Tests** (tới **89,20%** — test không có lệnh assert), đồng thời GToT tạo ra nhiều cảnh báo *Scary* (825) và *Troubling* (825) nhất trên SpotBugs.
   - **FSL (Few-Shot)** tuân thủ chuẩn viết code Checkstyle tốt nhất, nhưng lại **kém nhất** về trích xuất mã, tỷ lệ biên dịch, làm tăng *Assertion Roulette* (tới 79,35%) và sinh nhiều lỗi nghiêm trọng nhất (*Scariest*: 410 cảnh báo trên SF110).
4. **Độ phủ mã & Dấu hiệu học thuộc (RQ5):**
   - EvoSuite thắng áp đảo về độ phủ (trung vị D4J+SF110: **94,34%** dòng, **100%** phương thức). Phương án LLM tốt nhất là **GPT-3.5 + CoT** đạt trung vị **75,47%** dòng.
   - Dữ liệu lộ rõ dấu hiệu rò rỉ dữ liệu trên benchmark cũ: trung vị độ phủ dòng của GPT-3.5 là **82,74%** trên Defects4J nhưng rơi thẳng xuống **3,57%** trên SF110 phức tạp. Trên tập mới CMD, GPT-3.5 thậm chí vượt GPT-4 ở một số cấu hình (CoT: 250 vs. 103 bộ biên dịch được).

> [!IMPORTANT]
> **Ghi chú minh bạch bản thảo:** Mục 5.2.1 của [`Prompt_Engineering.md`](./md/Prompt_Engineering.md) khẳng định rõ nghiên cứu **không** thực hiện Mutation Testing (câu nhắc mutation ở Mục 6.5 là lỗi biên tập còn sót từ bản nháp). Chính khoảng trống đánh giá khả năng bắt lỗi thật này được bài báo 3.2 dưới đây giải quyết trực tiếp.

#### Insight cốt lõi
- **Đừng để vẻ ngoài "dễ đọc" đánh lừa:** LLM viết test đẹp hơn công cụ truyền thống 21–40%, nhưng tỷ lệ chạy được nguyên bản rất thấp (7,2%) và dễ sinh ra những bài test **"rỗng ruột"** (không có assertion) khi dùng prompt suy luận phức tạp.
- **Tách bạch phễu đánh giá là bắt buộc:** Khi đánh giá độ tin cậy, phải đo riêng tỷ lệ định dạng, tỷ lệ hợp lệ thực thi thô (không sửa ngầm) và chất lượng câu lệnh kiểm tra (`assert`), nếu không các thủ thuật tiền xử lý sẽ che lấp 80%+ lỗi thật của AI.

---

### 3.2. Kiểm chứng tác động thực sự của Prompt Engineering bằng Mutation Testing ([`does_prompt_engineering.md`](./md/does_prompt_engineering.md))

#### Ngữ cảnh & Bài toán đặt ra
Các nghiên cứu trước (kể cả bài 3.1) chủ yếu dừng ở việc test có chạy qua và phủ được nhiều dòng code hay không. Nhưng **phủ dòng code cao không đồng nghĩa với việc bắt được lỗi thật**. Cabral, Morais và Pinto (SBES 2026) đặt ra một câu hỏi thực dụng hơn: *Trong điều kiện chạy một lượt duy nhất (single-pass, không lặp sửa lỗi), liệu các chiến lược Prompt Engineering hiện đại — bao gồm cả những kỹ thuật tích hợp lý thuyết luồng dữ liệu như Program of Thoughts (PoT) và Chain of Code (CoC) — có thực sự giúp tăng tỷ lệ bộ test hợp lệ (RQ1) và nâng cao điểm Mutation Score (RQ2) hay không? Và những lỗi nào vẫn lọt qua được bộ test của AI (RQ3)?*

#### Thiết kế thực nghiệm
- **Đối tượng:** **16 lớp Java** phức tạp vừa đến cao (Cyclomatic Complexity từ 10 đến 77: 8 lớp từ Defects4J v3.0.1 và 8 lớp từ TestBench), chọn 1 phương thức trọng tâm mỗi lớp.
- **Mô hình & Chiến lược:** 3 LLM thế hệ mới qua OpenRouter (`Llama 4 Maverick`, `Qwen3 Coder 480B A35B`, `Grok Code Fast 1`), `temperature = 0`, chạy lặp **5 lần** cho mỗi cặp `{lớp, mô hình, chiến lược}` $\times$ 5 chiến lược (**Zero-Shot, One-Shot, Few-Shot, PoT, CoC**) = **1.200 bộ test**.
- **Đánh giá bắt lỗi:** Dùng công cụ **PIT (Pitest)** tạo tập cố định **189 mutants** trên 16 phương thức và đo **TSER** (tỷ lệ bộ test vừa biên dịch vừa chạy qua Maven) cùng **Mutation Score (MS)**.

#### Kết quả chính & Số liệu nổi bật
1. **RQ1 — Tỷ lệ bộ test hợp lệ (TSER) và "án tử" từ lỗi Runtime:**
   - Chỉ **56,58%** (679/1.200) bộ test đủ điều kiện đưa vào chạy mutation testing; **43,42%** (521 bộ) bị loại ngay từ vòng gửi xe.
   - **Phát hiện chấn động:** Trong số thất bại, chỉ **7,17%** (86 bộ) lỗi biên dịch, còn tới **36,25%** (435 bộ) **thất bại khi chạy thực tế (runtime failure)** — gấp hơn **5 lần** lỗi cú pháp! Dù đã đặt `temperature = 0`, độ lệch chuẩn TSER trong cùng một chiến lược vẫn dao động cực lớn ($\sigma \approx 39\text{–}40\%$).
   - Kiểm định phi tham số **Kruskal–Wallis** cho thấy **không có sự khác biệt có ý nghĩa thống kê** giữa 5 chiến lược prompt ($H = 4,47, p = 0,346, \eta^2_H = 0,002$ — chiến lược prompt chỉ giải thích **0,2%** biến thiên TSER).
2. **RQ2 — Mutation Score và giá trị thật của Prompt có cấu trúc ở "phần đuôi rủi ro":**
   - Trên 679 bộ test hợp lệ, xuất hiện **hiệu ứng trần (ceiling effect)** rất mạnh: **64,20%** số bộ test đạt trọn 100% MS (trung vị của cả 5 chiến lược đều là 100%). Do đó Kruskal–Wallis tiếp tục không thấy khác biệt có ý nghĩa thống kê ($H = 4,223, p = 0,377, \eta^2_H = 0,002$).
   - **Nhưng khi nhìn vào phần đuôi kém nhất (phân vị P25 và tỷ lệ rơi dưới 50% MS)**, bức tranh đảo chiều rõ rệt:
     - **CoC** đạt trung bình cao nhất (**90,30%**), P25 cao vượt trội (**88,73%**) và chỉ có **2,1%** số bộ test rơi xuống dưới 50% MS (Min = 31,60%). **PoT** đạt độ ổn định tốt nhất (SD thấp nhất 17,17%, Min cao nhất **33,30%**).
     - **Few-Shot** tiếp tục là chiến lược **tệ nhất toàn diện**: TSER thấp nhất (47,23%), MS trung bình thấp nhất (79,77%), P25 chỉ **55,56%** (thấp hơn CoC tới 33,17 điểm phần trăm), và tới **22,0%** số bộ test có MS dưới 50% (Min = 15,80%).
3. **RQ3 — Giải phẫu 343 lượt lọt lỗi (43 mutant sống sót):**
   Bằng truy vết 6 toán tử đột biến của PIT, tác giả phát hiện **91,3%** số ca lọt lỗi chỉ rơi vào **3 điểm mù cốt lõi**:

| Toán tử đột biến (PIT) | Số lượt lọt | Tỷ lệ | Bản chất lỗi AI bỏ sót | Khuyến nghị khắc phục |
| :--- | :---: | :---: | :--- | :--- |
| `ConditionalsBoundaryMutator` | 146 | **42,6%** | Thiếu test case ngay tại **giá trị ngưỡng biên** (ví dụ `value == parent.data`). | Bổ sung ca kiểm thử tại đúng ranh giới điều kiện (`<` vs `<=`). |
| `MathMutator` | 89 | **26,0%** | **Tautological Oracle:** Test tự gọi/sao chép logic hàm cần test để tính kết quả kỳ vọng. | Tính toán giá trị tham chiếu độc lập với mã nguồn cần kiểm thử. |
| `NegateConditionalsMutator` | 78 | **22,7%** | Thiếu `assert` kiểm chứng nhánh điều kiện phủ định (`false`). | Phủ tường minh cả hai nhánh đúng và sai của biểu thức logic. |
| 3 nhóm còn lại (`Increments`, `VoidMethodCall`, `BooleanTrueReturnVals`) | 30 | 8,7% | Quên kiểm tra biến vòng lặp, quên kiểm tra tác dụng phụ thay đổi trạng thái đối tượng, thiếu ca trả về `false`. | Kiểm chứng trạng thái sau thực thi và ép đủ các giá trị trả về. |

#### Insight cốt lõi
- **Lỗi ngữ nghĩa/hợp đồng đáng sợ hơn lỗi cú pháp gấp 5 lần:** Ngay cả với các mô hình lập trình hiện đại năm 2026 và đọc đủ mã nguồn một phương thức, AI vẫn trượt 36,25% ở lúc chạy vì hiểu sai hành vi kỳ vọng. Nếu không có đặc tả nghiệp vụ rõ ràng (như OpenAPI + mô tả quy tắc), chỉ đưa code cho AI là không đủ.
- **Đừng đánh giá AI bằng trung vị khi có hiệu ứng trần:** Trung vị 100% che mờ việc Few-Shot có tới 22% ca thảm họa dưới 50% MS, trong khi CoC/PoT giúp "cắt đuôi rủi ro".
- **Checklist 91,3% cho kiểm thử API:** 3 điểm mù (*giá trị biên*, *oracle tự tham chiếu*, *nhánh phủ định/lỗi*) và lỗi *quên kiểm tra tác dụng phụ* (`VoidMethodCallMutator`) ánh xạ thẳng sang kiểm thử API (kiểm tra biên phân trang/độ dài chuỗi, không lấy response làm oracle, test nhánh `4xx`, và gọi `GET` để xác nhận `POST`/`PUT`/`DELETE` thực sự thay đổi dữ liệu).

---

### 3.3. Khung Chỉ số Tính đáng tin cậy Đa chiều T-UTG & Hệ thống Đa tác tử ([`trustworthiness.md`](./md/trustworthiness.md))

#### Ngữ cảnh & Bài toán đặt ra
Trong môi trường doanh nghiệp thực tế, câu hỏi của đội ngũ QA không phải là *"AI có viết được test không"*, mà là **"Tôi có thể tin tưởng đưa bộ test AI này vào kho mã nguồn với lượng công sức kiểm duyệt và sửa lỗi dự đoán được hay không?"**. Slotkienė và Makaris (2026) chỉ ra hai lỗ hổng lớn của các nghiên cứu trước: (1) chỉ báo cáo rời rạc từng chỉ số đơn lẻ (coverage hoặc compile rate), và (2) chưa có thước đo chuẩn so sánh trực tiếp test của AI với test do kỹ sư con người viết trên cùng một hàm.

#### Khung mô hình T-UTG & Thiết kế hệ thống Đa tác tử
Dựa trên lý thuyết **Dependability** và hai tiêu chuẩn quốc tế **ISO/IEC 25010:2023** (chất lượng sản phẩm phần mềm) & **ISO/IEC 25059:2023** (chất lượng hệ thống AI), nhóm tác giả xây dựng chỉ số tổng hợp **T-UTG (Trustworthiness of Unit Test Generation)** chuẩn hóa về $[0, 1]$ (càng cao càng đáng tin cậy) gồm **5 chiều độc lập về nguồn dữ liệu**:

1. **Reliability ($R$ — Độ tin cậy thực thi):** Số vòng phải sửa lỗi logic/assertion của test trên mỗi test case.
2. **Hallucination Resistance ($HR$ — Kháng ảo giác):** Số vòng phải sửa lỗi biên dịch/build trên 100 dòng code test (bắt lỗi bịa tên hàm, sai kiểu, thiếu import).
3. **Maintainability ($M$ — Khả năng bảo trì):** Mật độ có trọng số của **7 loại test smells** trên 100 dòng code (*Duplicated Code, Long Method, Large Class, Assertion Roulette, Conditional Test Logic, Lack of Assert, Type Obscurity*).
4. **Functional Completeness ($FC$ — Độ đầy đủ chức năng):** Trung bình cộng độ phủ dòng và độ phủ nhánh ở cấp phương thức.
5. **Human-Reference Alignment ($HRA$ — Độ tiệm cận chuẩn con người):** Mức độ gần với bộ test chuẩn của kỹ sư trên cùng phương thức về quy mô số lượng test và mật độ smell (giữ nguyên thang tuyệt đối, không chuẩn hóa min–max theo nhóm).

**Thí nghiệm thực tế:** Lấy **25 phương thức** phức tạp (5–30 LOC, $\text{CC} > 1$, có ít nhất 6 test của con người) từ ứng dụng thực tế **ProtonVPN Windows** (C# / .NET 8). Kết hợp **3 LLM sinh test** (`GPT-4o`, `Gemini-3-Flash`, `Claude-Haiku-4.5`) $\times$ **6 chiến lược prompt** (`ZS, FS, CoT, SC, TB, Comb`) = **450 bộ test AI** đối đầu trực tiếp với **25 bộ test chuẩn của con người**. Toàn bộ quy trình được vận hành qua **hệ thống 5 sub-agent tập trung** (`Test Generation` $\rightarrow$ `Builder` sửa lỗi build $\rightarrow$ `Test Runner` sửa lỗi test tối đa **5 vòng**, nếu vẫn hỏng thì ghi nhận là lỗi thật của phần mềm — đã bắt được **27 lỗi thật** $\rightarrow$ `Code Smell` $\rightarrow$ `Coverage`).

#### Kết quả chính & Số liệu nổi bật
1. **Con người vẫn dẫn đầu, nhưng tốp đầu AI đang tiệm cận:**
   - Tổng cộng 450 bộ test AI sinh ra **7.564 test case** (76.503 LOC), cần **356 vòng sửa build**, **132 vòng sửa test** và chứa tới **4.996 test smells** (so với con người: 293 test case, 2.075 LOC, chỉ 24 smells).
   - **Xếp hạng $\text{T-UTG}_{eq}$ (trọng số đều 5 chiều):**
     - Hạng 1: **Con người (`0,904`)** — cao hơn **37,0%** so với chiến lược AI tốt nhất (`Combined`: `0,660`) và **95,7%** so với tệ nhất (`Zero-Shot`: `0,462`).
     - Nhóm AI dẫn đầu: **`Comb × Gemini` (`0,788`)**, **`SC × Claude` (`0,760`)**, **`Comb × Claude` (`0,756`)** — khoảng tin cậy bootstrap 95% của 3 cấu hình này giao nhau với khoảng tin cậy của con người (`[0,800, 1,000]`).
     - **Chênh lệch cực lớn giữa các mô hình:** Toàn bộ 6 cấu hình dùng **`GPT-4o`** rơi xuống nhóm cuối bảng (`0,284` đến `0,482`), trong khi `Claude-Haiku-4.5` và `Gemini-3-Flash` chiếm trọn nhóm đầu.
2. **Chiến lược Prompt chỉ tác động có ý nghĩa lên Kháng ảo giác ($HR$):**
   - Kiểm định Friedman trên 6 chiến lược chỉ ra **duy nhất số vòng sửa build ($HR$) có ý nghĩa thống kê ($\chi^2 = 23,39, p < 0,001$)**, trong đó **Few-Shot (FS)** và **Combined (Comb)** giảm lỗi build vượt trội so với ZS, SC và TB. Độ phủ dòng/nhánh, số vòng sửa test và số smell không khác biệt có ý nghĩa thống kê giữa các prompt.
   - Đối chiếu từng cặp với con người (Wilcoxon): AI **đạt độ phủ ngang ngửa con người** (96,6–98,1% vs. 96,2%), nhưng lại **dài gấp ~2 lần** và có **mật độ test smells cao gấp 4,7–8,8 lần** (5,2–9,7 vs. **1,1** smells/100 LOC).
3. **Phát hiện thống kê cực quan trọng — Coverage hầu như không đại diện cho Độ tin cậy:**
   - Phân tích trọng số khách quan theo **Shannon Entropy** cho thấy khả năng phân biệt chất lượng nằm mạnh nhất ở **Maintainability ($w = 0,400$)** và **Hallucination Resistance ($w = 0,291$)**, chứ không phải Coverage ($w = 0,133$).
   - Kiểm tra **tính không dư thừa (Leave-One-Out)**: cả 5 chiều đều giữ $>50\%$ phương sai riêng ($1 - r^2_{\text{LOO}} > 0,50$). Đáng chú ý nhất, **Functional Completeness (Coverage) chỉ có hệ số tương quan hạng Kendall $\tau = 0,311$ với tổng điểm tin cậy T-UTG** (ví dụ `SC × Claude` đứng #1 về Coverage `1,000` nhưng tụt xuống #8 về Maintainability `0,485`).

#### Insight cốt lõi & Điểm cần cải tiến khi mang sang API Testing
- **Coverage là thước đo "mù" nếu đứng một mình:** Đánh giá AI chỉ dựa trên % độ phủ sẽ bỏ qua toàn bộ chi phí sửa ảo giác build và gánh nặng test smells làm hỏng khả năng bảo trì.
- **Độ tin cậy là thuộc tính của cả hệ thống (`Model × Prompt × Repair Pipeline`):** Cùng một prompt `Combined` nhưng chạy trên Gemini đạt `0,788` còn chạy trên GPT-4o chỉ đạt `0,437`.
- **Hạn chế cần khắc phục trong khóa luận:** Nghiên cứu này mới chạy **1 lần/cấu hình** (chưa đo độ ổn định qua nhiều lần chạy lặp), chưa tích hợp **Mutation Testing** vào chỉ số T-UTG, và quy ước mặc định con người không tốn vòng sửa ($\varphi_b = \varphi_t = 0$) nên có phần ưu ái đường cơ sở con người.

---

### 3.4. Tổng hợp chéo Chủ đề 1 & Giải mã "Nghịch lý Few-Shot"

| Tiêu chí so sánh | `llm_prompt.md` & `Prompt_Engineering.md` | `does_prompt_engineering.md` | `trustworthiness.md` |
| :--- | :--- | :--- | :--- |
| **Cấp độ & Ngôn ngữ** | Cấp Class (690 lớp Java) | Cấp Method trong Class phức tạp (16 lớp Java) | Cấp Method thực tế (25 hàm C# ProtonVPN) |
| **Chế độ sinh test** | **Single-pass** (không sửa ngầm, không tiêm import) | **Single-pass** (chỉ chuẩn hóa khung file) | **Multi-agent có vòng lặp sửa lỗi** (tối đa 5 vòng) |
| **Thước đo trọng tâm** | Phễu thực thi (MSR/CSR/Compile), 22 lỗi, Readability, Coverage, 20 Smells | TSER, **Mutation Score (PIT 189 mutants)**, 343 lượt lọt lỗi | Chỉ số đa chiều **T-UTG** (5 chiều), so sánh cặp với con người |
| **Hiệu quả của Few-Shot** | **Kém nhất** về biên dịch, trích xuất, AR & lỗi SpotBugs nặng | **Kém nhất** cả TSER (47,23%) lẫn P25 MS (55,56%) | **Giúp giảm lỗi build rất mạnh** ($\chi^2=23,39, p<0,001$) |
| **Chiến lược nổi bật** | **GToT** (biên dịch/đọc tốt), **CoT** (coverage tốt) — nhưng tăng Empty Test | **CoC & PoT** (giảm rủi ro đuôi P25/Min dù trung vị bằng nhau) | **Combined** (`Comb`: kết hợp ví dụ + suy luận + mẫu chuẩn) |

**Giải mã Nghịch lý Few-Shot:** Vì sao **Few-Shot (FSL)** bị đánh giá là tệ nhất ở hai nghiên cứu Java single-pass nhưng lại tỏa sáng trong việc chống ảo giác build ở nghiên cứu C#?
- Trong hai nghiên cứu single-pass ở cấp độ lớp phức tạp, việc nhét một ví dụ mẫu cố định vào prompt vừa chiếm mất ngân sách token, vừa tạo **"lệch neo" (anchoring bias)** khiến LLM máy móc bắt chước cấu trúc hoặc tên thành phần không phù hợp với lớp mới, làm tăng lỗi truy cập và kéo tụt chất lượng.
- Ngược lại, trong `trustworthiness.md`, ví dụ Few-Shot được dùng ở cấp phương thức trong **cùng một dự án đồng nhất (ProtonVPN)**, nên ví dụ mẫu đóng vai trò chuẩn hóa đúng thư viện mocking/assertion của dự án đó, và khi kết hợp thêm khung mẫu + suy luận (`Combined`) cùng vòng sửa lỗi tự động, hiệu quả giảm ảo giác được phát huy tối đa.
- **Bài học cho AI-Generated API Tests:** Với kiểm thử API, chỉ đưa ví dụ request/response chung chung là con dao hai lưỡi; ví dụ mẫu chỉ phát huy tác dụng khi gắn sát **OpenAPI schema của chính hệ thống đang test** và đi kèm cấu trúc khuôn mẫu rõ ràng + cơ chế phản hồi thực thi.

---

## Phần 4: Chủ Đề 2 — Tự Động Hóa Kiểm Thử REST API Bằng LLM

> **Ngữ cảnh chung của Chủ đề 2:** Bước ra khỏi thế giới hàm Java/C# cục bộ, hai bài báo tiếp theo đối mặt trực diện với bài toán kiểm thử **REST API trên môi trường dịch vụ thực tế**. Ở đây, bộ test không còn kiểm tra một hàm toán học đứng yên, mà phải giao tiếp qua HTTP với hệ thống đang chạy, quản lý chuỗi phụ thuộc dữ liệu giữa nhiều endpoint, đọc hiểu hợp đồng OpenAPI và đối phó với mã trạng thái `2xx`, `4xx`, `5xx`.

### 4.1. RESTifAI: Luồng công việc sinh API Test tái sử dụng cho CI/CD ([`RestIFAI.md`](./md/RestIFAI.md))

#### Ngữ cảnh & Bài toán đặt ra
Các công cụ kiểm thử REST API tự động phổ biến như **EvoMaster** hay **AutoRestTest** chủ yếu hoạt động theo cơ chế *fuzzing* hoặc đột biến tham số ngẫu nhiên để săn lỗi **`500` (`5xx`)**. Cách làm này gặp **3 rào cản lớn** khi đưa vào doanh nghiệp:
1. Sinh ra hàng trăm nghìn request biến thể rời rạc, **không thể đóng gói thành bộ test hồi quy tái sử dụng trong CI/CD**.
2. Không kiểm chứng được **luồng hoạt động đúng (Happy Path — `2xx`)** hay khả năng **từ chối đầu vào sai quy tắc (`4xx`)**.
3. Trong khi đó, công cụ hướng tới tái sử dụng trước đó là **APITestGenie** lại đòi hỏi người dùng viết thêm tài liệu nghiệp vụ bằng ngôn ngữ tự nhiên và chỉ đạt **57,3%** số test chạy thành công do ảo giác và hiểu sai OpenAPI (OAS).

#### Giải pháp & Kiến trúc Workflow 3 khối của RESTifAI
Thay vì để một AI Agent tự do hành động khó kiểm soát, nhóm tác giả (ICSE 2026) chọn kiến trúc **Workflow có kiểm soát** gồm 3 thành phần nhận đầu vào là OpenAPI Specification (OAS):

1. **Happy Path Generator (Sinh luồng thành công `2xx`):**
   - Dùng LLM xác định chuỗi các operation phụ thuộc cần gọi trước để tạo dữ liệu nền (ví dụ: phải `CreateContingent` trước rồi mới `UpdateContingent`), kèm một bản hướng dẫn cách lấy tham số.
   - Chạy lần lượt từng bước và lưu toàn bộ cặp khóa–giá trị của request/response vào **vết thực thi (execution trace)**, phân biệt rõ giá trị tự sinh (`GENERATED`) và giá trị phụ thuộc từ bước trước (`DEPENDENT`, như `{{CreateContingent.response.body.contingent_id}}`). Nếu gặp lỗi `4xx`, gửi kèm thông báo lỗi cho LLM thử lại tới khi đạt `2xx`.
2. **Negative Value Generator (Sinh ca kiểm thử phủ định `4xx`):**
   - Từ Happy Path đã chạy thành công, LLM sinh ra 2 nhóm oracle kỳ vọng mã `4xx`:
     - **Structural Oracles:** Cố tình vi phạm ràng buộc kỹ thuật ghi trong OAS (như truyền chuỗi vượt quá `maxLength`).
     - **Functional Oracles:** Vận dụng tri thức miền của LLM để phá vỡ **quy tắc nghiệp vụ không được ghi trong OAS** (ví dụ: đặt `valid_until_date` trước `valid_from_date`).
   - *Kỹ thuật cô lập lỗi:* Chỉ thay thế đúng **1 tham số mục tiêu** bằng giá trị sai trong khi giữ nguyên toàn bộ các tham số hợp lệ khác của Happy Path.
3. **Test Case Builder (Đóng gói CI/CD):**
   - Xuất toàn bộ kịch bản thành **Postman Collection** chạy độc lập được trên CLI/GUI, hỗ trợ chạy **script khởi tạo/reset cơ sở dữ liệu** trước mỗi test và cho phép kỹ sư cung cấp thông tin ngoài OAS (như `company_id`, API key) qua prompt.

#### Kết quả thực nghiệm & Số liệu nổi bật
Dùng chung **Azure OpenAI GPT-4.1-mini**, chuẩn hóa theo thời gian chạy bằng nhau trên 5 dịch vụ benchmark chuẩn (đối đầu `AutoRestTest` và `LogiAgent`):
- **Độ phủ Operation (#OC) & Lỗi Server (#SE):** Trên dịch vụ phức tạp nhất là **OhSome** (134 operations), RESTifAI phủ được **128/134 operations** và phát hiện **50 lỗi 5xx** (vượt xa `AutoRestTest` với 33 ops / 0 lỗi và `LogiAgent` với 4 ops / 3 lỗi).
- **Độ phủ mã nguồn (JaCoCo trên 3 dịch vụ cục bộ):** Ngang ngửa AutoRestTest trên *Genome Nexus* (65% LC, 45% MC) và nhỉnh hơn trên *Languagetool* (19% BC, 28% LC vs. 16% BC, 27% LC), chỉ kém hơn trên *Restcountries* (72% LC vs. 78% LC).
- **Chi phí Token:** Trung bình **32.370 tokens/TC** (tiết kiệm hơn LogiAgent: 51.188 tokens/TC), đồng thời sinh số lượng test có cấu trúc nhiều gấp nhiều lần (2.213 vs. 234 trên OhSome).
- **Ứng dụng công nghiệp thực tế (2 microservices của CASABLANCA hotelsoftware):**
  - *Guest-Review Service:* **60,87%** các test case thất bại đã phanh phui lỗi thật hoặc điểm cần cải tiến (2 Bug, 12 Enhancement, 9 Invalid, 51 Passed).
  - *Inventory Service:* Tìm ra 11 Bug, 6 Enhancement (cùng 30 Invalid, 91 Passed — số Invalid cao do nhiều quy tắc nghiệp vụ ngầm chưa có trong OAS).
  - **Giá trị thực tiễn tiêu biểu:** Phát hiện lỗi kiểu dữ liệu (`room_type_id` nhận số nguyên thay vì chuỗi) và lỗi logic khoảng ngày (`until < from`) — cả hai đều **trả về nhầm `200 OK` thay vì `400 Bad Request`**, loại lỗi mà các công cụ săn `5xx` hoàn toàn bỏ lọt.

#### Hạn chế & Insight cốt lõi
- **Chưa kiểm chứng sâu dữ liệu phản hồi:** RESTifAI mới kiểm tra tốt ở mức mã trạng thái (`2xx` / `4xx`), chưa sinh được assertion kiểm tra chi tiết logic nội dung payload trả về.
- **Bài toán đánh giá Oracle phức tạp:** Hiện chưa có thước đo tự động kiểm chứng độ đúng của các Functional Oracle do AI bịa ra, phải nhờ chuyên gia miền phân loại thủ công (dễ phát sinh thiên lệch người đánh giá — *observer bias*).
- **Mong manh đơn đường & Chi phí payload:** Dùng chung 1 chuỗi operation cho cả positive/negative nên hạn chế khả năng khám phá nếu chuỗi đó tắc; việc lưu toàn bộ payload vào ngữ cảnh khiến token tăng cao ở dịch vụ trả về dữ liệu lớn (như FDIC: 88.762 tokens/TC).

---

### 4.2. APIPILOT: Kiểm chứng Phụ thuộc Thực thi & Tinh chỉnh 3 tầng ([`RestAPITesting.md`](./md/RestAPITesting.md))

#### Ngữ cảnh & 4 chế độ thất bại của các công cụ LLM API trước đó
Nghiên cứu của Tu Nguyen và cộng sự (tháng 8/2026) mổ xẻ trực diện **4 nguyên nhân gốc rễ** khiến các công cụ LLM REST API trước đây (như KAT, AutoRestTest, RESTifAI) hoạt động thiếu tin cậy:
1. **Ràng buộc thứ tự thừa:** LLM hay áp đặt cứng nhắc phải gọi `POST /projects` rồi mới được gọi `GET /projects`, trong khi `GET /projects` hoàn toàn chạy độc lập được và đã có sẵn ID hợp lệ. Nếu `POST` lỗi, toàn bộ nhánh `GET` phía sau chết theo.
2. **Ánh xạ phụ thuộc giả do tương đồng từ ngữ:** Dùng embedding để ghép cặp tham số dễ ghép nhầm `short_id` vào `id_after` (trong GitLab API) mà bỏ sót cặp phụ thuộc thật là `sha` $\rightarrow$ `{sha}`.
3. **Phản hồi lỗi quá thô:** Coi mọi mã `404` là lỗi giá trị đầu vào rồi đột biến bừa bãi, thay vì nhận ra nguyên nhân là ánh xạ sai phụ thuộc hoặc ghép nhầm cặp tài nguyên (ví dụ lấy `sha` của dự án A đem hỏi dự án B).
4. **Mong manh đơn đường (Single-path fragility):** Chỉ giữ 1 chuỗi gọi duy nhất cho mỗi endpoint (như RESTifAI) khiến chỉ cần 1 bước trung gian bất khả thi là mất sạch độ phủ endpoint đích.

#### Giải pháp Hybrid Neuro-Symbolic của APIPILOT
APIPILOT kết hợp sức mạnh suy luận ngữ nghĩa của LLM với thuật toán đồ thị và kiểm chứng tất định qua **4 cơ chế cốt lõi**:
1. **Coi suy luận LLM chỉ là giả thuyết ứng viên:** Kết hợp heuristic cấu trúc (khớp tên chuẩn hóa, phân cấp đường dẫn, kiểu schema) + LLM suy luận ngữ nghĩa để tạo các cạnh ứng viên trong **Operation Dependency Graph (ODG)**. Mọi cạnh chỉ được công nhận là `validated` sau khi **bơm giá trị chạy thật vào API và nhận về `Success` (`2xx`) hoặc `Progress` (vượt qua lỗi thiếu tham số/tài nguyên trước đó)**.
2. **Contextual Resource Pool:** Kho lưu trữ giá trị thu được từ phản hồi API kèm đầy đủ ngữ cảnh nguồn gốc (từ endpoint nào, trường nào, trạng thái nào) để tránh ghép râu ông nọ cắm cằm bà kia.
3. **Dựng chuỗi gọi tất định bằng đồ thị (EWG):** Thay vì nhờ LLM bịa chuỗi gọi, APIPILOT duyệt ngược có giới hạn chiều sâu trên ODG đã kiểm chứng để giữ **top-$k$ chuỗi gọi khả thi tốt nhất** xếp theo thứ tự từ điển (ít đầu vào chưa giải được nhất $\rightarrow$ ngắn nhất $\rightarrow$ nhiều cạnh đã kiểm chứng nhất).
4. **Tinh chỉnh phản hồi 3 tầng & Phân loại 5 nguyên nhân lỗi:**
   - *Tầng 1 (Tất định theo OpenAPI):* Kiểm tra kiểu, định dạng, enum, giới hạn, schema.
   - *Tầng 2 (Bằng chứng thực thi):* Cập nhật danh sách trắng/đen giá trị tài nguyên, cắt tỉa cạnh ODG sai.
   - *Tầng 3 (LLM mục tiêu):* Chỉ gọi LLM khi gặp ràng buộc ngữ nghĩa mơ hồ hoặc nguyên nhân khó hiểu — **và chỉ dùng câu trả lời của LLM làm gợi ý tinh chỉnh, tuyệt đối không dùng làm Test Oracle**. Hệ thống chẩn đoán rõ 5 nhóm lỗi: *(1) Vi phạm schema, (2) Giá trị tài nguyên sai, (3) Ánh xạ phụ thuộc sai, (4) Thiếu/mâu thuẫn ngữ cảnh, (5) Lệch đặc tả–thực thi*.

#### Kết quả thực nghiệm & Số liệu nổi bật
Đánh giá trên **16 REST API thực tế (413 operations)** — bao gồm 6 dịch vụ GitLab có trạng thái phức tạp, 5 dịch vụ mã nguồn mở đo được white-box bằng JaCoCo (`Genome Nexus`, `Languagetool`, `Restcountries`, `jhipster-app`, `petclinic-rest`) và dịch vụ lớn `OhSome` — dùng chung **`GPT-4.1-mini` (`temperature = 0`, lặp 5 lần)**, reset DB trước mỗi phiên, đối chiếu 4 công cụ (`DeepREST`, `AutoRestTest`, `RESTifAI`, `KAT`):

| Thước đo | DeepREST | AutoRestTest | RESTifAI | KAT | **APIPILOT** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Avg Operation / 2xx Coverage (%)** | 60,4% | 70,4% | 79,0% | 68,1% | **92,3%** |
| **Avg 4xx Coverage (%)** | 59,4% | 68,2% | **69,2%** | 65,5% | 67,8% |
| **Avg Branch / Line / Method Coverage (5 dịch vụ %)** | 33,9 / 38,9 / 42,7 | 46,6 / 55,1 / 56,3 | 41,1 / 52,2 / 52,2 | 41,3 / 51,1 / 53,2 | **47,0 / 58,6 / 58,6** |
| **Tỷ lệ thực thi Workflow thành công** | N/A | N/A | 83,1% (343/413) | 86,6% (484/559) | **88,1% (771/875)** |
| **Lỗi 5xx duy nhất phát hiện (16 dịch vụ)** | 45 | 178 | 151 | 8 | **197** |
| **Mã trạng thái ngoài tài liệu (Undocumented)** | 134 | 472 | 198 | 287 | 271 |
| **Tokens / Test Case ($T_t$)** | 0 | **3** *(đột biến)* | 19.603 | 161 | 155 |
| **Tổng chi phí LLM (16 dịch vụ)** | 0 USD | 1,11 USD | 38,05 USD | **0,54 USD** | **3,12 USD** |

*(Lưu ý đối chiếu số liệu: Ở mục IV-A/IV-D, bài báo ghi KAT kém APIPILOT 23,3 điểm phần trăm, trong khi số liệu Bảng I là 92,3% vs. 68,1%, tức chênh 24,2 điểm phần trăm).*

#### Insight cốt lõi & Sắc thái cần lưu ý
- **Sức mạnh của kiểm chứng thực thi & đa đường:** APIPILOT đạt **100%** Operation Coverage trên 6 dịch vụ, **98,1%** trên OhSome và bứt phá hoàn toàn trên các API có trạng thái như GitLab Issues (**96,3%** vs. RESTifAI **45,2%**) hay GitLab Commits (**73,3%** vs. RESTifAI **29,3%**) nhờ loại bỏ cạnh thừa và có đường dự phòng top-$k$.
- **Chi phí giảm 12 lần, token/TC giảm 128 lần:** Nhờ không phụ thuộc hoàn toàn vào LLM cho việc ghép chuỗi và kiểm tra schema, APIPILOT chỉ tốn **155 tokens/TC (3,12 USD cho 41.551 TCs)** so với **19.603 tokens/TC (38,05 USD cho 4.824 TCs)** của RESTifAI.
- **Đánh đổi giữa "Khám phá luồng sạch" và "Fuzzing phá hoại":** Tuy APIPILOT bắt tổng cộng **197** lỗi 5xx (cao nhất), nhưng có tới **110/197** đến từ dịch vụ `OhSome`. Trên 15 dịch vụ còn lại, APIPILOT chỉ bắt **87** lỗi 5xx, ít hơn `AutoRestTest` (**177** lỗi) do APIPILOT chủ động đưa các đầu vào lỗi vào danh sách đen để bảo toàn luồng hợp lệ, thay vì bắn phá mù quáng hơn 912.000 request đột biến.
- **Lời thú nhận trung thực về Test Oracle:** Tác giả nhấn mạnh rằng mã **`2xx` chỉ là bằng chứng cho thấy chuỗi gọi thực thi được trong ngữ cảnh hiện tại, KHÔNG phải bằng chứng chứng minh hệ thống đúng về mặt logic nghiệp vụ**.

---

### 4.3. So sánh trực tiếp hai hướng tiếp cận REST API Testing hiện đại

| Khía cạnh | RESTifAI ([`RestIFAI.md`](./md/RestIFAI.md)) | APIPILOT ([`RestAPITesting.md`](./md/RestAPITesting.md)) |
| :--- | :--- | :--- |
| **Triết lý thiết kế** | Workflow tập trung vào tính **tái sử dụng CI/CD** (xuất Postman Collection). | **Hybrid Neuro-Symbolic**: LLM chỉ đưa giả thuyết, thực thi thật và đồ thị quyết định. |
| **Xử lý phụ thuộc** | LLM sinh 1 chuỗi operation + trace key–value; dễ gãy nếu bước đầu tắc. | ODG kiểm chứng bằng chạy thật + duyệt ngược **top-$k$** đường đi tất định. |
| **Test Oracle** | Tạo cả **Structural (`4xx` OAS)** và **Functional (`4xx` nghiệp vụ)** + `2xx` + `5xx`. | `2xx` / `4xx` / `5xx` chuẩn hóa chống trùng lặp + phát hiện sai lệch đặc tả; **cấm dùng LLM làm oracle**. |
| **Hiệu quả chi phí** | Tốn nhiều token (19.603–32.370 tokens/TC; 38,05 USD cho 16 dịch vụ). | Cực kỳ tiết kiệm (155 tokens/TC; 3,12 USD cho 41.551 TCs trên 16 dịch vụ). |
| **Điểm yếu còn bỏ ngỏ** | Chưa sinh assertion sâu cho payload; thiếu cơ chế đo oracle tự động; đơn đường. | Thua fuzzer thuần túy về số lượng `5xx` trên các API nhỏ; `2xx` chưa đảm bảo đúng logic nghiệp vụ sâu. |

---

## Phần 5: Hội Tụ — Sự Liên Quan Giữa Cloud Applications, Hai Chủ Đề Nghiên Cứu Và Đề Tài Khóa Luận

Phần này trả lời trực tiếp câu hỏi trọng tâm: **Ứng dụng Đám mây (Cloud Applications)** và **hai chủ đề nghiên cứu trên** liên kết với nhau như thế nào để phục vụ đề tài **`Evaluating the Reliability of AI-Generated API Tests`**?

### 5.1. Tam giác hội tụ: Thiếu một mảnh ghép, đánh giá sẽ bị lệch
1. **Cloud Applications là "Sân chơi thực tế":** Các hệ thống microservice đám mây đặt ra yêu cầu sống còn về kiểm thử API: hợp đồng OpenAPI hay thiếu quy tắc nghiệp vụ, luồng gọi có trạng thái liên hoàn, phân quyền/xác thực, dữ liệu DB biến động và nhu cầu chạy lại liên tục trong CI/CD.
2. **Chủ đề 2 (RESTifAI & APIPILOT) cung cấp "Đối tượng & Chế độ lỗi đặc thù":** Cho chúng ta thấy rõ *cách* AI sinh API test hiện nay và *những gì thực sự bị hỏng* ở tầng API — ảo giác phụ thuộc giữa các endpoint, rập khuôn thứ tự `POST` trước `GET`, bỏ sót tham số tùy chọn, sai lệch giữa OAS và hành vi thực thi, và sự đánh đổi giữa săn lỗi `5xx` với kiểm chứng đúng/sai `2xx`/`4xx`.
3. **Chủ đề 1 (Ouédraogo et al., Cabral et al., Slotkienė & Makaris) cung cấp "Bộ thước đo khoa học về Độ tin cậy":**
   - Nếu **chỉ dựa vào Chủ đề 2**, việc đánh giá AI API test rất dễ rơi vào **cái bẫy cổ điển**: chỉ đếm *Operation Coverage* hoặc *số lỗi 5xx* — tương tự như chỉ đếm *Code Coverage* ở Unit Test. Chủ đề 1 đã chứng minh bằng số liệu rằng Coverage chỉ tương quan yếu với độ tin cậy tổng thể ($\tau = 0,311$), và một bộ test chạy qua `200 OK` vẫn có thể là **Empty/Unknown Test (tới 78–89%)** hoặc mang **Tautological Oracle (26% nguyên nhân lọt lỗi)**.
   - Ngược lại, nếu **chỉ áp dụng Chủ đề 1 mà không gắn với Chủ đề 2 & Cloud**, ta sẽ bỏ sót bài toán chuỗi phụ thuộc có trạng thái, hợp đồng OpenAPI, thiết lập môi trường DB và chi phí token/CI/CD.

### 5.2. Bảng ánh xạ 6 Chiều Đánh Giá Độ Tin Cậy Cho AI-Generated API Tests
Tổng hợp từ toàn bộ 6 bài báo, dưới đây là khung đánh giá **6 chiều** có thể trực tiếp sử dụng làm xương sống cho khóa luận:

| Chiều đánh giá Độ tin cậy | Nguồn kế thừa từ 6 bài báo | Cách đo lường cụ thể cho AI-Generated API Tests trên Cloud |
| :--- | :--- | :--- |
| **1. Khả năng thực thi thô vs. sau sửa (Raw vs. Repaired Executability)** | `Prompt_Engineering.md` (MSR/CSR/Compile), `does_prompt_engineering.md` (TSER) | Tách riêng tỷ lệ request/script **chạy được ngay không cần sửa ngầm** so với sau khi qua vòng phản hồi sửa lỗi (tối đa $k$ lần); phân tách lỗi cú pháp/schema với lỗi runtime. |
| **2. Kháng ảo giác hợp đồng & phụ thuộc (Hallucination Resistance)** | `trustworthiness.md` ($HR$), `Prompt_Engineering.md` (`CFS/PDNE/PAI`), `RestAPITesting.md` (ODG validation) | Đo tỷ lệ **sai endpoint, bịa tên trường JSON, sai phương thức HTTP, sai kiểu dữ liệu, ánh xạ sai phụ thuộc ID/token** giữa các API, và số vòng sửa để khớp OpenAPI. |
| **3. Sức mạnh bắt lỗi & Độ tin cậy của Oracle (Fault Detection & Oracle Strength)** | `does_prompt_engineering.md` (PIT Mutation Score, 3 điểm mù 91,3%), `RestIFAI.md` (`2xx/4xx`), `RestAPITesting.md` (5xx deduplicated) | Kết hợp **tiêm lỗi / đột biến API (API Fault Injection / Mutation)** trên các điểm mù (ngưỡng biên, phủ định điều kiện, lỗi nghiệp vụ trả nhầm `200`, xác minh side-effect qua `GET`); kiểm tra phát hiện **Assertion-less / Tautological Oracle**. |
| **4. Độ bao phủ & Khám phá luồng có trạng thái (Coverage & Stateful Exploration)** | `RestAPITesting.md` (OC, 2xx/4xx, EWG success rate, JaCoCo BC/LC/MC) | Đo song song **Black-box** (Operation, 2xx, 4xx, tỷ lệ chuỗi workflow thành công) và **White-box** (BC/LC/MC trên microservice cục bộ), tránh ảo giác một chiều. |
| **5. Khả năng bảo trì, Tái sử dụng & Chi phí (Maintainability & CI/CD Efficiency)** | `trustworthiness.md` ($M$, Smell density), `RestIFAI.md` (Postman CI/CD), `RestAPITesting.md` (`Eff`, Tokens/TC, USD) | Đo **API Test Smells** (hardcode URL/token, lặp fixture, thiếu assert, assertion roulette), tính tái sử dụng trong CI/CD, độ gọn bộ test (`Eff`) và **chi phí Token / USD**. |
| **6. Tính ổn định lặp lại & Nghi thức thống kê (Repeatability & Statistical Rigor)** | `does_prompt_engineering.md` (5 runs, P25 tail, Kruskal–Wallis), `Prompt_Engineering.md` (CMD chống leakage), `trustworthiness.md` (Entropy, Bootstrap) | Chạy lặp nhiều lần ($k \ge 5$) với reset trạng thái DB/cloud để đo **độ chập chờn (flakiness)**; đưa vào **API mới sau mốc huấn luyện** chống leakage; dùng kiểm định phi tham số và phân tích đuôi rủi ro (P25, Min). |

### 5.3. Năm Khoảng Trống Nghiên Cứu (Research Gaps) Khóa Luận Có Thể Khai Thác
Khi đặt 6 bài báo cạnh nhau, 5 khoảng trống giá trị sau đây hiện lên rất rõ ràng để định vị đóng góp của khóa luận:
1. **Chưa có chỉ số tổng hợp chuẩn hóa riêng cho API Testing (mở rộng T-UTG $\rightarrow$ T-APITG):** `trustworthiness.md` mới dừng ở Unit Test C# và chưa tính tới Mutation Score hay chi phí token/CI-CD.
2. **Khoảng trống lớn về Test Oracle cho logic nghiệp vụ API:** Cả `RestIFAI.md` và `RestAPITesting.md` đều thừa nhận chưa kiểm chứng sâu nội dung payload nghiệp vụ (`2xx` ≠ đúng nghiệp vụ), trong khi `does_prompt_engineering.md` chứng minh 26% lọt lỗi đến từ oracle tự tham chiếu.
3. **Thiếu đánh giá độ ổn định xuyên lần chạy trên Cloud API:** `trustworthiness.md` mới chạy 1 lần; `does_prompt_engineering.md` chứng minh ngay cả ở `temperature = 0`, phương sai TSER vẫn tới ~40%. Khi cộng thêm trạng thái động của Cloud API, mức độ flakiness cần được định lượng bài bản.
4. **Sức chịu đựng trước OpenAPI không hoàn chỉnh hoặc bị lệch (Drifted/Underspecified OAS):** Các công cụ API hiện tại phụ thuộc rất nặng vào OAS chuẩn mực, trong khi cloud microservices thực tế thường thiếu ràng buộc nghiệp vụ trong tài liệu.
5. **Tác động của Prompt có cấu trúc (CoC/PoT/Combined) lên API Mutation Score:** Chưa có nghiên cứu nào đo xem các kỹ thuật prompt dựa trên chuỗi trạng thái (rất tự nhiên cho REST API) có giúp AI viết assertion bắt lỗi API sâu hơn không khi đánh giá bằng **tiêm lỗi/đột biến API**.

### 5.4. Kiến trúc Đề Xuất Cho Khung Đánh Giá Trong Khóa Luận

```mermaid
flowchart TD
    In["Đầu vào: Cloud Microservice SUT + OpenAPI Spec + Tập lỗi tiêm / API Mutants"] --> Gen["Sinh API Test (Nhiều LLM x Chiến lược Prompt: ZSL, FSL, CoC, Combined)"]
    Gen --> Exec["Chạy lặp k >= 5 lần (Reset DB trước mỗi phiên, tách Raw vs. Repaired)"]
    Exec --> Eval1["1. Hợp lệ & Kháng ảo giác (Raw Pass, Schema/Dependency Errors)"]
    Exec --> Eval2["2. Bao phủ & Workflow (OC, 2xx/4xx, Workflow Success, JaCoCo)"]
    Exec --> Eval3["3. Sức mạnh Oracle (API Mutation / Fault Injection, Chống Empty & Tautological)"]
    Exec --> Eval4["4. Bảo trì & Chi phí (API Test Smells, CI/CD Reusability, Tokens/USD)"]
    Eval1 --> Agg["Tổng hợp & Kiểm định (T-APITG, Shannon Entropy, Kruskal-Wallis/Friedman, P25 Tail)"]
    Eval2 --> Agg
    Eval3 --> Agg
    Eval4 --> Agg
```

---

## Phần 6: Bảng Tổng Hợp Đối Chiếu Nhanh Toàn Bộ 6 Tài Liệu

| File trong `md/` | Bài toán cốt lõi | Tập dữ liệu / Hệ thống thử nghiệm | Mô hình AI chính | Kết luận đắt giá nhất |
| :--- | :--- | :--- | :--- | :--- |
| [`llm_prompt.md`](./md/llm_prompt.md) | Đánh giá sơ bộ LLM & Prompting cho Unit Test | 690 lớp Java (SF110, Defects4J, CMD) | GPT-3.5, GPT-4, Mistral 7B, Mixtral 8x7B | Prompt có cấu trúc (CoT, GToT) giúp cải thiện rõ chất lượng so với ZSL, nhưng cần cải thiện tỷ lệ đúng. |
| [`Prompt_Engineering.md`](./md/Prompt_Engineering.md) | Phân rã toàn diện 7 RQ về Prompting không sửa ngầm | 216.300 tests / 690 lớp Java (thêm CMD chống leakage) | GPT-3.5, GPT-4, Mistral 7B, Mixtral 8x7B | Chỉ **7,2%** biên dịch được do ảo giác `CFS` (tới 86,5%); CoT/GToT dễ đọc hơn nhưng làm tăng vọt **Empty Tests** (tới 78,8%). |
| [`does_prompt_engineering.md`](./md/does_prompt_engineering.md) | Kiểm chứng tác động thật của Prompt qua Mutation Testing | 1.200 suites / 16 lớp Java, **189 PIT mutants** | Llama 4 Maverick, Qwen3 Coder, Grok Code Fast 1 | Prompt không tạo khác biệt có ý nghĩa thống kê ($\eta^2_H = 0,002$); lỗi runtime (**36,25%**) gấp 5 lần biên dịch; **91,3%** lọt lỗi do thiếu biên, tautological oracle & nhánh phủ định. |
| [`trustworthiness.md`](./md/trustworthiness.md) | Định nghĩa chỉ số đa chiều **T-UTG** đánh giá độ tin cậy | 450 suites AI vs. 25 suites người trên **ProtonVPN (C#)** | GPT-4o, Gemini-3-Flash, Claude-Haiku-4.5 (+MAS) | Coverage tương quan rất yếu với độ tin cậy ($\tau = 0,311$); AI phủ ngang người nhưng nhiều smell gấp 4,7–8,8 lần; chỉ **HR** nhạy mạnh với prompt ($\chi^2=23,39$). |
| [`RestIFAI.md`](./md/RestIFAI.md) | Sinh REST API test tái sử dụng cho CI/CD (2xx & 4xx) | 5 benchmark (OhSome, FDIC...) + 2 microservice thực tế | Azure OpenAI GPT-4.1-mini | Phủ 128/134 ops trên OhSome; tìm ra nhiều lỗi nghiệp vụ trả nhầm `200 OK` thay vì `400` mà fuzzer `5xx` bỏ sót; chi phí token còn cao. |
| [`RestAPITesting.md`](./md/RestAPITesting.md) | Khắc phục ảo giác phụ thuộc bằng kiểm chứng thực thi | 16 REST APIs (413 ops, gồm 6 API GitLab & OhSome) | OpenAI GPT-4.1-mini (`temp=0`, 5 lần) | Đạt **92,3%** OC và **88,1%** workflow thành công; rẻ hơn RESTifAI **12 lần** (3,12 USD vs. 38,05 USD); nhấn mạnh `2xx` $\neq$ đúng logic nghiệp vụ. |
