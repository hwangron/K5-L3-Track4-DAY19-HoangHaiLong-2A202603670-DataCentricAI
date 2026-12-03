# Bonus — Lab 19

## ⭐ C — v1 + đêm giả so với A, B (test niêm phong)

| mo_hinh | mAP50_tat_ca | mAP50_toi | recall_toi | recall_nguoi_toi |
|---|---|---|---|---|
| A · D19-v1 | 0.287 | 0.271 | 0.329 | 0.270 |
| B · D19-v2 | 0.302 | 0.303 | 0.338 | 0.272 |
| C · v1 + đêm giả | 0.294 | 0.287 | 0.348 | 0.303 |

Ở lát tối, recall người của C là 0.303, cao hơn B (0.272) và cao hơn A (0.270); mAP50 tối của C là 0.287, thấp hơn B (0.303) và cao hơn A (0.271); mAP50 toàn test của C là 0.294, thấp hơn B (0.302) và cao hơn A (0.287). Số dương giả mỗi khung ở lát tối: C 20.595, A 21.143, B 14.214. C và B cùng 602 khung train, nhưng B nhận 60 khung pool từ phiên thật còn C nhận 60 khung ban ngày làm tối nhân tạo; mAP50 tối của B là 0.303 so với C 0.287, nên đêm giả chưa thay được đêm thật về độ chính xác ở lát tối. Đêm giả chỉ làm tối đồng đều, ám xanh và thêm nhiễu lên cảnh ban ngày, chưa có đèn đường, lóa hay vùng đen kịt của đêm thật (xem Q6). Thận trọng: lát tối chỉ có 10 phiên có người, khoảng tin cậy recall người tối rộng (A 0.15 đến 0.38, B 0.14 đến 0.39), và chỉ một seed, nên chênh lệch recall người tối giữa C và B (0.032) chưa đủ chắc để kết luận.

## 🏠 Bài tập về nhà 1 — Tách rò rỉ khỏi khác miền

K = 550 khung train / 143 khung val, cùng khung và nhãn đã sửa như A, chia theo khung.

| mo_hinh | so_khung_train | mAP50_val_rieng | mAP50_test | khoang_val_test | mAP50_test_toi | recall_nguoi_toi |
|---|---|---|---|---|---|---|
| M0 · nhãn thô, chia khung | 656 | 0.307 | 0.303 | 0.004 | 0.302 | 0.253 |
| K · nhãn sửa, chia khung | 550 | 0.312 | 0.291 | 0.021 | 0.296 | 0.306 |
| A · nhãn sửa, chia phiên | 542 | 0.278 | 0.287 | -0.009 | 0.271 | 0.270 |

| mo_hinh | mAP50_val_theo_phien_cua_A | mAP50_test |
|---|---|---|
| K (chia khung) | 0.300 | 0.291 |
| A (chia phiên) | 0.278 | 0.287 |

| khoang_K | khoang_A | phan_do_ro_ri | ty_le_ro_ri_trong_khoang_K |
|---|---|---|---|
| 0.021 | -0.009 | 0.030 | 1.408 |

K dùng đúng khung và nhãn đã sửa của A nhưng chia theo khung (50 phiên chồng tập, A là 0): mAP50 val 0.312 so với test 0.291, khoảng val trừ test là 0.021; A (chia phiên) có val 0.278 so với test 0.287, khoảng -0.009. Phần do rò rỉ là 0.021 trừ (-0.009) = 0.030. Khoảng của A là -0.009, âm: val theo phiên của A khó hơn test (khác miền làm val thấp hơn test), nên rò rỉ không chỉ giải thích khoảng của K mà còn che đi khoảng âm này, và tỉ lệ 1.408 lớn hơn 1. Trên cùng val theo phiên của A, K đạt 0.300 còn A 0.278, nhất quán với việc K đã thấy các phiên đó (rò rỉ) nên bị thổi phồng, trong khi trên test K 0.291 so với A 0.287. Khoảng của M0 là 0.004, nhỏ, có thể vì nhãn thô, rò rỉ và khác miền bù trừ nhau. Thận trọng: chỉ một seed và khác biệt nhỏ, nên không dựa vào con số tuyệt đối.
