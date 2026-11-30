# 기기 리서치 #7

[수집 이슈](https://github.com/recrack/homelab-devices/issues/7)의 출처를 모델이 검토했습니다.

## LineageOS Kiosk Satellite Edition (Echo Dot 3세대) 2026.11.4

- 확인 내용 · 릴리스 노트에 따르면 매일 새벽 3\~4시에 10초마다 반복 실행되던 저장소 trim이 하루 한 번만 실행되도록 수정되었고, 로컬 DNS 이름이 해석되지 않을 때 Android Private DNS를 끄는 방법이 가이드에 추가되었다.
- 근거 범위 · 프로젝트 자체 릴리스 노트이며 독립 검증은 아니다. R0rt1z2 언락과 TWRP 3.7.0\_9-0, Kiosk Satellite 2026.11.17 이상이 필요하다.
- 출처 · GitHub 릴리스 <https://github.com/jxlarrea/lineageos-echo-kiosk-satellite/releases/tag/donut-2026.11.4>
