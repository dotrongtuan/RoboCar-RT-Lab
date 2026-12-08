# 16 bài thực hành ET6210
Mỗi lab: chọn preset tại Experiment Analytics; Start 5×, chạy 10 giây ảo, Pause; ghi cấu hình, KPI và log. Thực hiện đối chứng bằng thay tham số Apply & Reset; giữ seed. Không xem KPI mô phỏng là đo trên phần cứng.
| Lab | Thao tác | Câu hỏi/đánh giá |
|---|---|---|
| 01 Task model | Task Designer đổi C/T/D, chạy RM | Tính U thủ công, đối chiếu |
| 02 RM vs EDF | A/B compare | Miss, response, CPU, giả thiết D=T |
| 03 RTA | Scheduling Studio | So sánh RTA và max response, lý do khác |
| 04 Overload | CPU fault | Miss theo task, latency, safety latch |
| 05 RTOS | Context overhead 0/1/2 ms | CPU/miss/context switches |
| 06 Priority inversion | Mutex, inheritance off/on, blocking 25 | Blocked ticks và response của Control |
| 07 Sporadic | RTOS Release sporadic job, admission off/on | Reject, thời điểm thực thi và ảnh hưởng |
| 08 Data pipeline | Buffer 8/64 | Evictions, tuổi dữ liệu, record count |
| 09 Data sync | Offset 30, skew 1; clock compensation | Fusion rejects và stale read |
| 10 AoI | Sensor fault | AoI, stale reads, speed |
| 11 Query | SELECT latest với deadline 3/30 | Commit/abort/validity |
| 12 Transaction | OCC với nhiều write, 2PL/MVCC đối chứng | Version, abort, latency |
| 13 Network QoS | Remote + network fault, QoS off/on | Delay, drop, remote AoI |
| 14 Multimedia | Video fault, bitrate/FPS thay đổi | Effective FPS, display latency |
| 15 Control | Actuator fault, delay, Kp/Ki | Speed RMSE, E2E, collision |
| 16 Integrated | CPU fault; degradation off/on | Compare task miss, video FPS, movement |

Báo cáo: mục tiêu, cấu hình và seed, giả thuyết, kết quả (CSV/JSON), đồ thị, đánh giá theo từng chỉ tiêu, giới hạn mô hình, hướng cải tiến. Các preset là cấu hình khởi đầu, không phải bài hướng dẫn lý thuyết đầy đủ.
