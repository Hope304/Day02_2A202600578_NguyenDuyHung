
# 01 — Individual Problem Scan

0. Giới thiệu bối cảnh cá nhân
Tôi tên Hưng. Hiện là sinh viên ngành An toàn thông tin mới ra trường và đang sinh sống tại khu vực Mỹ Đình. Ở thời điểm hiện tại tôi tham gia chương trình AI thực chiến để tìm cơ hội việc làm.

Hoàn cảnh hiện tạo tạo ra 1 số áp lực: Khoảng cách di chuyể khá xa khoảnh 50km cả đi và về tương đương với 3 tiếng di chuyển lái xe mỗi ngày để tham gia chương trình. Bên cạnh đó nền tảng của tôi chủ yếu về chuyên ngành An toàn thông tin cũng như định hướng ban đầu của tôi chỉ là theo hướng DevSecOps nên khi tiếp cận đến các nội dung AI thực chiến tôi gặp 1 số khó khăn. Trong quá trình học tôi thấy các thông báo của chương trình xuất hiện ở nhiều kênh khác nhau nên cần phải kiểm tra liên tục. Tôi cũng thiếu thời gian buổi tối để bổ sung thêm kiến thức do sau khi di chuyển về tối cần phải tham gia các workshop và điều quan trọng là về việc không có kinh phí để thực hiện call API

---
1. Bảng scan vấn đề cá nhân

| # | Lăng kính | Problem quan sát được | Ai đang đau? | Dấu hiệu thật |
|---|---|---|---|---|
| 1 | Tốn thời gian | Mỗi ngày phải di chuyển khoảng 50km để tham gia chương trình AI thực chiến, mất gần 3 tiếng/ngày | Học viên tham gia chương trình trực tiếp ở xa điểm học | Thời gian ngủ giảm, ít thời gian ôn bài, thường về muộn và thiếu năng lượng |
| 2 |Quá tải lịch trình | Cần cân bằng giữa học AI, workshop buổi tối, tự học | Sinh viên mới ra trường hoặc chuyển ngành sang AI | Có nhiều task song song, deadline dồn, khó duy trì consistency |
| 3 | Khoảng cách nền tảng kiến thức | Nền tảng hiện tại là An toàn thông tin/DevSecOps nên gặp khó khi học AI thưc chiến | Người học chuyển từ ngành khác sang AI | khái niệm như embedding, vector database, RAG, fine-tuning |
| 4 | Thông tin bị phân tán | Thông báo và tài liệu xuất hiện ở nhiều nền tảng khác nhau | Học viên chương trình AI thực chiến | Phải kiểm tra nhiều app liên tục, dễ bỏ sót deadline hoặc workshop |
| 5 | Thiếu thời gian tự học buổi tối |Sau khi di chuyển về nhà thường mệt nên khó học thêm | Người vừa học vừa phải di chuyển xa | Hiệu suất học giảm mạnh vào buổi tối |
| 6 | Áp lực tài chính khi dùng API | Không có đủ kinh phí để gọi API thường xuyên phục vụ việc học và thực hành | Sinh viên hoặc fresher học AI | Giới hạn số lần test model, khó build project thực tế |

---
1. Chọn Top 3 problems

| Rank | Problem | Vì sao chọn | Điều còn chưa chắc |
|---|---|---|---|
| 1 | Di chuyển xa mỗi ngày| Tốn nhiều thời gian và năng lượng nhất | có thể tối ưu bằng phương tiện công cộng |
| 2 | Thiếu nền tảng AI | Ảnh hưởng trực tiếp tốc độ học | Nên học hướng nào trước |
| 3 | Thiếu kinh phí API | Hạn chế thực hành project thực tế | Sử dụng các model miễn phí |

## Problem Card #1 —Di chuyển xa mỗi ngày

**Problem 1 câu:**  
Mỗi ngày phải di chuyển gần 50km để tham gia chương trình AI thực chiến, mất gần 3 tiếng/ngày.

**Actor:**  
Học viên tham gia chương trình AI thực chiến ở xa trung tâm.

**Thời điểm / bối cảnh:**  
Di chuyển mỗi ngày để tham gia học trực tiếp.

**Current workflow:**

```text
1.Chuẩn bị đi học buổi sáng
2.Di chuyển gần 25km đến nơi học
3.Tham gia lớp/workshop
4.Di chuyển về nhà
5.Tiếp tục workshop hoặc tự học buổi tối
```

**Bottleneck:**  
Mất gần 3 tiếng/ngày cho việc di chuyển

**Impact:**  
Hiệu suất học giảm vào buổi tối và khó duy trì lâu dài.

**Success metric:**  
Giảm tổng thời gian từ 90 phút xuống dưới 30 phút, không tăng số câu CEO/EM phải hỏi lại.

**Non-AI alternative:**  
Di chuyển bằng phương tiện công cộng hoặc tối ưu lịch trình

**AI hypothesis:**  
AI có thể hỗ trợ audio summary hoặc tóm tắt bài học trong lúc di chuyển.

**Quick gut:**  
No AI / process fix.

### Draft current workflow

```text
CURRENT STATE

[Di chuyển]
→ [Học]
→ [Di chuyển về]
→ [Mệt]
→ [Ít thời gian tự học]
```

### Draft future workflow

```text
FUTURE STATE

[Hybrid learning]
→ [AI summary]
→ [Tăng thời gian học]

```

## Problem Card #2 — Thiếu nền tảng AI

**Problem 1 câu:**  
Nền tảng chủ yếu là An toàn thông tin nên gặp khó khăn khi học AI thực chiến.

**Actor:**  
Sinh viên chuyển từ DevSecOps/Security sang AI.

**Thời điểm / bối cảnh:**  
Khi học LLM, RAG hoặc AI workflow.

**Current workflow:**

```text
1.Đọc tài liệu AI
2.Gặp khái niệm mới
3.Search thêm tài liệu
4.Xem video/documentation
5.Test code
6.Debug lỗi
```

**Bottleneck:**  
Mất nhiều thời gian để hiểu kiến thức nền.

**Impact:**  
Theo bài chậm và khó build project nhanh.

**Success metric:**  
Rút ngắn thời gian học và hiểu concept nhanh hơn.

**Non-AI alternative:**  
Học roadmap nền tảng trước.

**AI hypothesis:**  
AI tutor có thể giải thích theo hướng dễ hiểu và sát DevSecOps hơn.

**Quick gut:**  
Workflow.

### Draft current workflow

```text
CURRENT STATE

[Đọc docs]
→ [Search]
→ [Xem video]
→ [Test code]
→ [Debug]
→ [Mới hiểu]
```

### Draft future workflow

```text
FUTURE STATE

[AI explain]
→ [Ví dụ thực tế]
→ [Hands-on nhanh hơn]
→ [Review với mentor]
```
## Problem Card #3 — Thiếu kinh phí API

**Problem 1 câu:**  
Không có đủ kinh phí để gọi API thường xuyên phục vụ học và làm project.

**Actor:**  
Sinh viên/Fresher học AI.

**Thời điểm / bối cảnh:**  
Khi test model hoặc build project AI.

**Current workflow:**

```text
1.Chọn model/API
2.Test prompt
3.Theo dõi cost
4.Giảm số lần test
5.Giới hạn project
```
**Bottleneck:**  
Chi phí API cao so với khả năng tài chính.

**Impact:**  
Hạn chế thực hành và khó build project hoàn chỉnh.

**Success metric:**  
Giảm chi phí nhưng vẫn đủ để học và làm MVP.

**Non-AI alternative:**  
Dùng model free hoặc open-source.

**AI hypothesis:**  
Router có thể tự chọn model phù hợp để tối ưu cost.

**Quick gut:**  
Workflow.

### Draft current workflow

```text
CURRENT STATE

[Call API]
→ [Tốn cost]
→ [Giảm test]
→ [Project hạn chế]
```

### Draft future workflow

```text
FUTURE STATE

[Router chọn model]
→ [Model free/local]
→ [Giảm chi phí]
→ [Tăng khả năng thực hành]
```
---

## Card tôi muốn pitch nhất:

Problem Card #2 — Thiếu nền tảng AI

### Vì sao:

Đây là vấn đề ảnh hưởng trực tiếp nhất đến khả năng theo kịp chương trình AI thực chiến. Không chỉ riêng tôi mà nhiều người chuyển từ DevSecOps/Security sang AI cũng gặp khó khăn tương tự khi tiếp cận các khái niệm như LLM, RAG hay AI workflow.

Vấn đề này có tần suất xuất hiện hằng ngày, tác động lớn đến tốc độ học và có tiềm năng giải quyết bằng AI tutor hoặc workflow hỗ trợ học tập cá nhân hóa.

### Câu hỏi tôi muốn nhóm challenge:

* AI tutor có thực sự giúp người non-AI học nhanh hơn không?
* Làm sao đo được việc “hiểu bài nhanh hơn”?
* Workflow này có scale cho nhiều background khác nhau không?
* Phần nào nên để AI hỗ trợ và phần nào bắt buộc phải tự học?
* Có thể build MVP mà không tốn quá nhiều API cost không?
