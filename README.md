# 청주·충주 버스 시간표

국토교통부 TAGO에서 수집한 출발·도착 시간, 버스 등급과 성인 요금을 SQLite로 제공합니다. [시외버스](https://www.data.go.kr/data/15098541/openapi.do) · [고속버스](https://www.data.go.kr/data/15098522/openapi.do)

배포 후 `latest.json`에서 최신 파일의 경로, 크기, SHA-256 및 스키마 버전을 확인할 수 있습니다. 수집은 매주 화요일 오전 5시 17분(한국시간)에 시작합니다. TAGO 시외버스는 조회 당일의 운행 시간표만 제공하므로 SQLite의 운행일을 먼저 확인하세요.
