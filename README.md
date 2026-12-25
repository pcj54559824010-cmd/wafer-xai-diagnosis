# wafer-xai-diagnosis
## 진행 기록
- **Day 1 (12/21):** WM-811K 데이터셋(811,457장) 로드 완료, 컬럼 구조 확인(`trianTestLabel` 오타 및 중첩 배열 파악), 0번 웨이퍼 맵(45×48, none) 시각화 완료
- **Day 2 (12/22):** `failureType` 중첩 배열 파싱 완료 (라벨 보유 172,950장 / 21.3%, 실제 불량 8종 25,519장 / 3.1%), `Edge-Ring`(9,680장) vs `Near-full`(149장) 약 65:1 불균형 확인 및 300 DPI 분포 차트(`fig01_class_dist.png`) 저장
- **Day 3 (12/24):** 랜덤 분할 시 Lot 중복 누수율 98.49%(34,066/34,590장) 정량화, 동일 Lot(`lot44802`) 유사 불량 시각화(`fig02_same_lot_wafers.png`) 및 `StratifiedGroupKFold` 기반 Lot-disjoint Split(Train/Val/Test 누수 0%, `wm811k_lot_splits.csv`) 구축 완료
- - **Day 4 (12/25):** 9종 대표 웨이퍼 맵 갤러리 시각화(`fig03_pattern_gallery.png`), 8종 불량 패턴-반도체 8대 공정 원인 매핑표 정리, 웨이퍼 해상도 분포 분석(총 OOO가지 크기 확인, `fig04_wafer_sizes.png`)으로 1주차 EDA 완료
