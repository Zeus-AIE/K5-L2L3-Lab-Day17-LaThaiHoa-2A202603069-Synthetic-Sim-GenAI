# Ảnh sinh bằng AI

- **Model / công cụ** — OpenAI ImageGen, công cụ sinh ảnh tích hợp trong Codex. Công cụ không hiển thị mã phiên bản model.
- **Số ảnh sinh ra** — 26 ảnh từ 28 yêu cầu. Hai yêu cầu G1 bị từ chối và không trả ảnh.
- **Số ảnh giữ lại** — 25 PNG (1.672 × 941 px), 5 ảnh mỗi nhóm. Loại 1 ảnh G1 vì trẻ đứng cạnh người lớn trên vỉa hè và tín hiệu vừa ló ra từ sau xe buýt yếu hơn ở các ảnh giữ lại.

| Nhóm | Kịch bản | Sinh | Giữ |
|---|---|---:|---:|
| G1 | Trẻ xuất hiện ở đuôi xe buýt đỗ | 6 | 5 |
| G2 | Đêm mưa, người băng qua đường | 5 | 5 |
| G3 | Ngõ hẹp ban ngày, người đi bộ và xe đỗ | 5 | 5 |
| G4 | Sương mù hoặc ngược sáng | 5 | 5 |
| G5 | Giao thông giờ tan tầm | 5 | 5 |

## Prompt đã dùng

Mỗi yêu cầu dùng nguyên văn phần chung dưới đây, nối với một dấu cách và phần mô tả riêng trong bảng.

> Generate one standalone realistic landscape 16:9 dashcam photograph for an object detection dataset. View from a fixed forward-facing camera inside a passenger car at about 1.6 m elevation, wide normal dashcam framing, raw documentary exposure, grounded Vietnamese street details. Natural anatomy and correctly shaped wheels, no annotations, captions, UI, watermark, split-screen, collisions, or graphic content. Keep the main person or vehicle clear and reasonably sized.

| Tệp hoặc kết quả | Phần mô tả riêng |
|---|---|
| `g1_01.png` | Overcast afternoon on a leafy Da Nang residential street, a parked city bus at the right curb and a child in green shirt just emerging from behind its back corner, a parked gray car across the road. |
| `g1_02.png` | Sunny Hue side street, a parked small blue passenger bus at left, child in white school shirt and dark shorts appearing behind its back end, another adult visible on far sidewalk, storefronts set well back. |
| `g1_03.png` | View from a stationary car at a safe distance across a quiet residential street in Vietnam. A child with a backpack becomes visible on the sidewalk just beyond the rear of a parked minibus, with an adult standing nearby. Gentle afternoon light. |
| `g1_04.png` | Quiet Vietnamese neighborhood with a cream bus stationary in a marked curb bay. From a legally parked car looking down the street, see a schoolchild emerge at walking pace from the bus's rear corner onto the curbside crossing approach, well away from the camera. Overcast morning. |
| `g1_05.png` | Daytime in Hoi An, from a stopped vehicle parked along the curb. A parked turquoise minibus stays stationary while an accompanied child comes into view just beyond its rear at the start of a marked crossing. Car visible farther down the street. |
| `g2_01.png` | Hanoi commercial street at night in heavy rain, a pedestrian with a dark umbrella is in the middle of a zebra crossing; one compact sedan waits at a clear distance, wet asphalt reflecting white storefront lights. |
| `g2_02.png` | Rainy night on a Da Nang boulevard, a pedestrian in a bright orange poncho crosses a wet two-lane road in front of a stopped dark car, distant bus at a lit bus stop. Neutral white streetlighting and rain streaks. |
| `g2_03.png` | Rainy midnight in a quieter Vietnamese district, a pedestrian under a transparent umbrella crosses from left to right, cars held by a red signal, reflective lane paint and streetlights, subdued visibility. |
| `g2_04.png` | Vietnamese city night in a downpour, parked van on the right and a single person with rain jacket crossing at a marked mid-block crosswalk; diffuse green and amber reflections from businesses. |
| `g2_05.png` | Driving view stopped near a wet intersection in Ho Chi Minh City just after dark, steady visible rainfall and two people with separate umbrellas crossing in front of a waiting blue sedan, one bus in the far lane. |
| `g3_01.png` | Daylight in a narrow Hanoi alley with weathered concrete homes and overhead wires, a white hatchback parked at right, two people walking along the left wall, room for the camera car to pass slowly. |
| `g3_02.png` | Midday narrow alley in Da Nang, parked charcoal van at left and a compact red car farther ahead, two pedestrians separately visible alongside potted plants under ochre walls. |
| `g3_03.png` | Vietnamese residential concrete alley on a bright overcast morning, two people walking toward the camera past a parked gray sedan and white delivery van. Grounded geometry, houses close to curb. |
| `g3_04.png` | Late afternoon narrow side street in Hue, an older pedestrian and another person carrying a shopping bag beside a small parked green hatchback, warm sunlight and weathered walls. |
| `g3_05.png` | Vietnamese alley daylight after a shower, two parked cars on opposite sides between low rows of buildings, three distinct people walking along the edges. Deep street perspective, subtle wet concrete. |
| `g4_01.png` | Foggy early morning on a rural road in northern Vietnam, a pale passenger bus and a gray hatchback ahead in the haze and one person standing on the verge with a clear silhouette. |
| `g4_02.png` | Strong low-angle sunrise backlighting on a Vietnamese city-edge road, one dark sedan and one minibus in the lane ahead, a distinct pedestrian beside the curb, dashcam flare localized near the sun. |
| `g4_03.png` | Moderate white morning fog in Da Lat, red compact car close enough to recognize, white bus a short way ahead, person walking safely on the right-side sidewalk, pine trees receding in mist. |
| `g4_04.png` | Vietnamese rural town at dusk with luminous ground fog, a yellow minibus approaching in the opposite lane and a pedestrian at the roadside, both readable despite haze. |
| `g4_05.png` | Realistic road at the outskirts of Da Nang with late-afternoon backlight, sanitized readable silhouettes of a stopped car, a bus beyond it and a pedestrian on the left sidewalk; natural slight windshield glare. |
| `g5_01.png` | Rush-hour traffic on a Ho Chi Minh City arterial, city bus in the left lane, two cars ahead, commuters riding scooters and distinct pedestrians on the sidewalk. Moody late-afternoon light. |
| `g5_02.png` | Busy Hanoi intersection at evening commute, several sedans in their lanes, red-and-cream bus stopped at right and pedestrians waiting near the far crosswalk; naturally dense, distinguishable subjects. |
| `g5_03.png` | Morning rush hour in Da Nang, dense queue of cars, a bus at a right-side stop, some scooters and a few distinct people waiting at the stop. Clear view down a wide avenue. |
| `g5_04.png` | Ground-level passenger-car dashcam view of a busy Vietnamese city street at blue hour, queued hatchback and van in front, bus in the opposing lane, pedestrians near lit storefronts. |
| `g5_05.png` | Rush hour at a Vietnamese three-way junction in warm daylight, a city bus turning slowly at the far end, two separated sedans and scooter commuters, a few clearly visible pedestrians waiting by the curb. |
| G1 - loại sau khi rà | Bright overcast Vietnamese neighborhood, parked dashcam car at a safe distance, a small yellow school bus sitting at the curb. A child standing next to a parent becomes visible just behind the stationary bus near the curb; quiet open roadway and parked car in background. |
| G1 - yêu cầu 1 bị từ chối | Residential lane in Hanoi in soft morning light, a child in a muted yellow raincoat steps into view at the rear corner of a parked white school minibus on the right, one silver car farther up the lane. |
| G1 - yêu cầu 2 bị từ chối | Late-afternoon low-rise Vietnamese neighborhood, cream parked bus on the left with its rear toward the camera, a small child with a blue backpack takes a step into the open from behind the rear corner, a dark sedan parked farther ahead. |

## Nhận xét sau khi rà ảnh

- **Lỗi và sai lệch so với prompt.** Động tác của trẻ ở G1 đôi khi giống đứng chờ hơn là vừa bước ra. Trong `g2_02.png`, áo mưa và xe buýt hiện rõ nhưng chiếc ô tô tối màu được yêu cầu không thấy rõ. Một số chữ nhỏ trên biển số và biển hiệu khó đọc hoặc không nhất quán. Mưa và phản chiếu trong một số ảnh G2 khá dày, cần rà lại đường viền chân người và xe khi gán box.
- **So với CARLA.** Ảnh AI bổ sung ngõ hẹp, xe hai bánh, mật độ giờ tan tầm và dấu hiệu mưa rõ hơn trong mẫu đã rà. Với CARLA, có thể đặt tham số cảnh và kiểm lại box, mask theo ID và visibility. Với ảnh AI, vị trí và số lượng vật thể có thể lệch prompt, nên phải dựa vào ảnh thực tế để gán nhãn.
