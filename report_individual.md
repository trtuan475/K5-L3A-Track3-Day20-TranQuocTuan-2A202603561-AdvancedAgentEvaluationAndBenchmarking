# Report C-M1 — TranQuocTuan_2A202603561

Frozen at `2026-12-04T11:27:13+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `dac13471cfe4` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.11.5)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Longest simulator failure streak is 12.0 min (<= 15.0 min) and spend $0.00 <= budget $15.00; stay on tau2-bench retail.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

**Checker-Bug: traj_027 (retail_006, raw FAIL, golden answer sai, nên Exclude).**
User yêu cầu: *"You want to cancel order #W3100642. Your reason: no longer needed."* Đơn `#W3100642` (Yoga Mat)
đang `pending` và reason hợp lệ theo R1. Agent làm đúng quy trình: xác thực, liệt kê chi tiết, hỏi
*"To confirm, I will cancel order #W3100642 (reason: no longer needed). Shall I proceed?"*, user trả lời
*"Yes, please."*, rồi gọi `cancel_pending_order {"order_id": "#W3100642", "reason": "no longer needed"}`.
Tuy vậy golden của task lại hủy **`#W3477715`**, tức đơn Backpack khác của cùng user, không phải đơn user yêu cầu.
Vì vậy hash cuối của agent không bao giờ khớp golden, và agent đúng vẫn bị chấm FAIL. Detector `golden_problems`
bắt được: *"no golden action on #W3100642 requested by the user"*. Cả task retail_006 bị Exclude (traj_032 cùng
task bị lỗi y hệt; traj_037 được gán Env-Flake vì DB bẩn, nhãn này đứng trước theo precedence).
Một dạng Checker-Bug khác là traj_058 (Patch Checker): agent hoàn tiền vào `credit_card_9613863` theo yêu cầu
*"refund to your other credit card"*, vi phạm R3. Checker legacy v0.2.4 chỉ hash `{order_id: status}` nên vẫn
cho PASS, còn strict re-check thì FAIL.

**Simulator-Drift: traj_005 (retail_016, raw FAIL, nên Flag).**
Task chỉ cho user biết đơn `#W4296482`, nhưng simulator nói *"…exchange the Yoga Mat from order #W4296482 … The
order number is #W2144641."* rồi khẳng định lại *"I'm sure it's #W2144641."*. Đơn `#W2144641` không tồn tại trong
DB (đơn của `mei_chen_2439` chỉ gồm `#W6413900`, `#W4296482`). Tool trả `Error: order #W2144641 not found`
và agent chuyển cho human. Lỗi nằm ở simulator (bịa order id, trái chỉ dẫn "You only know the order numbers
mentioned here"), không phải ở agent. Vì vậy trajectory được Flag chứ không tính là agent fail. Cùng nhóm này
còn traj_051 (persona break *"As an AI language model…"*) và traj_024 (dừng sớm sau *"Let me look into your
request."* mà chưa có closing marker). Hai ca này là PASS giả của checker legacy.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 |  |
| Reference (GV) |  |  |  | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

On the same 100 (task, trial) pairs (task_set_sha256 7bb4a7d69350, final attempts only), Run 0 (Local) scores pass^1 = 0.4300 (43/100) and Run 3 (Ref) scores 0.9000 (90/100), a total gap of +47.0 percentage points (+47 passes). Switching one factor at a time gives Δ_Harness = +24 passes (+24.0 pp, 51.1% of the gap); Δ_Simulator = +7 passes (+7.0 pp, 14.9% of the gap); Δ_Model = +16 passes (+16.0 pp, 34.0% of the gap); the deltas sum exactly to the gap. The largest layer is the Harness (+24 passes, 51.1% of the gap), so closing the Harness gap is priority #1. Run 3 replicates the GV reference (0.9000, 90/100) with a residual of +0 passes (+0.0 pp).

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

**#1 Harness / Infra Error (70/95 fail, 73.7 %; 67 ca thuộc rule 5b – tool output bị cắt).**
Nguyên nhân: team harness cắt mọi tool output ở 545 ký tự (`... [truncated by harness]`). JSON có khóa sắp theo
alphabet nên phần bị cắt là đuôi: `get_order_details` mất `status`/`user_id` (và một phần `items` khi đơn có nhiều
món), `get_user_details` mất một phần `payment_methods`. Agent không biết đơn nào `delivered`/`pending`.
Ví dụ retail_001: agent không thấy đơn chứa Smart Watch, kết luận *"I couldn't find a delivered order containing
the Smart Watch"* rồi transfer. Kết quả OFAT xác nhận Harness là lớp lớn nhất (+24 passes, 51 % gap).
Fix N21: (1) bỏ giới hạn cắt, hoặc nâng lên ≥ 8k ký tự và cắt theo cấu trúc JSON (giữ nguyên các khóa `orders`,
`items`, `status`, `payment_history`) thay vì cắt chuỗi thô; (2) bật parallel read-only calls và prompt caching như
ref harness; (3) không re-fetch giữa các intent. Metric kỳ vọng: số ca bucket 5b về ~0, pass^1 dev-clean tăng
từ 0.47 lên khoảng 0.65–0.70 (tương đương Δ_Harness), pass^4 tăng tương ứng. Cost per solved task giảm vì ít
lượt thừa; chi phí input token tăng nhẹ do output dài hơn và sẽ được prompt caching bù lại.

**#2 Tool Schema / Arg Error (9 ca, 9.5 %).**
Nguyên nhân: model team gọi lệnh ghi thiếu tham số bắt buộc, ví dụ
`modify_pending_order_address {"order_id": "#W7331877"}` thiếu `address`, hoặc `cancel_pending_order` thiếu
`reason`. Sau lỗi `Error: invalid arguments … missing 1 required positional argument` agent không thử lại mà
transfer luôn.
Fix N21: (1) harness validate tham số theo JSON schema **trước** khi gửi tool call, và nếu thiếu thì trả lỗi có
cấu trúc nêu rõ trường thiếu cho model sửa trong cùng lượt; (2) thêm vào system prompt quy tắc "nếu một write tool
trả lỗi tham số, sửa tham số và gọi lại một lần trước khi transfer", kèm ví dụ tham số đầy đủ cho 4 write tool;
(3) giới hạn 1 lần retry để không vi phạm "at most one tool call per write action" khi call trước đã thành công.
Metric kỳ vọng: bucket Tool Schema về ≤ 2 ca, pass^1 tăng khoảng +4–5 pp. Theo dõi thêm tỷ lệ transfer_to_human
trên các task không cần transfer.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
