# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Thanh Tùng
Mã sinh viên: 2A202603957

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. **So sánh B (Haiku) và A (Sonnet):**
   - **Per call:** B (`$0.0005/call`) rẻ hơn A (`$0.0100/call`) **20 lần**.
   - **Per resolved ticket:** B (`$0.6486/resolved ticket`, tức `45.40 / 70`) lại đắt hơn A (`$0.1652/resolved ticket`, tức `15.20 / 92`) khoảng **3.93 lần** (`3.9256×`).
   - **Thành phần chiếm phần lớn cost của B:** Chi phí escalate sang người (`human_escalation_cost_usd`) — chiếm `$45.00 / $45.40` ($\approx 99.1\%$), trong khi tiền LLM + tool chỉ tốn `$0.40`.

2. **Mức chi phí escalation $H$ để A và B hoà vốn per resolved ticket:**
   Giải phương trình tổng cost chia số ticket giải quyết được trên 100 ticket:

   $$\frac{3.20 + 8H}{92} = \frac{0.40 + 30H}{70} \implies 2200H = 187.2 \implies H \approx \$0.0851\text{/ticket}$$

   *(Tức là chỉ khi chi phí nhân sự xử lý mỗi ticket escalate rẻ xuống mức ~8.5 cent thì Haiku mới hoà vốn với Sonnet).*

3. **Vì sao đo theo "requests served" hay "per token" đánh lừa đội vận hành?**
   Chỉ nhìn đơn giá token/request sẽ bỏ qua: (a) số vòng lặp/retry nhiều hơn trên một ticket (Haiku gọi 4 call thay vì 3), và (b) tỉ lệ giải quyết thành công (resolution rate) thấp làm phát sinh chi phí xử lý thất bại/human escalation ở tầng nghiệp vụ. Thước đo đúng cho unit economics phải gắn với kết quả đầu ra có giá trị kinh doanh (**cost per resolved ticket**).

## Bài 2 · Visibility & attribution

1. **Tenant nào tốn nhất & ảnh hưởng của `(untagged)`:**
   - Báo cáo chỉ ra **`acme`** tốn nhất với **`$0.1320` (40.8%)**, theo sau là **`lawfirm`** với **`$0.1160` (35.8%)** và **`startup_x`** với **`$0.0487` (15.1%)**.
   - Tuy nhiên, phần **`(untagged)`** theo tenant (`req-012`) là **`$0.0270` (8.3%)** — lớn hơn khoảng cách giữa `acme` và `lawfirm` (`$0.1320 - $0.1160 = $0.0160`). Nếu trên `$0.0160` của khoản `(untagged)` này thực chất thuộc về `lawfirm` (tối đa lên tới `$0.1430`), thứ tự "tenant tốn nhất" sẽ đảo chiều sang `lawfirm`.

2. **Luật ở gateway để `untagged_share` về 0 mà không chặn nhầm request hợp lệ:**
   **Tự động suy xuất & bơm tag từ tầng xác thực ở Gateway:** Gắn `user_id` và `tenant` trực tiếp từ JWT / API key của client, lấy `model` từ request body, và cấp mỗi service/endpoint một API key gắn sẵn `feature` mặc định (kết hợp rollout 2 giai đoạn: *shadow/warn mode* ghi cảnh báo để các team bổ sung tag vào SDK trước, khi đạt 100% mới bật *hard-reject* cho request thiếu tag).

3. **Bắt đầu bằng showback hay chargeback? Nêu một rủi ro:**
   - **Nên bắt đầu bằng showback** vì dữ liệu phân bổ hiện chưa sạch hoàn toàn (8.3% spend prod chưa có `tenant`, 5.8% thiếu tag bắt buộc, phải fallback qua `team_id`). Thu tiền/trừ ngân sách ngay (*chargeback*) khi số liệu còn lỗ hổng sẽ làm mất niềm tin của các team/khách hàng.
   - **Rủi ro của showback:** Vì chỉ mang tính thông báo mà không trừ trực tiếp vào P&L/ngân sách, các team sản phẩm thiếu động lực tài chính để tối ưu prompt hoặc hạ cấp model (hiện tượng *tragedy of the commons*).

## Bài 3 · Routing & cascade theo Pareto

1. **Ngưỡng được chọn với gate 90% & mức tiết kiệm:**
   - Ngưỡng được chọn là **`0.6`** (`resolution_rate = 90.5%`, `escalation_rate = 17.4%`, `cost_per_resolved = $0.00199`).
   - So với gọi thẳng 100% Sonnet (`$0.00819/resolved`), ngưỡng `0.6` tiết kiệm **~75.6%** cost per resolved ticket (`(0.00819 - 0.00199) / 0.00819 ≈ 75.64%`; nếu tính theo tổng chi phí LLM thì giảm **77.6%**, từ `$8.0470` xuống `$1.8048`).

2. **Khi `human_cost_usd = 1.5`, ngưỡng tối ưu thay đổi thế nào và vì sao?**
   - Ngưỡng được chọn nhảy từ **`0.6` lên tận `1.0`** (escalate 100%, `resolution = 98.3%`, `cost_per_resolved = $0.03454`; trong khi ở `0.6` vọt lên `$0.15945/resolved`, và gọi thẳng Sonnet không qua Haiku là rẻ nhất ở mức `$0.03413/resolved`).
   - **Lý do:** Mỗi ticket trượt phải chuyển sang người tốn `$1.50`, đắt gấp ~187 lần chi phí gọi thêm Sonnet (`~$0.008/ticket`). Ở ngưỡng `0.6` có 95 ticket trượt (so với 17 ticket ở ngưỡng `1.0`), làm phát sinh thêm `78 × $1.50 = $117.00` phí nhân sự — nuốt trọn khoản `$6.64` tiền token tiết kiệm được. Khi chi phí xử lý thất bại quá đắt so với giá token, chiến lược tối ưu là đẩy ngưỡng lên tối đa để tối đa hoá `resolution_rate`.

3. **Ở ngưỡng nào cascade đắt hơn gọi thẳng Sonnet? Giải thích:**
   - Ở ngưỡng **`1.0`** (`cost_per_resolved = $0.00860` và `total_cost = $8.4493`, đắt hơn ~5% so với gọi thẳng Sonnet là `$0.00819` và `$8.0470`).
   - **Giải thích:** Vì mọi ticket có `small_confidence <= 0.99 < 1.0`, cả 100% ticket đều bị escalate và phải **trả cả hai lần call** (tốn toàn bộ `$0.4023` tiền gọi thử Haiku vô ích cộng với `$8.0470` tiền gọi lại Sonnet), trong khi chất lượng cuối cùng vẫn chỉ bằng gọi thẳng Sonnet (`98.3%`).

4. **Trước khi đưa ngưỡng từ tập eval giả lập vào production, cần kiểm thêm gì?**
   - **Hiệu chuẩn độ tự tin (*Confidence calibration*):** Model nhỏ trong thực tế hay "tự tin sai" (*overconfident hallucination*), nên cần đo trên dữ liệu log thật xem điểm confidence có tương quan thực sự với độ chính xác không.
   - **Độ trễ (*p95/p99 latency & TTFT*):** Các ticket bị escalate phải chịu độ trễ nối tiếp của 2 lần gọi (Haiku + Sonnet), cần kiểm tra xem có vi phạm SLO latency không.
   - **Phân phối dữ liệu & drift:** Tỉ lệ ticket dễ/khó ngoài thực tế có thể khác mức giả lập 70/30 và thay đổi theo thời gian (cần *shadow mode* / *canary* + theo dõi chất lượng liên tục).

## Bài 4 · Prompt caching

1. **Hit rate hoà vốn (TTL 5m vs 1h) & khi nào nên dùng TTL 1 giờ:**
   - Trên Sonnet 5.5, hit rate hoà vốn với **TTL 5 phút** là **`20.8%`** (`0.25 / 1.20`), còn với **TTL 1 giờ** là **`51.3%`** (`1.0 / 1.95`).
   - **Khi nào nên trả thêm cho TTL 1 giờ:** Khi lưu lượng có khoảng nghỉ giữa các lượt gọi dài hơn 5 phút nhưng lặp lại nhiều lần trong vòng 1 giờ (ví dụ: người dùng đọc tài liệu dài/code review mất 10–25 phút mới hỏi tiếp trên cùng context, hoặc job định kỳ chạy mỗi 15 phút). Khi đó TTL 5m sẽ bị hết hạn liên tục (`hit rate ≈ 0%`), còn TTL 1h giữ được cache sống và sinh lời miễn là hit rate thực tế vượt ngưỡng hoà vốn (`> 51.3%` và đủ bù chênh lệch phí ghi `2.0×` so với `1.25×`).

2. **Vì sao layout "order ID lên đầu" làm hit rate gần về 0 mà vẫn phải trả write premium?**
   - Prefix cache dựa trên việc tái sử dụng KV-cache theo cơ chế causal attention nên yêu cầu khớp chính xác từng token tính từ đầu prompt. Khi đặt thông tin biến thiên (`Mã đơn: {order_id}`) ở đầu mà vẫn đánh dấu cache breakpoint ở sau phần tĩnh (`breakpoint = 4`), mọi mã đơn mới đều làm thay đổi prefix ngay từ segment đầu tiên (`shared_prefix_tokens = 0`) $\implies$ gây cache miss (trong tập mẫu bị 8 miss / 10 request, thực tế với mã đơn ngẫu nhiên hit rate tiến về 0%). Mỗi lần miss, provider vẫn ghi toàn bộ prefix mới vào cache và thu write premium (`1.25×` với 5m hoặc `2.0×` với 1h), khiến chi phí đắt hơn cả khi không bật cache.

3. **Sau khi cache (hit 80%), output chiếm bao nhiêu phần cost & đòn bẩy tiếp theo là gì?**
   - Khi cache hit 80%, tổng cost 1 request giảm còn **`$0.01004`**, trong đó phần output (`500 tokens × $10/MTok = $0.00500`) chiếm **`49.8%`** (~50%, gần một nửa tổng cost) — tăng mạnh về tỉ trọng so với mức `23.4%` (`$0.0050 / $0.0214`) trước khi cache.
   - **Đòn bẩy tiếp theo:** Vì tiền input đã được nén xuống rất rẻ, trọng tâm phải chuyển sang giảm chi phí output & model tier:
     1. Kiểm soát độ dài output / reasoning tokens (yêu cầu trả lời ngắn gọn, schema JSON tối giản, giới hạn `max_tokens` / thinking budget).
     2. Model routing / cascade (đẩy tác vụ dễ sang Haiku 5.5 để giảm 20× đơn giá output từ `$10/MTok` xuống `$0.50/MTok`).
     3. Dùng Batch API (giảm thêm 50% trên cả output) cho các workload bất đồng bộ.

4. **Trên llama.cpp (KV-cache slot reuse):**
   Đặt prefix ổn định lên đầu giúp tái sử dụng trực tiếp KV-cache đã prefill nên giảm mạnh **TTFT** (*Time-To-First-Token*) tỷ lệ thuận với độ dài prefix (8,000 token không phải prefill lại), trong khi đặt `order_id` lên đầu buộc động cơ phải tính lại toàn bộ prefill ở mọi đơn mới nên TTFT cao tương đương không cache.

## Bài 5 · Semantic-cache trap

1. **Ở ngưỡng `0.85`, false-hit rate là bao nhiêu & hậu quả cho khách hàng:**
   - Ở ngưỡng `0.85`, `false_hit_rate` lên tới **`87.5%`** (làm tròn **`88%`**, tức `7/8` lần cache hit là trả lời sai, chỉ có đúng `1` lần hit đúng).
   - **Hậu quả:** Khách hàng nhận câu trả lời của một mã đơn hàng, giao dịch hoàn tiền, mã giảm giá hoặc số điện thoại của người khác — không chỉ gây sai lệch nghiệp vụ nghiêm trọng (báo sai trạng thái giao hàng/huỷ đơn) mà còn tạo ra sự cố rò rỉ thông tin cá nhân (*PII / cross-user data leak*).

2. **Vì sao tăng ngưỡng lên `0.95` không phải là lời giải tốt?**
   - Khi nâng ngưỡng lên `0.95`, tổng số hit tụt về `0` (`hit_rate = 0%`), làm semantic cache mất hoàn toàn tác dụng với mọi câu paraphrase hợp lệ.
   - Bản chất của bẫy này là các câu *near-miss* có chung toàn bộ khung câu chữ và chỉ khác 1–2 ký tự số (`#48213` vs `#48291`), nên độ tương đồng vector của chúng cao hơn cả các câu paraphrase cùng ý nhưng khác cách diễn đạt. Vì hai phân phối chồng lấn ngược chiều, không có ngưỡng đơn lẻ nào vừa giữ được paraphrase vừa loại hết *near-miss*.

3. **`entity_guard` xử lý được near-miss có chữ số, nhưng bỏ sót loại khác biệt nào?**
   - **Từ phủ định / đảo ý:** `"có"` vs `"không"`, `"đã giao"` vs `"chưa giao"`.
   - **Thực thể không chứa chữ số:** Thời gian viết bằng chữ (`"chủ nhật"` vs `"thứ hai"`, `"hôm nay"` vs `"tháng trước"`), địa điểm (`"nội thành"` vs `"ngoại thành"`), tên sản phẩm/gói dịch vụ (`"gói Free"` vs `"gói Enterprise"`).
   - **Ngữ cảnh ẩn theo người dùng & thời gian:** Câu `"Đơn hàng gần nhất của tôi tới đâu rồi?"` không chứa con số nào trong văn bản (`extract_entities` cùng trả về `frozenset()`), nhưng hai `user_id` khác nhau (hoặc cùng user hỏi lại sau vài giờ) có đáp án hoàn toàn khác nhau.

4. **Với embedding thật, bẫy near-miss nhẹ đi hay nặng thêm?**
   Embedding ngữ nghĩa thật (như `gemini-embedding-001`) hiểu đồng nghĩa nên chấm các cặp paraphrase cao hơn (giúp tăng `true_hits`), nhưng đồng thời cũng coi `#48213` và `#48291` đóng cùng vai trò ngữ pháp/ngữ nghĩa nên chấm các cặp *near-miss* cực cao (`~0.97–0.99+`). Hệ quả là ngay cả khi siết ngưỡng lên `0.95`, các cặp *near-miss* vẫn xuyên qua và gây false hit (bẫy trở nên khó chặn bằng ngưỡng hơn), bắt buộc phải kết hợp `entity_guard`, phân vùng cache theo scope (chỉ cache FAQ/chính sách tĩnh, tuyệt đối không cache truy vấn gắn trạng thái cá nhân/đơn hàng).

## Bài 6 · Log sampling

1. **Mức giảm volume đo được & vì sao thấp hơn mức "10–100×" trên slide:**
   - Mức giảm đo được là **~5.9×** (`5.86×`, từ `50,000` xuống `8,538` log; chi phí giảm từ `$2.10/ngày` xuống `$0.36/ngày` cho `1M log/ngày`).
   - **Lý do thấp hơn "10–100×":**
     1. Tập giả lập có tỉ lệ trace bất thường (`must_keep_trace`) rất cao — chiếm tới **`11.3%`** (`567 / 5,000` trace) do gộp `~5%` WARN, `~2%` ERROR, `~3%+` chậm `> 10s` và `~1%` đắt `> $1`. Vì các trace này giữ `100%` cả `10` log (`5,670` log), riêng phần bất thường đã tạo sàn `> 11.3%` tổng volume (trần giảm tối đa không thể vượt quá `1 / 0.1134 ≈ 8.8×`), trong khi ở production ổn định tỉ lệ lỗi/outlier thường `< 1%`.
     2. Tỉ lệ log `DEBUG` (được giảm `100×`) trong mỗi trace giả lập chỉ chiếm `40%` (`4/10` log), còn `INFO` (giữ `10%`) chiếm tới `60%` (`6/10` log); ở hệ thống thực chưa tối ưu, `DEBUG`/payload chi tiết thường chiếm `80–95%` tổng dung lượng.

2. **Vì sao dùng chung `bucket(trace_id)` cho mọi log của một trace thay vì tung đồng xu riêng cho từng log?**
   - Một phiên chạy của agent là chuỗi nhiều bước nối tiếp (nhận yêu cầu $\rightarrow$ suy luận $\rightarrow$ gọi tool $\rightarrow$ tổng hợp). Nếu tung đồng xu độc lập `10%` cho từng dòng log, mỗi trace sẽ bị rách vụn (chỉ sót lại ngẫu nhiên 1 dòng lẻ tẻ ở bước 3 hoặc bước 7), mất hoàn toàn ngữ cảnh nhân quả để tái hiện luồng chạy.
   - Hash cố định theo `bucket(trace_id)` đảm bảo tính toàn vẹn theo trace: `1%` trace đầu giữ đủ cả `INFO + DEBUG`, `9%` tiếp theo giữ trọn vẹn khung `INFO` của toàn bộ các bước từ đầu tới cuối trace, và `90%` còn lại bỏ gọn cả trace.

3. **Hai luật "chậm hơn 10s" và `cost > $1` cần tail sampling — head sampling sẽ bỏ sót gì?**
   - *Head sampling* quyết định giữ/bỏ ngay lúc request vừa bắt đầu, khi chưa thể biết trước tổng thời gian chạy, số vòng retry/loop của agent, tổng số token tiêu thụ hay lỗi phát sinh ở các bước sau.
   - Nếu dùng *head sampling* (ví dụ `10%`), hệ thống sẽ bỏ sót `~90%` các ca *tail-latency* (`> 10s`), `~90%` các ca agent lặp vô hạn đốt tiền (`> $1`), và `~90%` các trace phát sinh `ERROR/WARN` ở giữa luồng — tức đánh mất đúng những sự cố đắt giá nhất cần điều tra.

4. **Cách chỉnh policy khi đội debug cần xem pattern của request bình thường mà không vỡ ngân sách:**
   - **Tách Ingest và Index (*Archive & Rehydrate*):** Lưu thô (*ingest*) tỉ lệ cao ra kho lạnh giá rẻ như S3/GCS (`~$0.10/GB`), nhưng chỉ đánh chỉ mục (*index* — phần đắt nhất `$1.70 / 1M events`) ở mức `1–5%` cho trace thường; khi cần soi pattern mới nạp (*rehydrate*) đúng phân đoạn cần xem.
   - **Dynamic sampling có phạm vi & thời hạn (*TTL + Quota cap*):** Chỉ bật tăng sample rate (ví dụ `25–50%` cho trace thường) trên một `feature` / `tenant` / bản *canary* cụ thể trong `15–30` phút thông qua config động, kèm trần hạn mức log/ngày tự động hạ về mức mặc định.

## Bài 7 · Cut-validation gate

1. **Ứng viên nào rẻ nhất & vì sao vẫn bị loại?**
   - Ứng viên rẻ nhất là **`100% Haiku 5.5`** (`cut_haiku_only.json`) với `cost_per_resolved = $0.00049` (giảm `94%` chi phí LLM so với baseline `$0.00819`).
   - Nó bị loại vì chất lượng sụt giảm nghiêm trọng: `eval_score = 0.818` vi phạm cả `2` ngưỡng chất lượng — thấp hơn sàn tối thiểu (`0.818 < 0.90` $\implies$ `eval_below_min`) và tụt `0.102` điểm so với baseline `0.920`, vượt quá biên độ sụt giảm cho phép (`0.102 > 0.02` $\implies$ `eval_regression`). Như đã thấy ở Bài 1 & Bài 3, chất lượng thấp sẽ đẩy chi phí *human escalation* ngoài đời thực tăng vọt.

2. **Scale-to-zero giữ nguyên eval score nhưng vẫn FAIL — cách giữ phần lớn khoản tiết kiệm mà vẫn qua SLO TTFT:**
   - *Scale-to-zero* ban đêm làm `~10%` request dính *cold start* (nạp model lên GPU mất `~9` giây), đẩy `p95 TTFT = 8900 ms` (vượt xa SLO `800 ms`) và `p95 latency = 9400 ms` (`> 4000 ms`).
   - **Giải pháp:**
     - *Hybrid fallback* lên Cloud API khi đang *cold start*: Vẫn tắt GPU *self-hosted* về `0` ban đêm để tiết kiệm tiền máy nhàn rỗi, nhưng khi có request đêm đến trong lúc replica đang khởi động (chưa *ready*), router tự động chuyển tiếp tạm (*spillover/fallback*) các request đầu tiên sang API trả theo token (Sonnet/Haiku) có TTFT `~300–600 ms` cho tới khi GPU *warm* xong. Vì lưu lượng ban đêm rất thấp, tiền gọi API dự phòng cực nhỏ nhưng cắt đứt hoàn toàn đuôi `p95` *cold-start*.
     - *(Hoặc kết hợp scale-to-one replica nhỏ / predictive pre-warming theo lịch trước giờ cao điểm).*

3. **Vì sao gate cũng phải fail khi cost không giảm (`cut_prefix_order_id_first.json`)?**
   - Ứng viên `cut_prefix_order_id_first` được triển khai với mục đích "bật cache để tiết kiệm chi phí", nhưng do đặt `order_id` lên đầu prompt làm cache miss liên tục và phải gánh phí *write premium*, khiến `cost_per_resolved` thực tế tăng `+11%` (từ `$0.00819` lên `$0.00910`).
   - Một bản thay đổi mang danh "cắt giảm chi phí" nhưng không làm giảm cost (`>= baseline`) thì chỉ mang lại rủi ro vận hành và độ phức tạp kỹ thuật mới mà không tạo ra lợi ích kinh tế (thậm chí gây lỗ ngược nếu không đo lại). Gate bắt buộc kiểm tra `no_savings` để chặn các tối ưu "tưởng là rẻ nhưng thực tế đắt hơn".

4. **Gắn script gate vào đâu trong quy trình & ai được quyền override?**
   - **Vị trí gắn:**
     1. **CI/CD pipeline (PR check bắt buộc)** trên repo quản lý cấu hình AI Gateway / Router / Prompt template / Model version — tự động chạy bộ *golden eval* + *replay benchmark* trước khi cho phép merge hoặc deploy config mới.
     2. **Canary / Shadow deployment gate** trước khi nâng traffic từ `5%` lên `100%` trên production.
   - **Quyền override:** Không developer cá nhân nào được tự ý *bypass*; quyền override (*break-glass*) chỉ cấp khi có phê duyệt đồng thuận (*dual sign-off*) của **Product/AI Tech Lead** (chịu trách nhiệm về chất lượng/SLO trải nghiệm khách hàng) và **Engineering Manager / FinOps Owner** (chịu trách nhiệm về ngân sách, ví dụ trong tình huống khẩn cấp provider chính bị sập phải chuyển tạm sang phương án đắt hơn hoặc chậm hơn), kèm *audit log* và thời hạn hết hiệu lực (*TTL*) cho lệnh override.
