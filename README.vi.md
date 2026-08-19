> **[English →](README.md)**

# Jesse Livermore

Một Claude Code plugin được xây dựng dựa trên khung phương pháp đầu cơ và định thời điểm của Jesse Livermore.

Trong khi [buffett skill](https://github.com/agi-now/buffett-skills) trả lời câu hỏi *"doanh nghiệp này có đáng sở hữu trong mười năm không?"*, skill này trả lời *"đường ít trở lực nhất đang hướng lên hay xuống ngay lúc này, và chính xác thì vào lệnh, gia tăng vị thế, thoát lệnh ở đâu?"* Cùng một kiến trúc, kỷ luật ngược nhau.

> ⚠️ **Đây là công cụ phân tích, không phải lời khuyên đầu tư.** Skill này mã hóa một phương pháp đầu cơ mang tính lịch sử để nghiên cứu và phân tích. Jesse Livermore đã kiếm rồi mất bốn gia tài, phá sản ba lần, và tự sát năm 1940. Các quy tắc của ông là đúng đắn; việc ông tuân thủ chúng thì không. Hồ sơ thất bại được đưa vào skill một cách có chủ đích — xem `references/08-setup-playbooks-and-failures.md`.

## Skills

### `jesse-livermore` — Hệ thống đầu cơ Livermore

Kích hoạt toàn bộ khung định thời điểm và quản trị rủi ro của Jesse Livermore. Bao phủ trọn quy trình từ bộ lọc nhanh hai phút trước khi vào lệnh cho tới một kế hoạch giao dịch hoàn chỉnh, với định dạng đầu ra có cấu trúc và các playbook mô hình được đặt tên.

**Tự động kích hoạt khi bạn:**
- Phân tích đồ thị hoặc hành động giá
- Quyết định thời điểm vào hoặc thoát lệnh
- Đánh giá một cú phá vỡ (breakout) hoặc một vùng tích lũy
- Xác định hỗ trợ, kháng cự, hoặc các điểm then chốt (pivotal point)
- Đặt lệnh dừng lỗ hoặc xác định khối lượng vị thế
- Hỏi có nên gia tăng vị thế đang lãi hay cắt vị thế đang lỗ
- Đánh giá xem thị trường chung có đủ điều kiện để giao dịch hay không
- Xác định cổ phiếu dẫn dắt và nhóm ngành dẫn dắt
- Đọc hành vi khối lượng hoặc đánh giá sự cạn kiệt của xu hướng
- Hỏi về trung bình giá xuống, lệnh gọi ký quỹ, hoặc đòn bẩy
- Chẩn đoán tâm lý giao dịch (giao dịch quá mức, giao dịch trả thù, FOMO, tin đồn)
- Rà soát lại một giao dịch thua lỗ sau khi đã kết thúc

Không cần nhắc đến "Livermore" — bất kỳ câu hỏi nào về định thời điểm giao dịch, đặt dừng lỗ, hay kỷ luật giao dịch đều kích hoạt skill.

**Lưu ý định tuyến:** các câu hỏi về chất lượng doanh nghiệp và định giá thuộc về skill `buffett`, không phải skill này. Hai skill cố tình không thể thay thế cho nhau — trung bình giá xuống là hành vi đúng đắn trong khung của Buffett và là một trọng tội trong khung của Livermore.

## Cài đặt

Thêm marketplace, sau đó cài plugin:

```
/plugin marketplace add mashupsolution/JesseLivermoreSkill
```

```
/plugin install jesse-livermore@jesse-livermore
```

Plugin hiển thị với tên **Jesse Livermore** trong danh sách. Nếu bản tóm tắt cài đặt báo `Run /reload-plugins to activate.`, hãy chạy lệnh đó. Cập nhật về sau bằng `/plugin marketplace update jesse-livermore`.

> **Nếu lệnh đầu tiên không clone được:** dạng viết tắt `owner/repo` mặc định clone qua SSH. Nếu bạn chưa cấu hình khóa SSH cho GitHub, hãy đặt `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` rồi thử lại, hoặc dùng URL HTTPS đầy đủ: `/plugin marketplace add https://github.com/mashupsolution/JesseLivermoreSkill.git`

### Cài đặt thủ công (không dùng hệ thống plugin)

Clone repo rồi sao chép trực tiếp thư mục skill:

```bash
cp -r skills/jesse-livermore your-project/.claude/skills/jesse-livermore
```

Claude Code tự động phát hiện các skill tại `.claude/skills/<name>/SKILL.md`. Để cài ở phạm vi toàn cục, sao chép vào `~/.claude/skills/jesse-livermore`. Cấu trúc bắt buộc:

```
.claude/skills/
└── jesse-livermore/     ← thư mục này
    ├── SKILL.md
    └── references/
        ├── 01-speculation-philosophy.md
        ├── 02-market-conditions-leadership.md
        ├── 03-pivotal-points.md
        ├── 04-timing-confirmation.md
        ├── 05-position-sizing-pyramiding.md
        ├── 06-risk-exits.md
        ├── 07-psychology-discipline.md
        ├── 08-setup-playbooks-and-failures.md
        └── 09-data-acquisition.md
```

Tên thư mục phải trùng với trường `name` trong `SKILL.md`.

## Cấu trúc Skill

Skill `jesse-livermore` sử dụng **tiết lộ tiệm tiến (progressive disclosure)**: `SKILL.md` luôn được nạp, còn 9 tệp tham chiếu chỉ được đọc khi cần, tùy theo loại câu hỏi.

### Logic điều phối

| Nhánh | Khi nào | Tệp được đọc |
|------|------|-----------|
| **A · Sàng lọc nhanh** | "Tôi có nên vào lệnh này không?" | Không tệp nào — dùng bộ lọc 8 câu hỏi |
| **B · Kế hoạch giao dịch đầy đủ** | Kế hoạch trọn vẹn: vào lệnh / dừng lỗ / khối lượng / thoát lệnh | `09→02→03→04→05→06`, cộng thêm `08` (playbook) và `07` (tâm lý) khi cần |
| **C · Câu hỏi chuyên đề** | Một khái niệm hoặc quyết định cụ thể | Nạp trực tiếp tệp tham chiếu liên quan |

### Hợp đồng dữ liệu

Trước bất kỳ kế hoạch giao dịch nào, skill xác định dữ liệu thực sự cho phép làm gì và đóng dấu điều đó lên đầu ra:

| Hạng | Yêu cầu | Cho phép |
|---|---|---|
| **FULL** | ≥12 tháng OHLCV + chỉ số + ≥2 cổ phiếu cùng ngành trong cùng phiên + trạng thái niêm yết | Kế hoạch giao dịch đầy đủ với các mức giá cụ thể |
| **PARTIAL** | ≥3 tháng OHLCV + chỉ số + ≥1 cổ phiếu cùng ngành | Kế hoạch giao dịch có gắn nhãn; trạng thái Market Key là tạm thời |
| **THIN** | <3 tháng, hoặc chỉ có giá đóng cửa mà không có khối lượng, hoặc không có chỉ số | Chỉ sàng lọc nhanh; không nêu mức giá như thể chính xác |

Được bảo vệ bởi tám quy tắc toàn vẹn "fail-closed" — không bao giờ tin dấu của một chỉ số tóm tắt, HTTP 200 không có nghĩa là thành công, phải khai báo cửa sổ tính khối lượng trung bình, v.v. Xem `09-data-acquisition.md`.

### Bộ lọc nhanh 8 câu hỏi

Câu 5–8 là **quyền phủ quyết tuyệt đối** — chỉ một câu trả lời "Không" là hủy giao dịch, bất kể mô hình trông đẹp đến đâu.

| # | Khía cạnh | Câu hỏi |
|---|---|---|
| 1 | Điều kiện thị trường | Thị trường chung có đang tạo xu hướng đủ rõ để giao dịch không? |
| 2 | Đường ít trở lực nhất | Tôi có thể nêu hướng đi trong một câu, kèm bằng chứng, không? |
| 3 | Tính dẫn dắt | Đây có phải cổ phiếu dẫn dắt trong nhóm ngành dẫn dắt không? |
| 4 | Điểm then chốt | Có một điểm then chốt xác định được mà tôi đang giao dịch quanh nó không? |
| 5 | Xác nhận | Thị trường đã xác nhận, hay tôi đang dự đoán trước? **(phủ quyết)** |
| 6 | Rủi ro xác định | Tôi có biết giá thoát lệnh *trước khi* vào lệnh không? **(phủ quyết)** |
| 7 | Nguồn gốc | Đây là phân tích của chính tôi chứ không phải một tin đồn? **(phủ quyết)** |
| 8 | Trạng thái cảm xúc | Tôi có đang bình tĩnh — không trả thù, không đu theo, không hy vọng? **(phủ quyết)** |

Bốn quyền phủ quyết chính là bốn cách Livermore đánh mất những gia tài ông đã kiếm được.

### Các tệp tham chiếu

| Tệp | Nội dung |
|------|---------|
| `09-data-acquisition.md` | **Đọc đầu tiên khi lập kế hoạch giao dịch.** Hợp đồng dữ liệu, ba hạng FULL/PARTIAL/THIN, tám quy tắc toàn vẹn, thang nguồn dữ liệu và các kiểu lỗi đã gặp, hồ sơ thị trường (Việt Nam / Mỹ / Crypto), cách tìm cổ phiếu cùng ngành |
| `01-speculation-philosophy.md` | Xu hướng, đường ít trở lực nhất, phía đúng, thị trường không bao giờ sai, đầu cơ vs. đầu tư vs. cờ bạc, mua đúng / ngồi yên |
| `02-market-conditions-leadership.md` | Phân tích bốn bước từ trên xuống, thị trường giao dịch được vs. đi ngang, cổ phiếu dẫn dắt, nhóm ngành dẫn dắt, xác nhận bằng cổ phiếu cùng ngành, cách đỉnh và đáy hình thành |
| `03-pivotal-points.md` | Điểm đảo chiều vs. điểm tiếp diễn, số tròn, Livermore Market Key và sáu cột của nó, quy tắc 3 điểm và 6 điểm, điểm nguy hiểm, phá vỡ thất bại |
| `04-timing-confirmation.md` | Không bao giờ dự đoán trước, lệnh thăm dò, chuỗi giá/khối lượng bốn giai đoạn, đảo chiều một ngày, yếu tố thời gian, không bao giờ trung bình giá xuống |
| `05-position-sizing-pyramiding.md` | Vốn là đạn dược, tính khối lượng thăm dò từ điểm nguy hiểm, kim tự tháp, gia tăng vị thế phải được lợi nhuận "trả công", dự trữ tiền mặt, quy tắc 50%, đòn bẩy |
| `06-risk-exits.md` | Quy tắc 10%, dừng lỗ neo vào điểm then chốt, dừng theo giá vs. dừng theo thời gian, để lợi nhuận chạy, tín hiệu cạn kiệt xu hướng, "nhà đầu tư bất đắc dĩ" |
| `07-psychology-discipline.md` | Sợ hãi / hy vọng / tham lam / thiếu hiểu biết, giao dịch quá mức, giao dịch trả thù, FOMO, vấn nạn tin đồn, bốn phẩm chất bắt buộc, nhật ký giao dịch |
| `08-setup-playbooks-and-failures.md` | Sáu mô hình được đặt tên, trình bày trọn vẹn, cộng với 1907, 1929, và cuộc phá sản 1934 được mổ xẻ theo từng quy tắc |

### Định dạng đầu ra

Mọi phân tích đều theo một mẫu có cấu trúc, tất cả các mục đều bắt buộc:

- **Phán quyết** — Mua / Bán khống / Gia tăng / Chờ xác nhận / Đứng ngoài / Thoát ngay + lý do trong một câu
- **Nguồn gốc dữ liệu** — Nguồn, khoảng thời gian, số phiên, cửa sổ tính trung bình, hạng dữ liệu, mâu thuẫn giữa các nguồn, những gì chưa lấy được
- **Điều kiện thị trường** — Có xu hướng / đi ngang / đang chuyển tiếp, và mức độ quyết liệt phù hợp
- **Đường ít trở lực nhất** — Hướng đi + bằng chứng cụ thể
- **Kiểm tra tính dẫn dắt** — Cổ phiếu dẫn dắt trong nhóm dẫn dắt, hay cổ phiếu tụt hậu?
- **Điểm then chốt** — Mức giá, loại, và trạng thái hiện tại
- **Kiểm tra xác nhận** — Bốn hạng mục, mỗi hạng mục được phán xét rõ ràng
- **Kế hoạch vào lệnh** — Khối lượng thăm dò, giá kích hoạt, điều gì làm vô hiệu tín hiệu
- **Kế hoạch kim tự tháp** — Các mức gia tăng, mỗi lần nhỏ hơn, mỗi lần đều có điều kiện là đang lãi
- **Rủi ro & Dừng lỗ** — Dừng lỗ ban đầu, khoản lỗ nếu bị dừng, dừng theo thời gian
- **Kế hoạch thoát lệnh** — Các tín hiệu cạn kiệt xu hướng kết thúc giao dịch
- **Kiểm tra cảm xúc** — Tin đồn? Trả thù? FOMO? Hy vọng?
- **Ghi nhật ký giao dịch** — Cần ghi lại điều gì ngay bây giờ để rà soát về sau
- **Phán quyết của Livermore** — Quyết định và lý do bằng giọng của ông

## Sơ đồ tư duy

```mermaid
mindmap
  root((Jesse Livermore<br/>Speculation System))

    Trigger Scenarios
      Chart / Price Action Analysis
      Entry & Exit Timing
      Breakouts & Consolidations
      Support · Resistance · Pivotal Points
      Stop Placement & Position Sizing
      Add to Winner · Cut Loser
      Market Condition Assessment
      Leading Stocks & Groups
      Volume & Trend Exhaustion
      Trading Psychology & Discipline

    Three Core Modules
      Pivotal Point Locator
        Round Numbers
        Prior Highs & Lows
        52-Week Extremes
        Consolidation Boundaries
      Confirmation Engine
        Strong Start on Volume
        Follow-Through
        Normal Reaction (light volume)
        Trend Confirmation
      Pyramid & Stop Manager
        Probe Sized from Danger Point
        Adds Earned by Profit
        Each Add Smaller
        Trailing Stop · Time Stop

    Dispatch Logic
      A · Quick Screen
        8-Question Filter
        4 Hard Vetoes
      B · Full Trade Plan
        Data Acquisition 09
        Market Condition 02
        Pivotal Point 03
        Timing 04
        Sizing 05
        Risk & Exits 06
        Playbooks 08 (as needed)
        Psychology 07 (as needed)
      C · Topic Question
        Load Relevant File Directly

    9 Reference Files
      09 Data Acquisition
        Data Contract · FULL/PARTIAL/THIN
        8 Fail-Closed Integrity Rules
        Source Ladder · Failure Modes
        Vietnam · US · Crypto Profiles
      01 Speculation Philosophy
        Trends · Line of Least Resistance
        The Right Side · Buy Right Sit Tight
      02 Market Conditions & Leadership
        Top-Down Four Steps
        Leaders · Groups · Sister Stocks
      03 Pivotal Points
        Reversal vs Continuation
        The Market Key · Six Columns
        3-Point & 6-Point Rules
      04 Timing & Confirmation
        Never Anticipate · The Probe
        Price/Volume Sequence
        Never Average Down
      05 Sizing & Pyramiding
        Capital as Ammunition
        Probe → Add → Add Smaller
        Cash Reserves · 50% Rule
      06 Risk & Exits
        The 10% Rule
        Price Stop + Time Stop
        Trend Exhaustion Signals
      07 Psychology & Discipline
        Fear · Hope · Greed · Ignorance
        Overtrading · Revenge · FOMO
        Trade Journaling
      08 Playbooks & Failures
        Six Named Setups
        1907 · 1929 · 1934 Bankruptcy

    Output Format
      Verdict
      Data Provenance (source · tier)
      Market Condition
      Line of Least Resistance
      Leadership Check
      Pivotal Point
      Confirmation Check
      Entry · Pyramid · Risk · Exit Plans
      Emotional Check
      Trade Log Entry
      Livermore's Verdict
```

## Ghi chú thiết kế

**Vì sao hồ sơ thất bại được đưa vào.** Phần lớn tài liệu về Livermore trình bày ông như một nhà tiên tri. Skill này xem các cuộc phá sản năm 1908, 1915 và 1934 là bằng chứng chính *ủng hộ* các quy tắc — mỗi quy tắc trong hệ thống đều đã bị chính tác giả của nó vi phạm với cái giá khổng lồ, và `08-setup-playbooks-and-failures.md` mổ xẻ những thất bại đó theo từng quy tắc.

**Vì sao cần một hợp đồng dữ liệu.** Lần sử dụng thực tế đầu tiên của skill suýt nữa đã đảo ngược chính phán quyết của nó. Một trang dữ liệu hiển thị mức thay đổi một tháng của cổ phiếu là "12,24%", với dấu được thể hiện bằng màu sắc và mũi tên — những thứ bị mất khi trích xuất văn bản. Con số thật là **−12,24%**; nếu đọc thành số dương, một xu hướng giảm kéo dài sáu tuần biến thành xu hướng tăng và toàn bộ kết luận phía sau bị lật ngược. Cũng trong lần chạy đó, hai nguồn đưa ra hai giá đóng cửa khác nhau cho cùng một phiên, và hai mức khối lượng trung bình 10 phiên khác nhau đặt cùng một phiên vào hai phía đối lập của ngưỡng xác nhận phá vỡ. `09-data-acquisition.md` tồn tại vì việc tìm kiếm giỏi hơn sẽ không phát hiện ra bất kỳ điều nào trong số đó — chỉ có phép toán "fail closed" mới làm được.

**Vì sao các quy tắc số được quy đổi.** Ngưỡng 3 điểm và 6 điểm của Livermore được hiệu chỉnh theo mặt bằng giá bằng đô-la của thập niên 1930. Một biến động 3 điểm trên cổ phiếu giá $30 là 10%; trên cổ phiếu giá $600 chỉ là 0,5%. Skill quy đổi chúng sang phần trăm và nêu rõ ở những chỗ mà một con số là diễn giải hiện đại chứ không phải điều Livermore đã công bố.

**Điều gì được đánh dấu là không thể chuyển giao.** Một phần lợi thế lịch sử của Livermore đến từ hoạt động thao túng theo nhóm (pool) và thông tin nội bộ, những thứ nay đã là bất hợp pháp. Skill nêu điều này một cách thẳng thắn và không tìm cách tái dựng phần đó trong phương pháp của ông.

## Nguồn tài liệu

- Jesse Livermore, *How to Trade in Stocks* (1940) — điểm then chốt, Livermore Market Key, yếu tố thời gian
- Edwin Lefèvre, *Reminiscences of a Stock Operator* (1923) — bản tường thuật hư cấu hóa về giai đoạn đầu sự nghiệp của Livermore
- Richard Smitten, *Trade Like Jesse Livermore* — cơ chế quản trị vốn và kim tự tháp vị thế
- Cory Mitchell, CMT — [Swing Trading Lessons From "How to Trade In Stocks" by Jesse Livermore](https://tradethatswing.com/swing-trading-lessons-from-how-to-trade-in-stocks-by-jesse-livermore/), Trade That Swing

Cấu trúc và quy ước tuân theo [agi-now/buffett-skills](https://github.com/agi-now/buffett-skills).
