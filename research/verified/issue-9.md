# 기기 리서치 #9

[수집 이슈](https://github.com/recrack/homelab-devices/issues/9)의 출처를 모델이 검토했습니다.

## LineageOS Kiosk Satellite Edition (Echo Dot 3세대) 2026.12.2

- 확인 내용 · jxlarrea 프로젝트 릴리스 노트에 따르면 이 버전은 Android가 mDNS로 .local 이름을 해석하도록 해 homeassistant.local:8123 주소를 사용할 수 있게 한다고 함.
- 근거 범위 · 프로젝트 자체 릴리스 노트이며 독립 검증은 아님. R0rt1z2 언락과 TWRP 3.7.0\_9-0, Kiosk Satellite 2026.11.17 이상 필요. 응답이 없으면 DNS 조회가 2초 지연됨.
- 출처 · GitHub 릴리스 <https://github.com/jxlarrea/lineageos-echo-kiosk-satellite/releases/tag/donut-2026.12.2>

## LineageOS Kiosk Satellite Edition (Echo Dot 2세대) 2026.12.3

- 확인 내용 · jxlarrea 프로젝트 릴리스 노트에 따르면 mDNS .local 해석이 추가되고, 2.4GHz 12·13번 채널 네트워크용으로 Wi-Fi 국가를 설정할 수 있게 됨(기본값은 미국).
- 근거 범위 · 프로젝트 자체 릴리스 노트이며 독립 검증은 아님. Wi-Fi 연결 중이면 국가 설정은 재시작 후 적용됨. USB 허브가 아닌 전용 어댑터 사용 권장.
- 출처 · GitHub 릴리스 <https://github.com/jxlarrea/lineageos-echo-kiosk-satellite/releases/tag/biscuit-2026.12.3>
