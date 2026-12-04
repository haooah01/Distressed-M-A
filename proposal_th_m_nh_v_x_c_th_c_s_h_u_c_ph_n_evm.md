# ĐỀ XUẤT DỰ ÁN (PROJECT PROPOSAL)
## TRIỂN KHAI CƠ CHẾ XÁC THỰC CỔ PHẦN (EQUITY VERIFICATION MECHANISM - EVM) CHO HỆ SINH THÁI IONQ – ICISE – IFIRSE – VSAIQC – UTH

**Ngày lập:** 04/12/2026  
**Đối tượng áp dụng:** Mạng lưới các thực thể liên kết (IonQ, ICISE, IFIRSE, VSAIQC, UTH)  
**Trạng thái:** Đề xuất triển khai (Draft Proposal)

---

### 1. BỐI CẢNH VÀ VẤN ĐỀ CẦN GIẢI QUYẾT (PROBLEM STATEMENT)

Trong các hệ sinh thái đổi mới sáng tạo, nghiên cứu khoa học và chuyển giao công nghệ xuyên biên giới (như mối liên kết giữa **IonQ** – doanh nghiệp điện toán lượng tử Hoa Kỳ, với các trung tâm nghiên cứu và đại học tại Việt Nam như **ICISE, IFIRSE, VSAIQC, UTH**), các hình thức hợp tác diễn ra rất đa dạng: từ tài trợ nghiên cứu, hợp tác chiến lược, liên doanh, đến đầu tư vốn cổ phần.

**Rủi ro hiện tại:**
* **Đánh đồng bản chất quan hệ:** Sự nhầm lẫn giữa *quan hệ hợp tác khoa học/chiến lược* (Strategic/Research Partnership) với *quan hệ sở hữu vốn* (Equity Ownership).
* **Nhiễu loạn thông tin:** Các thông cáo báo chí (PR) hoặc biên bản ghi nhớ (MOU) thường bị diễn giải sai thành cam kết đầu tư hoặc quyền sở hữu thực tế.
* **Thiếu tính minh bạch xuyên biên giới:** Khác biệt về hệ thống pháp lý (Hoa Kỳ vs. Việt Nam) khiến việc truy xuất chuỗi sở hữu gián tiếp (thông qua công ty con hoặc quỹ đầu tư) gặp nhiều khó khăn.

**Mục tiêu cốt lõi của dự án:**
Tách bạch hoàn toàn **Cơ chế Xác thực Cổ phần (EVM)** khỏi cơ chế hình thành cổ phần. Dự án nhằm cung cấp bằng chứng thực tế, khách quan và có giá trị kiểm chứng để trả lời 4 câu hỏi cốt lõi cho từng cặp thực thể $(A, B)$:
1. $A$ có thực sự sở hữu cổ phần/vốn góp tại $B$ không?
2. Tỷ lệ sở hữu và quyền biểu quyết/kinh tế cụ thể là bao nhiêu?
3. Quyền sở hữu được thực hiện trực tiếp hay gián tiếp qua pháp nhân trung gian nào?
4. Trạng thái quyền sở hữu này tại thời điểm hiện tại ($t$) còn hiệu lực hay đã chấm dứt/pha loãng?

---

### 2. PHẠM VI CÔNG VIỆC (SCOPE OF WORK)

Dự án sẽ không đánh giá gộp toàn bộ mạng lưới mà thực hiện **kiểm toán độc lập từng cặp quan hệ (Pairwise Verification)** cho 5 thực thể mục tiêu:
1. **IonQ** (IonQ, Inc. và các công ty con/quỹ liên kết)
2. **ICISE** (Trung tâm Quốc tế Khoa học và Giáo dục Liên ngành)
3. **IFIRSE** (Viện Nghiên cứu Khoa học và Giáo dục Liên ngành)
4. **VSAIQC** (Trung tâm/Viện nghiên cứu liên quan đến AI và Lượng tử)
5. **UTH** (Trường Đại học Giao thông Vận tải TP.HCM / hoặc pháp nhân tương ứng)

**Ma trận kiểm tra:** Thiết lập và xử lý độc lập $\binom{5}{2} \times 2 = 20$ hồ sơ EVM có hướng ($A \rightarrow B$ và $B \rightarrow A$) trước khi tổng hợp thành bản đồ sở hữu vốn tổng thể.

---

### 3. PHƯƠNG PHÁP LUẬN VÀ KIẾN TRÚC KỸ THUẬT (METHODOLOGY)

Hệ thống vận hành dựa trên nguyên tắc phân tách 3 lớp độc lập:
* **Layer 1 (Relationship):** Xác nhận sự tồn tại của tương tác thực tế.
* **Layer 2 (Transaction):** Xác nhận có sự dịch chuyển dòng vốn hoặc phát hành công cụ vốn.
* **Layer 3 (Ownership):** Xác nhận quyền đứng tên hợp pháp hoặc quyền sở hữu hưởng lợi (UBO).

#### 3.1. Quy trình 8 bước xác thực chuẩn hóa (8-Pillar Verification)
Mỗi cặp $(A \rightarrow B)$ phải đi qua 8 cổng kiểm soát dữ liệu:
1. **Entity Identification ($I$):** Định danh pháp lý chính xác (Tên đăng ký, Mã số doanh nghiệp/thuế, Quốc gia/Vùng lãnh thổ). Phân biệt rõ thực thể phi lợi nhuận/công lập (không có cổ phần) với doanh nghiệp thương mại.
2. **Equity Instrument Identification ($G$):** Phân loại công cụ vốn (Cổ phần phổ thông, Cổ phần ưu đãi, Phần vốn góp, Chứng khoán chuyển đổi...).
3. **Transaction Verification ($T$):** Xác minh sự kiện phát sinh vốn (Góp vốn thành lập, Phát hành mới, Chuyển nhượng, M&A).
4. **Legal Document Verification ($L$):** Kiểm tra tính hợp pháp qua hợp đồng (SPA, SSA), Điều lệ công ty, Nghị quyết HĐQT/ĐHĐCĐ.
5. **Ownership Record Verification ($R$):** Đối chiếu Sổ đăng ký cổ đông, Giấy chứng nhận đăng ký doanh nghiệp (ERC), hoặc hồ sơ lưu ký (SEC filings đối với công ty đại chúng như IonQ).
6. **Ownership Quantification:** Tính toán số lượng cổ phần, tỷ lệ sở hữu (%), quyền biểu quyết và quyền lợi kinh tế.
7. **Ownership Chain Verification ($C$):** Truy vết sở hữu trực tiếp hoặc gián tiếp qua các công ty vỏ bọc (SPV), công ty con để tìm ra Chủ sở hữu hưởng lợi cuối cùng (UBO).
8. **Current Status Verification ($S$):** Xác định trạng thái hiệu lực tại thời điểm kiểm tra (Đang hoạt động, Bị pha loãng, Đã chuyển nhượng, Đã thoái vốn).

#### 3.2. Thang đo bằng chứng (Evidence Hierarchy E0 – E7)
Dữ liệu thu thập được phân loại nghiêm ngặt theo mức độ tin cậy:
* **Nhóm Manh mối & Cam kết (Chưa đủ chứng minh sở hữu):** `E0` (Báo chí) $\rightarrow$ `E1` (Thông cáo hợp tác/MOU) $\rightarrow$ `E2` (Ý định đầu tư) $\rightarrow$ `E3` (Hợp đồng đầu tư đã ký).
* **Nhóm Xác thực Giao dịch & Sở hữu:** `E4` (Chứng từ chuyển tiền/góp vốn) $\rightarrow$ `E5` (Hồ sơ phát hành/chuyển nhượng) $\rightarrow$ `E6` (Sổ cổ đông/Hồ sơ lưu ký) $\rightarrow$ `E7` (Đối chiếu chéo hồ sơ pháp lý độc lập).

#### 3.3. Logic điều kiện xác thực (Verification Logic)
Hệ thống áp dụng toán tử logic để gán nhãn trạng thái cuối cùng, tuyệt đối không suy diễn:
* **Xác thực sở hữu trực tiếp:** $EV_{direct}(A,B,t) = I \land G \land T \land L \land R \land S$
* **Xác thực sở hữu gián tiếp:** $EV_{indirect}(A,B,t) = I \land G \land T \land L \land R \land C \land S$

---

### 4. SẢN PHẨM BÀN GIAO (DELIVERABLES)

Sau khi hoàn thành dự án, nhóm thực hiện sẽ bàn giao bộ hồ sơ chuẩn hóa bao gồm:

1. **Bộ 20 Hồ sơ Xác thực Độc lập (EVM Records):**
   Dữ liệu cấu trúc định dạng JSON/Database cho từng cặp quan hệ, tuân thủ chuẩn mã hóa từ `V0` (Unverified) đến `V9` (Inconclusive).
   *(Ví dụ: Nếu IonQ và ICISE chỉ ký thỏa thuận hợp tác nghiên cứu, hồ sơ sẽ được chốt ở mã `V1 - Relationship Only`, loại bỏ hoàn toàn khỏi bản đồ sở hữu vốn).*

2. **Kho lưu trữ Bằng chứng Pháp lý (Verified Evidence Repository):**
   Tập hợp các tài liệu gốc (SEC Filings của IonQ, Dữ liệu Cổng thông tin Quốc gia về Đăng ký Doanh nghiệp Việt Nam, Quyết định thành lập các viện/trung tâm) được gắn thẻ cấp độ từ `E0` đến `E7`.

3. **Báo cáo Phân tích Cấu trúc Pháp lý & Rủi ro (Legal Structure & Anomaly Report):**
   Làm rõ bản chất pháp nhân của từng đơn vị (ví dụ: đơn vị sự nghiệp công lập, tổ chức khoa học công nghệ trực thuộc hội, hay công ty cổ phần) để chỉ ra các rào cản pháp lý trong việc phát hành/nắm giữ cổ phần.

4. **Bản đồ Mạng lưới Sở hữu Vốn (Verified Equity Graph):**
   Sơ đồ trực quan hóa **chỉ bao gồm** các liên kết đạt chuẩn từ `V5` (Ownership Recorded) trở lên, thể hiện rõ tỷ lệ nắm giữ và dòng chảy vốn thực tế.

---

### 5. LỘ TRÌNH TRIỂN KHAI DỰ KIẾN (TIMELINE)

Dự án được chia thành 4 giai đoạn trong vòng **4 tuần**:

| Giai đoạn | Nội dung công việc chính | Thời gian | Đầu ra (Milestone) |
| :--- | :--- | :--- | :--- |
| **Giai đoạn 1: Định danh & Thu thập** | Xác định tư cách pháp nhân ($I$) của 5 thực thể; rà soát dữ liệu công khai (SEC, Cổng thông tin DN, báo cáo tài chính). | Tuần 1 | Danh mục định danh pháp lý & Kho dữ liệu thô (`E0–E6`). |
| **Giai đoạn 2: Sàng lọc & Phân loại** | Chạy dữ liệu qua Decision Engine; tách biệt các quan hệ hợp tác thuần túy (`V1`) khỏi các giao dịch có yếu tố vốn (`V2–V4`). | Tuần 2 | Bảng phân loại sơ bộ 20 cặp quan hệ. |
| **Giai đoạn 3: Thẩm định chéo (E7)** | Truy xuất hồ sơ lưu ký, sổ cổ đông, chuỗi công ty con ($C$) và kiểm tra trạng thái hiệu lực hiện tại ($S$). | Tuần 3 | Bộ 20 file JSON EVM Record hoàn chỉnh. |
| **Giai đoạn 4: Tổng hợp & Báo cáo** | Xây dựng biểu đồ mạng lưới sở hữu thực tế; viết báo cáo phân tích và bàn giao hệ thống. | Tuần 4 | Báo cáo tổng kết & Verified Equity Graph. |

---

### 6. NGUYÊN TẮC CAM KẾT (GOVERNANCE & COMPLIANCE)

* **Tính khách quan tuyệt đối:** Không sử dụng thông tin truyền thông hoặc phát ngôn bên lề làm căn cứ xác nhận sở hữu. Mọi kết luận `V6 - Ownership Verified` đều phải truy xuất ngược được đến tài liệu cấp `E6` hoặc `E7`.
* **Bảo mật thông tin:** Các tài liệu nội bộ (nếu được cung cấp trong quá trình thẩm định như Sổ cổ đông, Hợp đồng SPA) sẽ được mã hóa và tuân thủ nghiêm ngặt thỏa thuận bảo mật (NDA).
* **Khả năng mở rộng:** Kiến trúc dữ liệu JSON được thiết kế sẵn sàng để tích hợp thêm các pháp nhân mới trong hệ sinh thái công nghệ lượng tử và AI tại Việt Nam trong tương lai.