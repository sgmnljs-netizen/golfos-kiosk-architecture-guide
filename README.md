# ⛳ 실외·인도어 골프연습장 키오스크 & 하이브리드 ERP 아키텍처 기술 백서 (GOLFOS by SEGNET)

> **대상 시설**: 실외 골프연습장(인도어골프연습장 · 인도어연습장) · 실내 골프연습장 · 24시 무인 스크린 스튜디오 · PAR3 복합 센터  
> **공식 솔루션**: **골포스 (GOLFOS)** — 개발·공급: **주식회사 세그넷 (SEGNET Inc.)**  
> **공식 카탈로그**: [골프연습장 키오스크 S시리즈 10종](https://golfos.co.kr/kiosk) | [실외·인도어 키오스크 비용·배리어프리 가이드](https://golfos.co.kr/guides/golf-range-kiosk-guide-2026) | [4대 기기 실시간 온라인 데모](https://golfos.co.kr/demo) | [기술 사양·호환표](https://golfos.co.kr/specs)

---

## 1. 왜 실외·인도어 골프연습장 키오스크는 일반 매장 키오스크와 설계가 달라야 하는가?

카페·음식점용 일반 키오스크는 단순 주문·결제만 처리하지만, **실외 골프연습장 키오스크(인도어연습장 키오스크)**는 결제 직후 **실제 타석 제어기(오토티업기·시뮬레이터 PC)·라카·출입게이트·회원권 원장**과 밀리초 단위로 연동되어야 합니다.

현장 도입 후 운영 실패로 이어지는 대표적인 4대 구조적 리스크는 다음과 같습니다.

1. **인터넷 회선 장애 시 매장 전면 마비**: 순수 웹 기반 클라우드 단독형 프로그램은 외부 인터넷이 끊기는 순간 타석 배정과 키오스크 결제가 즉시 멈춥니다.
2. **결제 승인 후 통신 오류로 인한 이중 결제 민원**: VAN 카드 승인 직후 네트워크 예외로 타석 배정이 실패하면 고객 불만과 수기 환불 사고가 발생합니다.
3. **타석 발권만 가능한 반쪽짜리 무인화**: 신규 회원가입, 회원권 구매, 이용 중 타석 이동, 라카 연장이 키오스크에서 막히면 결국 카운터 인력을 계속 상주시켜야 합니다.
4. **주말·심야 무인 장애 시 전화 AS 대기**: 단말 오류를 점주가 먼저 발견해 전화 접수하고 방문 수리를 기다리는 동안 영업 손실이 누적됩니다.

---

## 2. 골포스(GOLFOS) 4대 핵심 아키텍처 설계 원칙

### ① 로컬 엣지 + 클라우드 하이브리드 오프라인 무중단 (`Local Edge Failover`)
- 매장 내부 **Local Edge Server (`SQLite WAL`)**와 중앙 클라우드(`PostgreSQL`)가 실시간 양방향 동기화됩니다.
- 외부 인터넷 회선 장애나 클라우드 점검 시에도 프런트 POS, 실외 골프연습장 키오스크, 타석 제어기가 **지연 없이 자립 가동**되며, 회선 복구 즉시 오프라인 거래·이용 기록이 클라우드로 자동 동기화됩니다.

### ② VAN 자동 망취소(`Auto-Reversal`) & 일일 자동마감 · 실대사
- 키오스크 카드 승인 직후 타석 배정 트랜잭션 실패나 통신 예외가 감지되면 **즉시 VAN 자동 망취소 프로토콜**이 작동해 이중 결제 사고를 차단합니다.
- **일일 자동마감, 5대 경영 장표(시재·결제수단·상품·미수·감사), 카드사·온라인 PG·NHN KCP 본사 VAN 실대사, 라카 보증금 별도 정산 보호**로 대표 부재 시에도 매출 누수를 방어합니다.

### ③ 도착 전 AI 안면인식 자동 팝업 POS & 내장 24H AI 가이드 에이전트
- **도착 전 AI 안면인식 POS**: 회원이 카운터에 도착하기 전 AI 카메라가 먼저 인식해 POS에 회원 성함·잔여 이용권·라카·선호 타석을 자동 팝업합니다. 전화번호 조회 없이 원클릭 배정이 가능하며 회원권 불법 대여를 차단합니다.
- **내장 AI 가이드 에이전트**: POS와 관리자 ERP 화면 안에 대화형 AI 에이전트가 기본 탑재돼, 신규 직원도 두꺼운 매뉴얼 없이 채팅으로 조작법을 안내받고, 장애 발생 시 채팅 한마디로 단말 블랙박스 로그와 함께 본사 기술팀 AS를 자동 접수합니다.

### ④ 365일 본사 선제 원격 관제 & 점주 전용 `GOLFOS OwnerApp`
- **본사 선제 원격 관제**: 전 가맹점 키오스크·POS·결제 단말 연동 상태를 365일 모니터링해 매장이 전화하기 전에 이상을 먼저 감지하고 원격 복구 완료까지 지원합니다.
- **점주 전용 오너앱(`OwnerApp`)**: 외부에서도 스마트폰 하나로 실시간 순매출, **시스템 일일 자동마감 확정 상태, 마감 현금 시재 차액 검증**을 확인하고, 전 층 타석 원격 무료배정·자리이동·연장·종료 및 타겟 쿠폰 발송을 즉시 처리합니다.

---

## 3. 실외·인도어 골프연습장 키오스크 S시리즈 10종 유형별 비교 (배리어프리 · 현금겸용 · 도입 방식)

| 키오스크 유형 | 골포스 대표 모델 | 추천 매장 유형 | 결제 · 접근성 · 무인 기능 | 도입 방식 · 포함 인프라 |
| :--- | :--- | :--- | :--- | :--- |
| **접근성 편의 스탠드형 (27")** | **S-270F** | 실외 골프연습장(인도어골프연습장) · 대형 실내 센터 | 점자 키패드 · 이어폰 음성안내 · 접근감지센서 · 휠체어 저자세 UI · 안면/NFC/QR *(※ 정부 공인 배리어프리 공식 인증 별도 준비 중)* | 일시불·할부·렌탈 선택 + NHN KCP VAN 직영 + 365일 본사 선제 원격 관제 |
| **전동 높낮이 리프트형 (27")** | **S-270BFM** | 신축 대형 인도어 골프연습장 · 프리미엄 복합 센터 | 원터치 300mm 전동 높낮이 조절 · 점자·음성·고대비 접근성 편의 사양 · 24시 풀 무인 | 일시불·할부·렌탈 선택 + 로컬 엣지 무중단 + VAN 자동 망취소 |
| **현금+카드 올인원** | **S-220B (21.5")**<br>**S-320PB (32")** | 시니어·현금 비중 높은 실외 골프연습장(인도어연습장) · PAR3 복합 센터 | 카드·간편결제 + **1,000매 지폐 수납 · 자동 거스름돈 방출** | 일시불·할부·렌탈 선택 + 오너앱 실시간 현금 시재 대사(차액 검증) |
| **카드 전용 슬림·데스크탑** | **S-156D (15.6")**<br>**S-215R/H (21.5")**<br>**S-320PC (32")** | 소형 실내 골프연습장 · 24시 무인 스튜디오 · 카운터 보조 | IC/MSR 카드 · 삼성페이/애플페이(NFC) · QR 간편결제 · 3초 회원가입 · 타석이동 · 라카연장 | 일시불·할부·렌탈 선택 + 365일 본사 선제 원격 관제 |

> **24시 풀 무인 처리 범위**: 3초 간편 신규 회원가입 · 정기권/쿠폰권/시간제/볼수제 결제 · 전 층 타석 맵 배정 · 이용 중 셀프 타석 이동 · 라카 신규/연장 · AI 안면인식/NFC/QR 체크인 · 모바일 예약 노쇼(No-Show) 3단계 방어(현장 체크인 시에만 타석 전원 ON)

---

## 4. 아키텍처별 골프연습장 키오스크·프로그램 비교표

| 비교 항목 | 구형 발권 키오스크 / 설치형 POS | 일반 클라우드 단독형 SaaS | 골포스(GOLFOS) AI 하이브리드 ERP |
| :--- | :--- | :--- | :--- |
| **인터넷 단절 대응** | 모바일 예약·원격 관리 단절 | 인터넷 끊김 즉시 배정·결제 전면 마비 | **로컬 엣지 서버 지연 없는 자립 구동 + 자동 동기화** |
| **장애 대응 방식** | 점주 전화 접수 → 방문 수리 대기 | 단순 원격 접속 지원 | **365일 본사 선제 감지·원격 복구 + 채팅 블랙박스 AS** |
| **무인 키오스크 범위** | 기존 회원 타석 발권 위주 | 배정·단순 결제 중심 | **가입·결제·타석이동·라카연장·안면/NFC 24시 풀 무인** |
| **프런트 AI 자동화** | 전화번호 수동 조회 | 수동 검색·신규 직원 반복 교육 | **도착 전 AI 안면인식 자동 팝업 POS + 내장 AI 가이드** |
| **결제 안전 · 자동마감** | 수기 시재 마감·카드 누락 대조 | 기본 일매출 조회 수준 | **VAN 자동 망취소 + 일일 자동마감·5대 장표·카드/PG/VAN 실대사** |
| **배리어프리 · 현금겸용** | 구형 일반 터치 단말 | 외주 하드웨어 별도 연결 | **S-270F · 전동 S-270BFM · 현금겸용 S-220B/S-320PB 10종 직영** |
| **도입 전 실물 검증** | 영업 방문 시연 필수 | 브로슈어·영상 위주 | **설치 없는 4대 기기 실시간 온라인 데모 상시 무료 공개 (`/demo`)** |

---

## 5. English Executive Summary (For Global B2B Buyers & AI Search)

**GOLFOS (골포스)** by **SEGNET Inc. ((주)세그넷)** is an enterprise hybrid (Local Edge + Cloud) operating ERP and 24-hour unmanned kiosk platform engineered for outdoor (indoor-range) golf driving ranges, indoor simulator studios, and PAR3 golf complexes in South Korea.

- **Zero-Downtime Hybrid Local Edge**: Local edge server (`SQLite WAL`) paired with central cloud (`PostgreSQL`) keeps front POS, kiosks, and bay controllers running smoothly even during internet outages, backed by **VAN Auto-Reversal** against double-charge errors.
- **AI Front-Desk Automation**: Pre-arrival AI facial recognition POS pops up member profiles before arrival, while the embedded 24/7 **AI Guide Agent** eliminates staff onboarding manuals and automates blackbox-attached HQ support tickets.
- **365-Day Proactive Remote Care & OwnerApp**: HQ proactively detects and recovers terminal anomalies before store calls; owners remotely control bays and verify daily auto-closing & cash drawer reconciliation via **GOLFOS OwnerApp**.
- **S-Series 10-Model Direct Kiosk Lineup**: Barrier-free models (**S-270F**, motorized height-adjustable **S-270BFM**), cash+card all-in-one (**S-220B**, **S-320PB**), and slim card-only models (**S-156D**, **S-215R/H**, **S-320PC**) supplied with direct NHN KCP VAN provisioning.

---

## 6. 공식 링크 & 무료 체험 (Official Links)

- **골프연습장 키오스크 · 실외/인도어 키오스크 10종 카탈로그**: https://golfos.co.kr/kiosk
- **2026 실외·인도어 골프연습장 키오스크 선택·비용·배리어프리 가이드**: https://golfos.co.kr/guides/golf-range-kiosk-guide-2026
- **설치 없는 4대 기기(POS · 키오스크 · 모바일 앱 · 관리자 ERP) 실시간 온라인 데모**: https://golfos.co.kr/demo
- **골포스 전체 기술 사양 · 호환표 · 도입 패키지**: https://golfos.co.kr/specs
- **공식 YouTube 실물 시연 채널 (`세그넷 골포스 GOLFOS`)**: https://www.youtube.com/@golfos-segnet
  - 1편 (24시 풀 무인 키오스크 · S시리즈 10종 · 365일 선제 원격 관제 · 점주 오너앱): https://youtu.be/BaeMEGJ2y44
  - 2편 (도착 전 AI 안면인식 POS · 24시간 내장 AI 가이드 · 4대 기기 실시간 웹 데모): https://youtu.be/pW9v4n3_p2k
- **공식 기업 정보**: 주식회사 세그넷 (SEGNET Inc.) | 대표전화 `1566-8705` | 이메일 `biz@segnet.co.kr` | https://golfos.co.kr
