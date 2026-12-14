# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Đức Trọng
Mã sinh viên: 2A202603644

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

**Kết quả tự chấm:** `pytest -q` → 55 passed.
**File kết quả:** `cost_ledger.txt` (bài 1), `showback.md` (bài 2), `pareto.csv` (bài 3), `gate_results.txt` (bài 7, cả 4 ứng viên).

## Bài 1 · Unit economics

1. **Per call:** Haiku $0.0005, Sonnet $0.0100, nên B rẻ hơn A **20 lần**. **Per resolved ticket:** B $0.6486, A $0.1652, nên B đắt hơn A **3.9 lần**. Phần lớn cost của B là **human escalation**: 30 ticket × $1.50 = $45.00 trên tổng $45.40 (99.1%). Model call chỉ tốn $0.20 và tool $0.20.
2. Gọi h là chi phí escalation mỗi ticket. Cost per resolved của A là (3.2 + 8h)/92, của B là (0.4 + 30h)/70. Hai bên bằng nhau khi 70(3.2 + 8h) = 92(0.4 + 30h), tức h = 187.2/2200 ≈ **$0.085/ticket**. Tại điểm đó cả hai cùng ≈ $0.0422/resolved. Nếu h dưới $0.085 thì B rẻ hơn, trên mức đó thì A rẻ hơn. Vài phút làm việc của nhân viên CSKH đã vượt xa $0.085, nên với chi phí thực tế A luôn thắng.
3. Đo "per token" hay "per call" chỉ nhìn hoá đơn LLM, nên bỏ qua ba thứ:
   - Số call mỗi ticket: B cần 4 call vì retry, A chỉ cần 3.
   - Tỉ lệ giải quyết: 70% so với 92%.
   - Chi phí ngoài hoá đơn LLM, đặc biệt là người xử lý ticket thất bại.

   Chuyển sang Haiku làm dashboard LLM giảm 20 lần, nhưng chi phí thật chuyển sang lương đội CSKH, nơi dashboard không nhìn thấy. Đo "requests served" còn tệ hơn: agent càng loop và retry thì số request càng tăng, trông như phục vụ được nhiều hơn trong khi thực ra kém hiệu quả hơn. Chỉ số phải gắn với kết quả, tức cost per resolved ticket.

## Bài 2 · Visibility & attribution

1. Showback prod cho thấy **acme** tốn nhất: $0.1320 (40.8%). Tiếp theo là lawfirm $0.1160 (35.8%) và startup_x $0.0487 (15.1%). Tuy vậy câu trả lời này chưa chắc chắn:
   - Nhóm `(untagged)` có $0.0270 (8.3%, chính là req-012: không có tag tenant, `team_id` null). Con số này **lớn hơn khoảng cách giữa acme và lawfirm** ($0.0160). Nếu khoản đó thuộc lawfirm thì lawfirm lên $0.1430 và vượt acme. Vì vậy phải truy ra req-012 thuộc tenant nào trước khi trả lời CFO.
   - Report đã loại dev/staging. Nếu không lọc env thì `internal` sẽ đứng đầu, vì riêng req-006 chạy ở dev đã tốn $0.15.
2. Luật ở gateway: **tự điền tag từ danh tính của request trước, rồi mới kiểm tra**, thay vì trông vào client tự gửi tag.
   - `user_id` lấy từ JWT hoặc API key. Luồng ẩn danh (như faq_bot của req-007) nhận giá trị `anonymous` thay vì null.
   - Tenant lấy từ mapping virtual key → team. Không cấp key nào có `team_id` null (trường hợp req-012).
   - `feature` lấy từ key hoặc route riêng của từng feature (trường hợp req-008).

   Request prod vẫn thiếu tag sau bước tự điền thì trả lỗi 400. Để không chặn nhầm request hợp lệ, triển khai qua hai pha: 1–2 tuần đầu chỉ cảnh báo và đếm lỗi theo service, sửa các client bị bắt, rồi mới bật chặn. Dev/staging chỉ cảnh báo.
3. Bắt đầu bằng **showback**, vì dữ liệu attribution chưa đủ tin cậy để thu tiền: 5.8% spend prod thiếu tag bắt buộc, 8.3% không xác định được tenant, và tenant của req-010 phải suy ra từ `team_id`. **Rủi ro:** showback không kéo theo hậu quả tài chính, nên tenant dùng nhiều (ví dụ lawfirm chạy Opus cho contract_review) có thể tiếp tục ăn vào margin mà không ai phải hành động. Để giảm rủi ro: đặt budget và alert theo tenant, và hẹn mốc chuyển sang chargeback khi untagged dưới 1% liên tục.

## Bài 3 · Routing & cascade theo Pareto

1. Với gate 90%, ngưỡng được chọn là **0.6**: escalation 17.4%, resolution 90.5%, $0.00199/resolved. Gọi thẳng Sonnet tốn $0.00819/resolved, nên cascade **tiết kiệm 75.6%**. Cái giá phải trả là resolution giảm từ 98.3% xuống 90.5%, tức thêm 78 ticket không giải quyết được trên mỗi 1000 ticket. Với `human_cost_usd = 0`, phần này không bị tính tiền.
2. Với `human_cost_usd = 1.5`, ngưỡng tối ưu dịch lên **1.0** (escalate 100%), cost $0.03454/resolved. Ngưỡng này vẫn **đắt hơn gọi thẳng Sonnet 1.2%** ($0.03413). Pareto frontier co lại chỉ còn một điểm th = 1.0. Lý do: mỗi ticket thất bại tốn $1.50, gần 190 lần một call Sonnet (~$0.008). Với mỗi ticket Haiku làm sai mà Sonnet làm đúng, ta mất $1.50 để tiết kiệm $0.008. Vì vậy escalate càng nhiều càng có lợi, và tốt nhất là bỏ cascade, gọi thẳng Sonnet. Ngưỡng 0.6 chỉ đúng khi bỏ qua chi phí người xử lý.
3. Trong bảng quét bước 0.1, chỉ **ngưỡng 1.0** đắt hơn gọi thẳng Sonnet: $0.00860 so với $0.00819 (+5%). Quét mịn từ 0.90 đến 1.00 cho thấy cascade bắt đầu đắt hơn từ **ngưỡng 0.98** (escalation 96%). Cơ chế "trả cả hai lần call":
   - Mọi ticket đều trả một call Haiku, bằng khoảng 5% giá một call Sonnet.
   - Ticket nào escalate trả thêm nguyên một call Sonnet.
   - Tính theo đơn vị "một call Sonnet", cascade tốn khoảng 0.05 + e, với e là escalation rate. Vậy cascade lỗ khi e > 95%.

   Ở th = 1.0, resolution bằng đúng Sonnet (98.3%) vì mọi câu trả lời đều do Sonnet đưa ra, nhưng vẫn trả thêm 5% tiền Haiku vô ích.
4. Trước khi đưa ngưỡng vào production cần kiểm thêm:
   - **Confidence có đáng tin trên traffic thật không:** tập eval là giả lập (70% dễ, 30% khó). Cần đo xem confidence của Haiku có thực sự tương quan với đúng/sai trên phân phối thật.
   - **Biên an toàn thống kê:** 90.5% chỉ cao hơn gate 0.5 điểm. Với n = 1000, sai số chuẩn ≈ 0.93 điểm, khoảng tin cậy 95% là 88.7–92.3%. Ngưỡng 0.6 có thể rớt gate trên dữ liệu thật, nên chọn 0.7 (93.8%) hoặc eval trên tập lớn hơn.
   - **Kết quả theo từng nhóm:** đo resolution theo feature, tenant và ngôn ngữ. Trung bình 90% có thể che một nhóm chỉ đạt 60%.
   - **Latency:** ticket escalate chạy hai call nối tiếp. Ở bài 7, cascade có p95 latency 3900 ms, sát SLO 4000 ms.
   - **Chi phí đầy đủ:** đưa human cost vào hàm mục tiêu (xem câu 2).
   - **Triển khai an toàn:** chạy shadow hoặc canary, theo dõi CSAT và tỉ lệ mở lại ticket, có rollback tự động.

## Bài 4 · Prompt caching

1. Hit rate hoà vốn là h = (w − 1)/(w − r). Với Sonnet: **TTL 5 phút là 20.8%**, **TTL 1 giờ là 51.3%** (Haiku: 21.7% và 52.6%). Ở cùng một hit rate, TTL 1 giờ luôn đắt hơn, vì write premium là 2 lần thay vì 1.25 lần. Ví dụ ở h = 0.8: $0.01244 so với $0.01004 mỗi request. Chỉ nên trả thêm cho TTL 1 giờ khi nó **tăng hit rate đáng kể**, tức khi các request dùng chung prefix cách nhau hơn 5 phút: ban đêm, tenant nhỏ, hoặc agent phải chờ tool hay người duyệt lâu. Điều kiện cụ thể là h₁ₕ > (0.75 + 1.20·h₅ₘ)/1.95. Ví dụ: nếu TTL 5 phút chỉ đạt 20% hit thì TTL 1 giờ phải đạt trên 50.8% mới có lời.
2. Prefix cache khớp từ token đầu tiên. Order ID khác nhau ở mỗi request, nên khi đặt ở đầu prompt, khoá cache khác ngay từ segment đầu. Kết quả là chỉ những đơn lặp lại (A1, B2) mới hit: **2 hit / 8 miss**, so với 9 hit / 1 miss khi đặt phần ổn định trước. Breakpoint vẫn nằm sau segment thứ 4, nên mỗi lần miss vẫn **ghi** khoảng 8,020 token vào cache với hệ số 1.25. Ta trả write premium cho những entry gần như không bao giờ được đọc lại. Hit rate 20% thấp hơn mức hoà vốn 20.8%, nên cost là $0.02156/request, đắt hơn không cache ($0.0214). Với traffic thật, order ID gần như không lặp, h tiến về 0 và cost lên $0.0254 (+19%). Điều này khớp với ứng viên ở bài 7 (+11% cost).
3. Sau khi cache với hit 80%, output (500 token × $10/MTok = $0.005) chiếm khoảng **50%** của $0.01004. Phần prefix đọc từ cache chỉ còn $0.00064. Đòn bẩy tiếp theo là **giảm cost output**:
   - Giới hạn độ dài trả lời: yêu cầu trả lời ngắn gọn, đặt `max_tokens`, dùng structured output, giới hạn budget reasoning.
   - Route câu hỏi dễ sang Haiku, có giá output rẻ hơn 20 lần (bài 3).
   - Dùng Batch API (giảm 50%) cho tác vụ không cần realtime.
4. (tuỳ chọn) Chưa thực hiện: cần chạy llama.cpp trên máy.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0.85, có 8 hit thì 7 là false hit, tức **false-hit rate 88%**. Hit đúng duy nhất là cặp "giao hàng vào chủ nhật". Hậu quả cho khách hàng:
   - Khách hỏi về đơn #48291 nhận trạng thái, hoàn tiền hay địa chỉ của đơn #48213.
   - Khách hỏi theo số điện thoại nhận danh sách đơn hàng của **người khác**, tức rò rỉ dữ liệu cá nhân.
   - Câu hỏi về mã SALE20 được trả lời bằng thông tin của SALE50, dẫn tới áp mã sai và khiếu nại.

   Câu trả lời sai nhưng trông rất chắc chắn, và vì không tốn LLM call nào nên cũng không để lại dấu vết trong log chi phí.
2. Ở ngưỡng 0.95 thì không còn hit nào: hết false hit nhưng cache cũng vô dụng, vì paraphrase cao nhất chỉ đạt 0.924. **Không ngưỡng nào tách được hai nhóm:** near-miss cao nhất (SALE50/SALE20, 0.930) còn cao hơn mọi paraphrase. 7/8 cặp near-miss có similarity ≥ 0.89, trong khi 6/8 cặp paraphrase dưới 0.83. Similarity chỉ đo mức trùng bề mặt, không biết phần khác nhau (mã đơn) có quyết định đáp án hay không. Một chữ số khác nhau làm đổi đáp án nhưng gần như không làm đổi vector.
3. Entity guard chỉ bắt được khác biệt **có chứa chữ số**. Nó bỏ sót:
   - Phủ định: "Đơn này hủy **được** không?" và "Đơn này **không** hủy được à?"
   - Ngày giờ và số lượng viết bằng chữ: "giao **thứ hai**" và "giao **thứ ba**", "hôm nay" và "ngày mai", "**hai** món" và "**ba** món".
   - Thực thể không có số: tỉnh thành ("phí ship **Hà Nội**" và "**Đà Nẵng**"), tên sản phẩm, màu, size chữ.
   - Ngữ cảnh người hỏi: hai khách khác nhau cùng hỏi "Đơn **của tôi** đang ở đâu?". Câu chữ giống hệt (similarity 1.0), tập entity cùng rỗng, nhưng đáp án khác nhau. Phải tách cache theo user/tenant, hoặc không cache các câu hỏi phụ thuộc người hỏi.
   - Đáp án thay đổi theo thời gian: giá, tồn kho, khuyến mãi hết hạn. Loại này cần TTL.
4. (tuỳ chọn) Đã đo bằng `gemini-embedding-001`. Paraphrase tăng mạnh: trung bình từ 0.75 (trigram) lên **0.963** (thấp nhất 0.930). Near-miss chỉ có trung bình **0.908** (từ 0.860 đến 0.950). Vậy bẫy **nhẹ đi** về mức độ: hai nhóm đã tách ra khá rõ. Nhưng bẫy **không biến mất**:
   - Ở ngưỡng 0.85 (ngưỡng trong `semantic_cache.py`), cả 16 cặp đều hit, 8 false hit, tức false-hit rate **50%**. Mọi câu hỏi về đơn hàng, số điện thoại hay mã giảm giá đều nhận câu trả lời của người khác.
   - Hai nhóm vẫn chồng lên nhau: near-miss cao nhất ("Hủy đơn #55501/#55510", 0.950) ngang paraphrase "trả góp" (0.950) và cao hơn 3 paraphrase khác. Muốn hết false hit phải đặt ngưỡng ≥ 0.95, khi đó chỉ còn 5/8 paraphrase hit. Ở 0.94 vẫn còn 2 false hit.
   - Entity guard cho kết quả tốt nhất: ở mọi ngưỡng ≤ 0.92 có **8/8 paraphrase hit và 0 false hit**.

   Kết luận: embedding tốt hơn giúp tìm đúng paraphrase, nhưng không phân biệt được "khác một chữ số thì khác đáp án". Vẫn cần entity guard (hoặc tách cache theo entity/người dùng) chứ không thể chỉ dựa vào ngưỡng.

## Bài 6 · Log sampling

1. Volume giảm từ 50,000 xuống 8,538 log, tức **5.9 lần**, và vẫn giữ đủ 98/98 log ERROR. Với 1M log/ngày, mỗi log 4 KB, cost log giảm từ $2.10 xuống $0.36/ngày (−83%). Mức giảm thấp hơn "10–100 lần" của slide vì hai lý do:
   - **Rất nhiều trace phải giữ toàn bộ:** 567 trace (11.3%) rơi vào luật giữ 100%: 272 trace có WARN, 98 có ERROR, 176 chậm hơn 10s, 45 tốn hơn $1 (có trùng nhau). Chúng sinh ra 5,670 log, bằng **66%** lượng log được giữ. Dữ liệu giả lập có tỉ lệ bất thường cao hơn production nhiều.
   - **Trần của policy thấp:** kể cả không có luật tail, policy chỉ giảm được tối đa 15.6 lần, vì INFO chiếm 6/10 log mà vẫn được giữ 10%.

   Mức 10–100 lần giả định production ít lỗi và log DEBUG/verbose chiếm phần lớn volume.
2. Dùng chung `bucket(trace_id)` thì quyết định giữ hay bỏ được áp cho **cả trace**. Trace được chọn có đủ mọi log INFO (nếu bucket < 1% thì đủ cả DEBUG), nên đọc lại được toàn bộ agent loop từ đầu đến cuối. Nếu tung đồng xu riêng cho từng log, gần như trace nào cũng chỉ còn vài log rải rác và thiếu ngẫu nhiên một số bước: vẫn tốn tiền lưu mà không debug được. Thêm nữa, hash cho kết quả cố định, nên gateway, tool và agent cùng tự tính ra một quyết định cho cùng `trace_id` mà không cần phối hợp với nhau.
3. Head sampling quyết định ngay khi trace **bắt đầu**, lúc chưa biết trace sẽ chậm, tốn tiền hay lỗi. Với tỉ lệ 10%, nó chỉ giữ được khoảng 18 trong 176 trace chậm và khoảng 4 trong 45 trace đắt. 90% còn lại bị bỏ, mà đó lại chính là những trace cần nhất khi điều tra latency và cost outlier, ví dụ một agent loop không dừng đốt $4. Tail sampling chờ trace kết thúc rồi mới quyết định, nên giữ được 100% những trace này.
4. Cách giữ được pattern của request bình thường mà không vỡ ngân sách:
   - **Ingest 100% nhưng chỉ index phần được sample.** Phí index ($1.70 cho 1M event) chiếm 81% cost log. Đưa toàn bộ log vào archive rẻ (chỉ tốn ingest, $0.40/ngày) và chỉ index 1/5.9 số log: tổng khoảng $0.40 + $0.29 = $0.69/ngày, vẫn rẻ hơn 3 lần so với $2.10. Khi cần xem pattern bình thường thì rehydrate từ archive.
   - **Giữ một mẫu nhỏ trace bình thường đầy đủ** (bucket < 1% đã giữ cả INFO lẫn DEBUG), và lấy mẫu theo từng feature/tenant để feature ít traffic cũng có mẫu.
   - **Tăng tỉ lệ sampling tạm thời qua config động có hạn,** ví dụ 50% cho feature X trong 24 giờ khi đang điều tra.
   - **Dùng metrics 100%** (counter, histogram cho latency, token, cost) để thấy pattern tổng thể. Log chỉ dùng để xem chi tiết.
   - **Thu nhỏ từng log:** không log nguyên prompt/response, giảm từ khoảng 4 KB xuống 1 KB mỗi log.

## Bài 7 · Cut-validation gate

Kết quả chạy (`gate_results.txt`): chỉ **cascade ngưỡng 0.6 PASS** (eval 0.905, p95 latency 3900 ms, p95 TTFT 700 ms, cost −76%). 100% Haiku, scale-to-zero và order ID lên đầu đều FAIL (exit code 1).

1. Ứng viên rẻ nhất là **100% Haiku 5.5**: $0.00049/resolved, −94%. Nó bị loại vì eval 0.818 thấp hơn mức tối thiểu 0.90 (`eval_below_min`), và giảm 0.102 so với baseline 0.92, vượt mức cho phép 0.02 (`eval_regression`). Latency và TTFT đều tốt, nhưng cứ khoảng 10 ticket lại có thêm 1 ticket trả lời sai. Bài 1 và bài 3 đã cho thấy chi phí của ticket thất bại (chuyển sang người xử lý) nhanh chóng xoá sạch khoản tiết kiệm token.
2. Scale-to-zero giữ nguyên eval 0.92, nhưng 2/20 request rơi vào cold start (latency 9,400–9,800 ms, TTFT 8,900–9,300 ms). Chúng đẩy p95 TTFT lên 8,900 ms, trong khi SLO là 800 ms. Đề xuất:
   - **Scale-to-one thay vì scale-to-zero:** ban đêm luôn giữ 1 replica nhỏ nhất chạy, chỉ tắt phần còn lại.
   - **Pre-warm theo lịch:** bật lại fleet khoảng 15 phút trước giờ traffic buổi sáng tăng.
   - **Fallback sang API hosted** (Haiku/Sonnet) cho những request đến đúng lúc replica đang khởi động.

   Phần lớn khoản tiết kiệm đến từ việc tắt gần hết GPU ban đêm. Một replica chỉ tốn một phần nhỏ, đổi lại cold start không còn chạm tới khách. Cần chạy lại gate với số liệu mới trước khi ship.
3. Mục đích duy nhất của một lần cắt là giảm cost, mà thay đổi nào cũng mang rủi ro. Một thay đổi không giảm cost thì chỉ có rủi ro mà không có lợi ích. Ứng viên order ID lên đầu có eval, latency và TTFT giống hệt baseline. Nếu không có kiểm tra `no_savings` thì gate sẽ cho PASS, trong khi cost per resolved thực ra **tăng 11%** ($0.0091 so với $0.00819), do trả write premium mà gần như không hit (bài 4). Gate phải kiểm chứng đúng điều mà thay đổi tuyên bố ("rẻ hơn"), không chỉ kiểm "không làm hỏng gì". Điều kiện dùng `>=`, nên cost bằng baseline cũng FAIL.
4. Gắn script vào ba chỗ:
   - **CI:** làm required status check cho mọi PR đổi cấu hình router/gateway (ngưỡng cascade, model, prompt template, cấu hình cache, autoscaling). Branch protection chặn merge khi exit code = 1.
   - **Pipeline deploy:** chạy lại gate trên số liệu từ canary/shadow traffic trước khi nâng từ canary lên 100%. Eval offline không thấy được cold start hay latency thật.
   - **Chạy định kỳ** hằng ngày hoặc hằng tuần trên dữ liệu production, để phát hiện drift sau khi ship.

   **Quyền override:** không thuộc về người viết thay đổi. Cần hai người duyệt: owner của SLO bị vi phạm (SRE cho latency/TTFT, product/quality owner cho eval) và FinOps lead cho `no_savings`. Mỗi lần override phải ghi lý do, có thời hạn (ví dụ 7 ngày) và có ticket theo dõi. Không nên override `eval_below_min` cho toàn bộ traffic, chỉ cho phép thử nghiệm giới hạn.

**Nhận xét thêm:** `cost_per_resolved` của ứng viên cascade ($0.00199) chưa tính chi phí người xử lý. Theo bài 3 câu 2, khi tính $1.50 cho mỗi ticket thất bại, cascade 0.6 tốn $0.159/resolved, gấp khoảng 4.7 lần baseline Sonnet ($0.034). Gate nên tính cost per resolved với chi phí đầy đủ, nếu không nó có thể cho PASS một lần cắt thực ra làm tăng tổng chi phí.
