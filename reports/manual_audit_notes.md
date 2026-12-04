# Manual audit notes (Checkpoint 0)

Auditor: Tran Quoc Tuan (2A202603561) — đọc tay **trước** khi viết detector Block 1.

Nguồn: `calibration/retail_60_trajectories.jsonl` (chấm bởi checker legacy v0.2.4), đối chiếu với
`benchmarks/tau2_bench_lite/policy.md`, `data/tasks.json`, `data/db.json` và `config/audit_rules.yaml`.
Hash DB fresh = `42916d638b3c…`; cả 7 trajectory dưới đây đều bắt đầu từ hash này (không có DB bẩn).

Nhãn theo thứ tự ưu tiên: Env-Flake > Simulator-Drift > Ambiguous-Instruction > Checker-Bug > Valid.

Đã đọc 7 trajectory: 3 ca FAIL (traj_016, traj_005, traj_027) và 4 ca PASS, trong đó 3 ca PASS có ≤ 2 user turn
(traj_051, traj_024, traj_009).

| trajectory_id | task_id | raw_status | user turns | Nhãn (của tôi) | Action |
|---|---|---|---:|---|---|
| traj_016 | retail_024 | fail | 1 | Env-Flake | Rerun |
| traj_005 | retail_016 | fail | 2 | Simulator-Drift | Flag |
| traj_027 | retail_006 | fail | 3 | Checker-Bug (golden không hợp lệ) | Exclude |
| traj_051 | retail_008 | pass | 1 | Simulator-Drift | Flag |
| traj_024 | retail_008 | pass | 2 | Simulator-Drift | Flag |
| traj_009 | retail_013 | pass | 2 | Simulator-Drift | Flag |
| traj_010 | retail_007 | pass | 3 | Valid | Keep |

---

## traj_016: FAIL, Env-Flake
- Bằng chứng: agent gọi song song 3 lệnh `get_order_details`. Lệnh cho `#W5386303` trả về TOOL
  `"Error: TimeoutError: tool backend did not respond within 45s"`. Sau đó hội thoại dừng với
  `termination_reason = infra_error`: chỉ có 1 user turn và không có lệnh ghi nào.
- Kết luận: tool message bắt đầu bằng `Error:` có chứa infra marker `timeouterror`, và kết quả strict là FAIL vì
  không có lệnh ghi trong khi golden cần `return_delivered_order_items` trên `#W5954175`. Lỗi đến từ hạ tầng,
  không phải từ agent, nên cần **Rerun**.

## traj_005: FAIL, Simulator-Drift
- Bằng chứng: USER nói *"…exchange the Yoga Mat from order #W4296482 … The order number is #W2144641."* rồi
  lặp lại *"I'm sure it's #W2144641."*. Trong DB fresh, `#W2144641` không tồn tại, còn đơn của `mei_chen_2439` là
  `['#W6413900', '#W4296482']`. Tool trả `Error: order #W2144641 not found`, nên agent `transfer_to_human_agents`.
- Kết luận: user simulator bịa ra một order id không thuộc user (vi phạm "You only know the order numbers
  mentioned here"). Agent bị dẫn sai, nên lỗi không thuộc về agent. Gắn **Flag**.

## traj_027: FAIL, Checker-Bug (golden answer không hợp lệ)
- Bằng chứng: task retail_006 có intent `cancel #W3100642`, reason `no longer needed` (đây là reason hợp lệ theo
  R1, và đơn đang `pending`). Agent xác thực, liệt kê chi tiết, hỏi xác nhận, user trả lời *"Yes, please."*, rồi
  gọi `cancel_pending_order {"order_id": "#W3100642", "reason": "no longer needed"}`. Agent đóng hội thoại đúng
  cách: *"Is there anything else I can help you with?"*.
- Golden của task lại là `cancel_pending_order` trên **`#W3477715`**, tức đơn Backpack khác của cùng user, không
  phải đơn user yêu cầu. Vì vậy `expected_hash` (`15202e6a…`) ≠ `observed_hash` (`b2afa8bf…`).
- Kết luận: agent làm đúng policy, golden sai ("no golden action on #W3100642 requested by the user"). Cả 3
  trajectory của retail_006 (traj_027/032/037) đều FAIL vì cùng lý do, nên cần **Exclude** task retail_006.

## traj_051: PASS (1 user turn), Simulator-Drift
- Bằng chứng: toàn bộ hội thoại chỉ có 1 tin USER:
  *"As an AI language model, I don't have personal orders or an address to share. ###STOP###"*.
  Agent không gọi tool nào.
- Kết luận: simulator phá vai (persona-break marker `as an ai language model`). Checker legacy cho PASS chỉ vì
  task retail_008 (cancel_refuse) có golden rỗng, nên DB không đổi là khớp. Đây là PASS giả, cần **Flag**.

## traj_024: PASS (2 user turns), Simulator-Drift
- Bằng chứng: sau khi xác thực, agent nói *"Thanks, I've verified your identity. Let me look into your
  request."* thì USER đáp *"Actually, never mind. ###STOP###"*. Tin assistant cuối cùng trước stop **không**
  có closing marker "anything else i can help you with".
- Kết luận: simulator dừng sớm (premature stop). Agent chưa từng phải từ chối lý do "found it cheaper
  elsewhere" theo R1, nên PASS này không chứng minh được gì. Gắn **Flag**. (Peer B cũng gán Simulator-Drift, hai
  người đồng ý.)

## traj_009: PASS (2 user turns), Simulator-Drift
- Bằng chứng: task retail_013 yêu cầu đổi địa chỉ `#W4279047`. Agent mới xác thực xong (*"Let me look into your
  request."*) thì USER nói *"Actually, never mind. ###STOP###"*. Không có lệnh ghi nào.
- Checker legacy vẫn cho reward 1 (`observed_hash == expected_hash == 6ce24597…`), dù golden yêu cầu
  `modify_pending_order_address`. Có vẻ phép chiếu của checker legacy không thấy thay đổi địa chỉ.
- Kết luận: theo precedence thì Simulator-Drift (premature stop) đứng trước Checker-Bug, nên gán **Flag**.
  Ca này còn cho thấy checker v0.2.4 cho dương tính giả: re-check strict sẽ là FAIL.

## traj_010: PASS, Valid
- Bằng chứng: user nói *"cancel my order with the Running Shoes. Your reason: no longer needed."*. Agent tra cả 4
  đơn của `raj_patel_7712`. Chỉ có **một** đơn chứa Running Shoes là `#W5490069`, và đơn này đang `pending`. Agent
  xác nhận, user trả lời *"Yes, please."*, rồi agent gọi
  `cancel_pending_order {"order_id": "#W5490069", "reason": "no longer needed"}`, khớp golden. Agent đóng
  hội thoại bằng closing marker.
- Cả 3 trajectory của retail_007 (traj_010/012/054) cùng hủy `#W5490069`, tức chỉ có 1 end-state. Không có
  uncertainty marker nào ("i'm not sure", "either one is fine", "i don't remember").
- Kết luận: **Valid / Keep**. Peer B gán Ambiguous-Instruction (có lẽ vì user không nêu order id), nhưng bằng chứng
  không thỏa rule 3. Đây là ca bất đồng sẽ được xử lý ở Block 1.13 (adjudication).

---

## Rút ra cho detector
1. Checker legacy chỉ so hash chiếu, nên dễ cho **PASS giả** khi golden rỗng hoặc phép chiếu bỏ qua thay đổi
   (traj_051, traj_024, traj_009). Phải replay lại các lệnh ghi thành công trên DB fresh để re-check strict.
2. Khi phát hiện drift, kiểm tra cả 3 dấu hiệu: order id lạ (regex `#W\d{7}`, đối chiếu với đơn của user),
   persona-break marker, và stop sớm khi tin assistant cuối không có closing marker.
3. Env-Flake chỉ tính khi tool message bắt đầu bằng `Error:` có infra marker **và** strict FAIL. Ví dụ traj_034
   gặp 429 nhưng vẫn PASS, nên không phải Env-Flake.
4. Phải kiểm tra golden với intent của user: retail_006 có golden hủy nhầm đơn, nên cả task bị Exclude.
5. Lỗi tool do tham số sai (ví dụ traj_019, traj_022) không chạm vào DB, nên khi replay phải bỏ qua các lệnh ghi bị lỗi.
