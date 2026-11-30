# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trước dãy nhà bo góc, xe buýt chắn ngang hai vạch vàng và người đi bộ đã ra đến làn bên phải. Trời tối, mặt đường loang sáng nhẹ, nhưng hầu như không thấy mưa hay xe khác.
- Nhận xét nhãn: Mask và box bám thân xe buýt (#1, 98,6%) và người đi bộ (#3, 100%). Hai box chồng nhau vì người đứng trước thân xe. Giữ cả hai.
- Cần cải thiện kịch bản: Giữ vị trí xe buýt, thu thêm khung trước đó khi người mới ló ở mép xe. Tăng mưa từ 42 lên 60 ở một lượt để so dấu hiệu mưa trên cùng đoạn đường.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt bắc ngang đoạn đường sát tường đá. Tán cây bên trái che một phần thân xe, người đã đi đến gần bánh trước. Có phản sáng rõ dưới gầm nhưng không thấy vệt mưa rõ.
- Nhận xét nhãn: Box xe bao cả vùng tán cây nằm giữa các phần thân xe còn thấy. Mask chừa vùng lá và visibility xe là 93,8%. Người đi bộ vẫn thấy đủ và box sát dáng.
- Cần cải thiện kịch bản: Lùi điểm dừng xe khoảng 2 m theo làn ngang để tán cây che ít hơn, rồi thu thêm một biến thể giữ nguyên vị trí cây để đối chiếu mức che.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Tại giao lộ có nhiều đèn cao, người đứng gần vạch vàng và thân xe buýt chắn ngang phía sau. Đường thoáng, sáng khá đều và vắng xe, nên dấu hiệu đêm mưa yếu.
- Nhận xét nhãn: Box và mask bám xe buýt và dáng người mảnh giữa đường. Người còn thấy 99,9%. Không thấy ô tô đủ rõ trong ảnh để thêm box.
- Cần cải thiện kịch bản: Thêm hai xe trên đường cắt ngang ở nền và thu thêm một lượt khi người còn sát mép xe buýt, trước khi tới vạch giữa.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Người đi bộ ở sát bó vỉa bên trái, trước bánh sau xe buýt. Thân và tán cây che góc sau xe buýt. Một ô tô đỏ chạy trên đường cong bên phải, làm bối cảnh có giao thông rõ hơn.
- Nhận xét nhãn: Mask xe buýt chừa phần bị cây che (92,6%). Box người ở bó vỉa và box ô tô đỏ phía phải đều nhận diện được, giữ cả ba.
- Cần cải thiện kịch bản: Đặt hai mốc thu lúc người còn trên bó vỉa và lúc bước xuống làn. Giữ xe đỏ đi ngang ở phía sau để so hai giai đoạn của tình huống.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất gần, thân chiếm phần lớn nửa trên ảnh. Người ở gần hai vạch vàng, bên phải có vỉa hè và bồn hoa. Thấy mặt đường ẩm nhưng ít khoảng trống quan sát xe khác.
- Nhận xét nhãn: Box và mask của người và xe buýt bám hình. `car#4` dưới gầm chỉ lộ 1,2%, box 77×5 px. Đánh dấu bỏ qua khi tạo nhãn phát hiện xe vì dải quá mỏng để nhận ra ô tô.
- Cần cải thiện kịch bản: Đặt thêm góc thu ở khoảng cách 15 m thay cho lượt 10–12 m và dịch xe con theo làn để một phần thân lộ bên đầu xe buýt.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt ngang qua đoạn đường cong cạnh nhà mái đỏ và hàng rào. Người hiện rõ ở phần phải của thân xe, còn nền trái khá tối và không thấy xe đang lưu thông.
- Nhận xét nhãn: Người đủ hình (100%), box không tràn sang bánh trước. Mask xe buýt bám thân và bánh, visibility 98,5%. Giữ hai nhãn.
- Cần cải thiện kịch bản: Cho người đi từ phía hàng rào ra lòng đường và lấy mẫu từ lúc sát lề tới lúc băng ngang. Thử thêm lượt bật đèn chiếu gần của xe gắn camera.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Tại góc tòa nhà đỏ, có ô tô xanh sẫm sát mép trái và một mảnh xe khác dưới gầm xe buýt. Người chính đã hiện rõ gần giữa đường.
- Nhận xét nhãn: Giữ `car#12` ở mép trái (93,5%), dù box chạm biên ảnh. `car#7` dưới gầm chỉ còn 18,3%, cao 18 px, nên đánh dấu bỏ qua nếu lọc nhãn phát hiện. Box người và xe buýt bám vật.
- Cần cải thiện kịch bản: Chỉnh thời điểm xe phía sau đi qua để nó lộ từ bên hông xe buýt ở vài khung thay vì chỉ hiện một dải dưới gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm có tường gạch trắng và cột lớn bên trái. Sàn bóng dưới đèn trần, người đi ở vùng sáng yếu hơn. Đây là biến thể ánh sáng hầm, dấu hiệu mưa chủ yếu đến từ mặt đường ướt.
- Nhận xét nhãn: Giữ box xe buýt và người. `car#2` dưới đuôi xe chỉ còn 3,1%, box 38×9 px. Vệt đỏ trên cột và sàn không phải phần thân ô tô cần gán thêm.
- Cần cải thiện kịch bản: Thu một chuỗi từ ngoài cửa hầm vào trong, từ trước lúc đến cột đến khi qua cột, để có cả mưa ngoài trời và chuyển tiếp ánh sáng.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt ngang đường cạnh dãy nhà trắng. Người đang bước qua vạch trắng phía phải, kính xe sáng lốm đốm theo hậu cảnh. Chưa thấy phương tiện khác trong khung.
- Nhận xét nhãn: Mask xe buýt và người tách theo đường viền nhìn thấy, dù box người nằm chồng lên thân xe. Các mảng sáng trong kính không cho thấy đối tượng riêng đủ rõ để gán.
- Cần cải thiện kịch bản: Đặt một xe đang đi ở làn phía sau và lấy thêm khung nó ló ra tại mép trái xe buýt. Giữ vị trí người băng qua vạch trắng để đối chiếu.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong khu dân cư có dải cỏ bên phải. Người đi gần bánh sau xe buýt và áo tối hòa với bánh. Trời tối nhưng mặt đường phản quang yếu.
- Nhận xét nhãn: Box `person#3` vẫn bám từ đầu tới chân dù nền phía sau tối. Box và mask xe buýt thấy rõ (98,0%). Giữ nhãn người như mẫu tương phản thấp.
- Cần cải thiện kịch bản: Giữ lộ trình ở cua, giảm mặt trời từ −8° xuống −12° ở một lượt và thay người bằng mẫu áo sáng ở lượt đối chứng.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt chắn đoạn đường thẳng cạnh tường gạch, đèn đường và cây nhỏ. Người ở giữa các làn, mặt đường có mảng bóng nhưng không thấy giao thông phụ.
- Nhận xét nhãn: Người (#3, 100%) có box 38×115 px và mask bám dáng. Xe buýt gần như đủ thân (98,9%) và không có box xe phụ trong khung.
- Cần cải thiện kịch bản: Thêm một ô tô cùng chiều ở sau xe buýt và điều chỉnh vị trí để nó lộ bên phải trong một số khung, vẫn giữ người ở làn giữa.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Ở phố có dãy cửa cuốn, xe buýt rất gần mép trái và người đã đi sang phía trái vạch vàng. Đèn và thân xe sáng rõ, đường bên phải còn trống.
- Nhận xét nhãn: Box xe vẫn nằm trong biên ảnh (97,8%) và người nhìn đủ (100%). Mask tách chân người khỏi bánh sau, giữ hai nhãn.
- Cần cải thiện kịch bản: Chọn một lượt đặt xe buýt xa hơn khoảng 3 m và thu cả lúc người còn giữa hai làn, để có thay đổi về tỷ lệ xe và vị trí người.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đèn tạo quầng nhẹ trên đường sát tường đá, có vệt sáng gắt bên phải. Xe buýt chắn gần kín đường, người đã lộ giữa làn. Một phần xe con thấy ở mép trái xe buýt.
- Nhận xét nhãn: `car#2` dưới gầm chỉ 2,8% (80×6 px), nên đánh dấu bỏ qua khi lọc. `car#17` lộ 26,5% ở mép trái (23×29 px), giữ có cờ che khuất nếu kiểm tra ảnh gốc còn nhận ra xe. Box người sát dáng.
- Cần cải thiện kịch bản: Dời xe phụ sang trái khoảng 1 m để tăng phần thân nhìn thấy. Thu thêm một lượt xoay đèn chiếu ra khỏi tường để giảm điểm chói.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Người băng gần nửa trái khung, xe buýt chắn ngang và ô tô đỏ đi qua đường cong bên phải, chạm mép ảnh. Vệt đèn nổi trên mặt đường, trời tối rõ.
- Nhận xét nhãn: Box `car#14` áp mép phải nhưng còn thấy 96,8%, nên giữ. Mask người tách khỏi xe buýt và cả hai vật chính vẫn rõ.
- Cần cải thiện kịch bản: Thu ô tô đỏ sớm hơn khoảng nửa giây để có thêm khung xe nằm trọn trong ảnh, rồi giữ khung sát biên như ca cắt mép.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người đã đến gần bánh trước và đầu xe buýt sát bờ tường bên phải. Một mảng phản sáng nằm giữa đường, cảnh ngoài trời tối nhưng thiếu xe phụ nhìn thấy.
- Nhận xét nhãn: Người rất rõ (99,9%), box vẫn sát dáng khi chồng hình với bánh trước. Mask xe buýt bám thân và bánh (98,1%).
- Cần cải thiện kịch bản: Dời điểm dừng xe buýt ra xa tường khoảng 1 m để có khoảng hở, rồi cho một người phụ xuất hiện qua khoảng hở ở vài khung.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ngoài người đang băng đường còn có một người áo xanh đứng trên vỉa hè bên phải cạnh ghế. Mặt đường phản đèn, xe buýt chắn ngang đúng bố cục S‑01.
- Nhận xét nhãn: Hai người có mask và box riêng, visibility lần lượt 99,9% và 100%. Người trên vỉa hè vẫn thuộc lớp `person`, dù không băng qua. Giữ cả hai và xe buýt.
- Cần cải thiện kịch bản: Cho người trên vỉa hè đi dọc lề trong một lượt và đứng yên trong lượt đối chứng. Giữ quỹ đạo người băng đường để hai hành vi dễ phân biệt.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Trên đoạn có tường gạch, xe buýt nghiêng nhẹ so với vạch đường. Người đã qua gần bánh sau và khá nổi trên nền sáng. Ít dấu hiệu giao thông ngoài xe buýt.
- Nhận xét nhãn: Mask và box người đứng tách rõ ở mép bánh, visibility 100%. Xe buýt giữ đủ phần thân nhìn thấy (98,4%).
- Cần cải thiện kịch bản: Tạo hai hướng băng qua đối nhau trên cùng đoạn và thu thêm lúc người quay mặt về phía camera để đa dạng tư thế.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt chiếm bề ngang lớn cạnh hàng rào và cây. Người bước qua làn có mũi tên rẽ phải; phản chiếu đèn trên mặt đường khá rõ.
- Nhận xét nhãn: Người và xe buýt đều có mask riêng, box bám hình. Box xe gần kín bề ngang do góc nhìn và cỡ vật, visibility 98,6%.
- Cần cải thiện kịch bản: Tăng khoảng cách camera tới xe buýt lên 16 m ở một lượt để thấy thêm làn rẽ và cho một xe con đi qua làn đó trước khi người bước ra.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Cảnh giao lộ có đèn đỏ và nhà gạch, mặt đường phản sáng. Người đứng nghiêng gần giữa ảnh, nằm trước thân xe buýt. Hai bên giao lộ vẫn khá vắng.
- Nhận xét nhãn: Box người chỉ rộng 27 px nhưng cao 126 px và visibility 100%, phù hợp dáng nhìn nghiêng. Giữ nhãn này và mask xe buýt.
- Cần cải thiện kịch bản: Bắt đầu thu khi đèn đang đỏ rồi tiếp tục qua pha xanh, thêm một xe dừng ở đường giao để tạo bối cảnh chuyển pha có giao thông.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt nằm dưới dầm cầu, đầu xe gần cột tròn bên phải. Người đã bước đến trước nửa đầu xe và mặt đường dưới dầm được chiếu khá sáng.
- Nhận xét nhãn: Mask xe buýt chừa cột và nền xung quanh. Box người sát tay chân khi đứng trước bánh (100%). Giữ cả hai nhãn.
- Cần cải thiện kịch bản: Dời quỹ đạo người hướng về phía cột và lấy thêm khung trước, trong và sau khi cột che một phần dáng người.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ở giao lộ dưới cầu, ô tô phía trái lộ đầu xe với đèn pha sáng, xe buýt chắn phần còn lại. Người băng qua gần vạch vàng.
- Nhận xét nhãn: Giữ `car#4` lộ 58,0% và gắn cờ che khuất. `car#2` dưới gầm chỉ còn 0,1% (6×2 px), nên đánh dấu bỏ qua khi lọc. Box người và xe buýt bám vật.
- Cần cải thiện kịch bản: Điều chỉnh thời điểm xe bên trái tới giao lộ để có ba khung so sánh: vừa lộ đèn, lộ đầu xe và lộ trên nửa thân.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cột hầm lớn bên trái che đuôi xe buýt, còn đầu xe và tường bên phải sáng dưới đèn trần. Người đi gần bánh trước, ở vùng sáng hơn chân cột.
- Nhận xét nhãn: Xe buýt còn 86,2% nhìn thấy. Box tới sát cạnh cột và mask chừa phần bị cột che. Người nhìn đủ (100%), giữ cả hai.
- Cần cải thiện kịch bản: Cho camera tiến thêm 2–3 m qua mép cột, lưu khung trước và sau dịch chuyển để so mức che xe buýt trong cùng cảnh.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới dầm cầu, thân xe buýt sáng rõ trước dãy cửa xanh. Người đang bước gần vạch sang phía vỉa hè. Ánh sáng khá đồng đều, mưa chưa thể hiện rõ trong vùng có mái che.
- Nhận xét nhãn: Mask người và xe buýt bám đường viền nhìn thấy, visibility 100% và 98,4%. Không thấy xe phụ có hình dạng rõ trong khung.
- Cần cải thiện kịch bản: Cho người băng ở rìa vùng chiếu sáng của dầm và thu một biến thể ngoài vùng mái để so khả năng thấy người dưới mưa.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột giữa hầm tách hình xe buýt thành hai mảng. Người đứng trong bóng tối sát mặt cột, trong ảnh gốc chỉ dễ nhận ra khi nhìn kỹ.
- Nhận xét nhãn: Mask bus đúng là hai mảng cùng một ID (66,0% nhìn thấy). Box bắc qua vùng cột vì bao cả hai mảng. Mask người vẫn có đủ dáng (100% hình học), nhưng độ tương phản trong RGB thấp. Giữ và ghi chú ca khó.
- Cần cải thiện kịch bản: Cho người đi từ vùng tối cạnh cột ra vùng được đèn trần chiếu tới. Thu cả hai vị trí để kiểm tra riêng ảnh hưởng của ánh sáng.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Có vạch sang đường nổi rõ trên mặt đường tối ướt. Người băng trước đầu xe buýt. Một ô tô đỏ lộ ra bên phải và đèn của nó quét qua đường.
- Nhận xét nhãn: Giữ `car#6` còn 45,7% với cờ che khuất. `car#2` chỉ có box 3×3 px (0,2%), nên đánh dấu bỏ qua. Mask người vẫn tách rõ trong lớp nhãn dù dáng khá tối trên RGB.
- Cần cải thiện kịch bản: Giữ vạch sang đường, thêm các khung người bắt đầu bước từ lề và cho xe đỏ lộ rõ hơn ở nhịp sau.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới dầm cầu có đường cong về trái, đèn và các mảng phản chiếu sáng rõ. Người ở gần giữa khung, xe buýt chiếm phần lớn chiều ngang.
- Nhận xét nhãn: Mask người và xe buýt bám dáng. `car#4` ở rất xa bên trái được ghi 100% visibility, nhưng box chỉ 9×4 px. Nên đánh dấu bỏ qua khi lọc theo kích thước.
- Cần cải thiện kịch bản: Cho thêm một xe chạy về phía camera dọc theo cua, lưu các khung từ lúc xe còn rất xa đến khi nó đủ lớn để nhận rõ.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Vách lớn bên trái che đuôi xe buýt. Người ở ngay rìa bóng tối, gần hòa vào nền. Phản chiếu trên đường và đèn sát tường bên phải rõ hơn dáng người.
- Nhận xét nhãn: Xe buýt còn 79,7% và mask dừng ở mép vách. Box người bám dáng (100% hình học), nhưng RGB khó nhận ra do thiếu sáng. Giữ mẫu này để kiểm tra ca tối.
- Cần cải thiện kịch bản: Dịch người ra khỏi mép vách khoảng 0,5–1 m qua từng lượt và thu thêm biến thể đèn chiếu gần để so độ rõ của dáng người.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Người chính đã gần tới đầu xe buýt. Một người khác đứng sát lề trước dãy nhà nhiều tầng bên phải. Đường khá sáng và vắng các phương tiện khác.
- Nhận xét nhãn: Hai người đều có mask và box riêng, cùng lớp `person`. Người bên phải gần như nhìn đủ (99,9%) và nhận ra được, nên giữ dù ở xa hơn.
- Cần cải thiện kịch bản: Cho người ở lề đi dọc theo mặt tiền trong một lượt, rồi thu biến thể họ bước xuống đường sau người chính để kiểm tra bối cảnh nhiều người.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt chắn ngang giao lộ, đầu xe sát cột đèn trắng. Người trước bánh sau có màu áo gần với nền tối. Có phản sáng ở vùng bánh trước, nhưng hiện tượng mưa khó thấy.
- Nhận xét nhãn: Box người sát dáng (100%) và mask tách khỏi bánh sau. Box xe buýt kéo tới gương ở đầu xe, mask theo thân và bánh (98,2%).
- Cần cải thiện kịch bản: Đổi góc xe buýt lệch thêm khoảng 10° ở một lượt để thấy mặt trước rõ hơn và giữ một lượt ngang như ảnh để so tỷ lệ che.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đường sát tường đá, vùng đèn trắng trên tường bên phải rất gắt. Người đi gần bánh trước. Dưới đuôi xe buýt chỉ thấy một vệt xe phụ rất thấp.
- Nhận xét nhãn: Mask người và xe buýt bám hình. `car#2` chỉ lộ 9,4% trong box 81×11 px, khó nhận dạng từ RGB. Đánh dấu bỏ qua khi lọc nhãn phát hiện và giữ hai nhãn chính.
- Cần cải thiện kịch bản: Dịch xe phụ để lộ bên trái đuôi xe buýt thay vì dưới gầm. Giảm cường độ hoặc đổi hướng đèn hắt tường ở một lượt để thử ảnh hưởng của vùng chói.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: Dấu hiệu mưa thường chỉ thể hiện qua mặt đường phản sáng. Bố cục xe buýt chắn ngang và người đi bộ đã lộ toàn thân lặp lại nhiều. Một số box `car` chỉ bao một dải mỏng dưới gầm xe buýt hoặc vài pixel ở xa, khó nhận dạng trên ảnh gốc.
- Tình huống còn thiếu: Người vừa ló ra từ sau xe buýt, người bị che một phần trong lúc băng qua và cảnh đêm mưa có nhiều xe cùng lưu thông.
- Đề xuất kịch bản cho lần chạy sau: Thu một chuỗi từ lúc người còn khuất đến khi băng qua hết làn. Thay đổi vị trí xe buýt, hướng băng qua và mật độ xe giữa các lượt. Ở một lượt đối chiếu, giữ bố cục và tăng mức mưa từ 42 lên 60 để so mức độ thể hiện của mưa trên ảnh.
