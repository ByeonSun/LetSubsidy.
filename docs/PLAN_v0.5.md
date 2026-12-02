# 숨은 정부지원금·정책자금 매칭 및 반납 리스크 진단기 — 세부 기획서

- 문서 버전: v0.5 (PLAN_PILOT_v0.4.md 실제 공고 대조 + PLAN_EXTERNAL_v0.4.md 외부 자료 조사 반영). 이전 판은 `PLAN_v0.2.md`, `PLAN_v0.4.md`, 변경 이력은 GitHub 커밋으로 보관
- v0.5 변경 요약: 서비스 포지셔닝과 `CHECKLIST_ONLY` 평가 방식(1.1-0·2.4), 세부 트랙(`program_track`)과 판정 시점(`evaluation_point`) 도입(2.5·7.1), 허위 입력 경고와 환수 유형 RK-5·RK-6(2.3·4.3), 보조금법 확인 조문과 `law_version`(4.1·7.1), 제재 유형 확장(4.4), 마감일 없는 사업 정렬(5.4), 정책자금 컨설팅 제휴·성과 연동 대출 비교 MVP 보류와 브로커 유형 인용(6장), HWPX 우선 추출·변경공고 비교(7.2·7.5)
- 작성 기준일: 2026-12-01
- v0.4 변경 요약: 범주 selector 별도 테이블과 FK 정리(3.4·7.1), `quote_public` 별 화면 동작과 R-01/R-06 정합(1.3·5.4·7.5), `NOT_CHECKED` 제재 의무는 게시 차단으로 통일(4.5·7.2·7.4), 모든 입력 변수의 `input_basis` 매핑(2.2), `received_amount` MVP 제외(3.3·3.4), `INQUIRY_REPLY` 문서 링크 역할(7.1), 긴급 강등 전파 기준(7.5·7.6), 신고 전송 범위(7.6), 테스트 자동화 게이트(7.5·부록 A)
- v0.3 변경 요약: 증빙 필요 규칙은 자가 입력 불일치로 `FAIL` 확정 금지, 예외·단서 개별 규칙 판정, 확정 제한과 미확정 동시 보존, 범주 매핑 누락 구분, 제재 상태 모델, 기관 문의 조건, 규칙 JSON 공개·캐시, 승인 분리, 표시명 통일, 테스트 케이스
- v0.2 변경 요약: 판정 로직 경계 조건 수정(2.5), 자가 입력 판정 한계(2.2·2.4), 중복 판독 상태 정리(3.3), 사업 범위·근거 충돌 기준(1.1-1·1.3-1), 사후관리 제재 표현 확장(4.4), 개인정보·URL 상태 충돌 해소(5.3), 제휴 개인정보 전달(6.4), 수집·배포 구조(7.5), 정정 절차(7.6)
- 관할: 대한민국
- 표기 규칙: `[공고문 원문 확인 필수]`, `[주관기관/지침 최신본 대조 필요]`, `{슬롯}` 은 공식 출처 원문으로 채워야 하는 값이다. 이 문서는 금액·금리·비율·기한을 공식 원문으로 확인하기 전에는 기재하지 않는다. 법령 조항 번호는 국가법령정보센터 원문에서 확인한 것만 기재하며(주로 4.1 목록, 이를 인용하는 절은 4.1에 나열된 조의 항·호만 사용), 시행령·융자 지침 조항은 `{슬롯}` 으로 둔다. `verified_at` 은 화면에서 "검수 기준일"로 표기하며 이 문서의 "검증 기준일"·"검수일"은 같은 값이다.

---

## 1. 서비스 개요 및 무추론·무추상 설계 원칙

### 1.1 목적과 사용자 가치

| 항목 | 정의 |
|---|---|
| 대상 | 소상공인, 프리랜서(개인사업자), 중소기업 대표 |
| 해결하는 판단 | (a) 내 사업체가 공고문상 신청 자격을 충족하는 사업은 무엇인가 (b) 그중 동시에 받을 수 없는 조합은 무엇인가 (c) 받은 뒤 어떤 행위가 반환·제재 사유가 되는가 |
| 산출물 | 사업(트랙)별 적격 상태(3단계, 또는 확인 목록 전용 트랙은 확인 목록) + 사업 쌍별 중복 제한 판독 + 사후관리 리스크 체크리스트. 모든 행에 출처 URL·문서명·검증 기준일 부착 |
| 비목적 | 선정 가능성 예측, 수령 가능 금액 산정, 신청서 대필, 세무·노무·법률 자문 |

### 1.1-0 서비스 성격과 기존 서비스 대비 위치

| 항목 | 정의 |
|---|---|
| 서비스 성격 | "받을 수 있는 지원금을 찾아 주는 서비스"가 아니라, **공고 원문 기준으로 신청 요건·중복 제한·사후 환수 사유를 사업자 관점에서 정리해 보여 주는 확인 도구**. 입력만으로 판정 가능한 요건이 적은 사업은 판정 상태 대신 "확인할 요건 목록"으로 표시한다(`CHECKLIST_ONLY`, 2.4) |
| 서비스명·소개 문구 | "자격이 된다/안 된다"를 약속하는 표현(예: "내가 받을 수 있는 지원금 매칭")을 쓰지 않는다. "공고 원문 기준 요건 확인", "중복 제한·환수 사유 확인" 으로 표기한다 |
| 확인한 기존 서비스 | 정부24 혜택알리미(로그인·동의로 개인 정보를 조회해 맞춤 안내, 생활·창업 등 일반 혜택 중심), 소상공인정책자금 사이트의 `정책자금길잡이(시범운영)`(로그인 필요, 기능 미확인) `[PLAN_EXTERNAL_v0.4.md 4장]` |
| 차별 가설 | ① 중복 제한·환수 사유를 공고 원문 위치와 함께 보여 줌 ② 인증·개인정보 조회 없이 동작(입력값 무저장) ③ 중앙부처·기관 공고를 가로질러 중복 제한을 확인 |
| 비목표 | 정부 서비스처럼 인증으로 실제 이력을 조회하거나 신청까지 대행하는 기능, 선정 가능성 예측 |
| 열린 사항 | `정책자금길잡이`의 입력 항목·판정 방식을 확인한 뒤 차별 가설을 갱신한다(8장) |

### 1.1-1 다루는 사업의 범위 (MVP 기준)

| 구분 | MVP 포함 | MVP 제외 | 비고 |
|---|---|---|---|
| 사업 유형 | 보조금·지원금(`SUBSIDY`), 정책자금 융자(`LOAN`) | 바우처(`VOUCHER`), 세제 혜택, 보증, 지자체 단독 소규모 사업 | 제외 유형은 2차 범위. 포함 시 유형별 사후관리 근거(보조금법 계열 / 정책자금 지침)가 달라 4장 구조를 따로 설계해야 함 |
| 주관기관 | `kosmes.or.kr`, `semas.or.kr`(`ols.semas.or.kr` 포함), `k-startup.go.kr` 에 공고가 게시된 사업 | 그 외 기관 | 그 외 기관 공고는 S3(bizinfo.go.kr 등)에서 발견되어도 트랙을 `DRAFT`(미게시)로 두고 게시하지 않음 |
| 게시 단위 | 검수 완료된 공고만 | 미검수 공고 | 미검수 공고는 결과에 "미검수 공고 {N}건 존재, 원문 직접 확인"으로 건수만 표시할 수 있고 판정은 표시하지 않음 |
| 초기 게시 규모 | `{슬롯: 검수 인력(7.3) 결정 후 확정}` | | 규모가 확정되기 전에는 서비스명에 "전체 지원금 매칭"을 쓰지 않는다. "검수 완료 공고 {N}건 기준"으로 표기 |

### 1.2 공식 출처 등급 (Source Tier)

| 등급 | 출처 | 용도 | 판정 근거 사용 가능 여부 |
|---|---|---|---|
| S1 법령 | law.go.kr (국가법령정보센터) | 환수·제재·중복 금지의 법적 근거 | 가능 |
| S2 공고 원문 | 공고 본문, 첨부 공고문(HWPX/HWP/PDF), 변경공고, 사업 지침 (주관기관 사이트: kosmes.or.kr, semas.or.kr, ols.semas.or.kr, k-startup.go.kr) | 자격 요건, 중복 제한, 사후관리 의무 | 가능 |
| S3 통합 목록 | data.go.kr Open API (https://www.data.go.kr/data/15157820/openapi.do), 포털(bizinfo.go.kr, sbiz24.kr, gov.kr). 포털 본문은 요약이며 자격 요건이 "공고문 참조"로 끝나는 경우가 많다 | 공고 발견(Discovery)과 메타데이터 | 목록·링크 수집용. 자격·중복·환수 판정 근거로는 단독 사용 금지 |

- 같은 공고가 포털(bizinfo.go.kr, sbiz24.kr, gov.kr 등)과 주관기관 사이트에 함께 게시된 경우, 판정 근거는 공고를 낸 주관기관 원문이며 포털 게시본은 발견용이다. 두 문구가 다르면 1.3-1의 R-08을 따른다.
- S3에서 수집한 요약문 필드는 S2 원문과 대조되기 전까지 `verification_status = 'UNVERIFIED'`로 두고 사용자 화면에 판정 결과로 노출하지 않는다.
- 공식 출처 밖의 블로그, 뉴스, 컨설팅사 요약은 근거로 저장하지 않는다.

### 1.3 무추론 규칙 (Rule Set)

| 규칙 ID | 내용 |
|---|---|
| R-01 | 원문에 명시된 문구만 규칙으로 저장한다. 원문 발췌문(`source_quote`)이 없는 규칙은 게시할 수 없다. "원문 발췌"는 테이블별로 자격 규칙은 `source_quote`, 중복 제한 규칙은 `scope_quote`, 사후관리 의무는 `duty_text_quote` 를 가리키며, 이 필드가 비어 있으면 게시할 수 없다. 제재 문구(`sanction_quote`)는 `sanction_status = STATED` 일 때만 필수이고 `NOT_STATED_IN_DOC`·`SEE_OTHER_DOC` 은 4.4 규칙에 따라 게시할 수 있다. 발췌문은 내부 검수 저장소에 항상 보존하며, 공개 배포 여부는 `quote_public` 이 별도로 정한다(7.5). |
| R-02 | 원문에 요건이 없으면 `충족`이 아니라 `추가 확인 필요`로 처리한다. "제한이 없다"는 원문에 그렇게 적혀 있을 때만 쓴다. |
| R-03 | 공고별·차수별·회계연도별로 규칙을 분리 저장한다. 다른 공고의 규칙을 같은 사업명이라는 이유로 재사용하지 않는다. |
| R-04 | 변경공고가 있으면 원 공고와 변경공고를 모두 저장하고 `superseded_by` 로 연결한다. 변경공고 대조가 끝나지 않은 공고는 `[공고문 원문 확인 필수]` 를 표시한다. |
| R-05 | 금액·금리·비율·기간·조항 번호는 DB 슬롯에 원문 값과 페이지(또는 항번호)로만 저장한다. 슬롯이 비어 있으면 화면에 "원문 확인 필수"로 표시한다. |
| R-06 | 모든 판정 결과 행에 `source_url`, `source_doc_name`, `source_locator`, `verified_at` 을 출력한다. 하나라도 없으면 그 행은 판정이 아니라 `추가 확인 필요`로 출력한다. (사업 쌍의 `NOT_RESTRICTED_BY_RECORDED_RULE` 은 규칙 행이 없으므로 양쪽 사업의 원문 링크·문서명과 `duplicate_review_locator`·`duplicate_review_verified_at` 이 이 네 항목을 대신한다, 3.3.) 원문 발췌(`source_quote`)는 출처 요건이 아니라 부가 정보이며, 공개 허용(`quote_public = true`)일 때만 화면에 보인다(5.4). |
| R-07 | 접수 마감·예산 소진 여부는 서비스가 날짜나 추정으로 확정하지 않는다. 화면에 "접수 상태는 주관기관 공고에서 확인"을 고정 문구로 표시한다. 운영자가 주관기관 원문 공지로 마감·예산 소진을 확인한 경우에만 트랙을 `EXPIRED` 로 표시하고 그 원문 링크를 함께 보여 준다(7.2 7단계). |
| R-09 | 원문 발췌를 보여 주는 모든 화면(2.4 `has_partial_fail`의 예외 원문, 3.2 제한 근거·예외·단서, 4.2·4.5 카드의 의무·제재·RK-5/6 근거 문구, 5.4 판정 근거)은 해당 규칙의 `quote_public = true` 일 때만 발췌문을 표시한다. `false` 이면 발췌문 대신 **원문 문서명·위치·링크와 규칙 필드를 정해진 틀로 렌더링한 요약**(연산자·값, 제한 범위, `sanction_types`, 예외·단서 "있음" 표시와 `exception_check_required` 문구)을 보여 준다(7.5). 이 요약은 서비스가 쓴 문장이 아니며 원문을 대체하지 않는다. |

### 1.3-1 근거 충돌 시 처리 기준 (R-08)

| 충돌 상황 | 처리 |
|---|---|
| 공고 본문과 첨부 공고문이 다름 | 두 문구를 모두 `source_quote` 로 저장하고 해당 규칙 `requires_interpretation = true` → `NEEDS_CHECK`. 어느 쪽이 우선인지 서비스가 정하지 않음 |
| 원 공고와 변경공고가 다름 | 변경공고가 해당 항목을 명시적으로 변경한 경우에 한해 변경 후 문구를 적용(`superseded_by`). 변경 범위가 불명확하면 `NEEDS_CHECK` |
| 공고 문구와 법령(S1)이 다름 | 두 근거를 병기하고 `NEEDS_CHECK`. 서비스가 법령 해석으로 공고를 무효 처리하지 않음 `[주관기관/지침 최신본 대조 필요]` |
| 다른 법률에 특별한 규정이 있음 | 「보조금 관리에 관한 법률」 제3조 ①은 다른 법률에 특별한 규정이 있으면 그것을 제외하고 이 법에 따른다고 규정한다. 사업이 개별 법률의 특별규정을 따르는 경우 그 법률이 우선할 수 있으므로, 법령 근거 행에는 근거 법령명을 반드시 저장하고 보조금법 제30조~제33조의3의 일반 구조를 그대로 적용하지 않는다 |
| 포털 게시본과 주관기관 원문이 다름 | 주관기관 원문 기준으로 규칙을 저장한다. 포털 문구는 메모로만 보관하고 판정에 쓰지 않는다. 차이가 규칙 내용에 영향을 주면 해당 규칙에 `requires_interpretation = true` 를 켠다 |
| 협약서 등 사용자 개별 문서가 있음 | 서비스는 협약서를 보지 못하므로 결과 화면에 "개별 협약서가 우선할 수 있음" 고정 표시 |
| 충돌을 해소할 수 있는 담당 | 아래 "기관 문의 해제 조건"을 모두 충족한 `agency_inquiry` 기록이 있을 때만 `requires_interpretation` 을 해제할 수 있음 |

**기관 문의 해제 조건** (모두 충족해야 함)

| 조건 | 기준 |
|---|---|
| 답변 형태 | 공식 서면 답변(공문, 기관 공식 이메일, 기관 사이트의 공식 Q&A·FAQ 게시)만 인정. 전화·구두 안내는 해제 근거로 쓰지 않고 메모로만 보관 |
| 적용 범위 | 답변이 해당 공고명·회계연도·차수를 명시한 경우만 해당 사업에 적용. 다른 차수·유사 사업에 준용하지 않음 |
| 확인자 | 답변 원본을 확인한 검수자(`confirmed_by`)와 승인자가 달라야 함 |
| 유효 기간 | `valid_until`: 답변이 명시한 기간이 있으면 그 기간. 명시가 없으면 검수자가 원문 공고에서 확인한 접수·사업 종료일을 직접 입력하고, 종료일도 확인되지 않으면 그 답변으로 해제할 수 없다. 지나면 `requires_interpretation` 을 자동 복원 |
| 보관 | 답변 원본 파일 또는 URL을 `source_document` 로 저장(`doc_type = INQUIRY_REPLY`) |
| 효력 | 답변이 공고 원문과 다른 경우에도 서비스가 원문을 대체하지 않는다. 두 문구를 병기하고 `NEEDS_CHECK` 유지(R-08 3행 "공고 문구와 법령이 다름" 준용) |

### 1.4 면책 고정 문구 (모든 결과 화면 상단)

> 본 결과는 {검증_기준일} 시점에 저장된 공고 원문을 기준으로 입력값을 대조한 것이며, 신청 자격과 선정 여부를 확정하지 않습니다. 최종 판단은 주관기관의 공고문·지침과 변경공고에 따르며, 자격과 중복 수급 여부는 신청·사후 단계에서 소관 기관이 관련 자료로 확인합니다.

---

## 2. 사용자 입력 스펙 및 조건 필터링 로직

### 2.1 입력 변수

| 변수명 | 타입 | UI | 유효성 검증 | 비고 |
|---|---|---|---|---|
| `biz_type` | enum | 단일 선택 | 필수. {개인사업자(일반), 개인사업자(간이), 법인사업자, 프리랜서(사업자등록 없음)} | 사업자등록 보유·상태는 `biz_registration_status` 가 받는다. 미등록이면 대부분 공고의 자격 판정이 `추가 확인 필요` |
| `ksic_code` | string | 업종 검색 자동완성 | 필수 입력(값은 코드 목록에 존재해야 하며 "모름" 선택 가능, 2.3). 한국표준산업분류 세분류 이상 | 코드 목록 출처: 통계분류포털 {KSIC 개정차수 슬롯}. 공고별 제외업종은 공고 원문 기준 |
| `annual_revenue_year` | integer(연도) | 숫자 입력 | 필수(`annual_revenue` 와 함께). 진단일의 연도 이하 | `annual_revenue` 가 어느 연도의 매출인지. `PRIOR_FISCAL_YEAR_END` 판정 시점(2.5)과 비교하며, 일치하지 않으면 해당 규칙은 `NEEDS_CHECK` |
| `annual_revenue` | integer(원) | 숫자 입력 | 필수. 0 이상. `annual_revenue_year` 와 함께 입력 | 공고가 요구하는 매출 산정 기준(직전연도, 직전 사업연도 등)은 공고별 슬롯 |
| `employee_count` | integer | 숫자 입력 | 필수. 0 이상 정수 | 공고별 "상시근로자" 산정 기준이 다르므로 판정은 공고별 슬롯과 비교 |
| `opening_date` | date | 날짜 선택 | `biz_registration_status` 가 "있음·휴업·폐업"이면 필수, "없음(예정)"이거나 프리랜서(사업자등록 없음)이면 선택. 오늘 이후 불가. 사업자등록증상 개업일 | 업력은 저장하지 않고 공고 기준일에서 계산. 미입력이면 업력 요건은 `NEEDS_CHECK` |
| `region_sido` | enum | 선택 | 필수. 17개 시·도 | 사업장 소재지 기준. 주민등록지가 아님 |
| `region_sigungu` | enum | 연동 선택 | 필수 | 행정구역 코드 {행정안전부 법정동코드 슬롯} |
| `flags` | 항목별 3상태(`YES`/`NO`/미응답) | 항목별 라디오(기본 미응답) | 선택 | 아래 2.2. 체크박스처럼 미체크를 `NO` 로 간주하지 않는다. 미응답은 `None` 으로 평가되어 해당 요건이 `NEEDS_CHECK` |
| `received_programs` | multi-entry | 검색 선택 | 선택 | 이미 수령 중인 사업. 3장 중복 판독기 입력. 각 항목에 `receipt_date`(수혜 시점), `received_cost_items`(집행 비용 항목, 선택 입력. 비워 두면 빈 목록이 아니라 `None`(미입력)으로 저장한다)을 함께 받음. 수혜 금액은 MVP에서 받지 않는다(3.3) |
| `biz_registration_status` | enum | 단일 선택 | 필수. {사업자등록 있음, 없음(예정), 휴업, 폐업} | 사업자등록 유무·상태를 요건으로 하는 공고용 |
| `enterprise_size_basis` | enum | 단일 선택 | 선택. {소상공인, 중소기업, 모름} | 사용자 자가 인지 값일 뿐이며, 소상공인·중소기업 해당 여부 판정은 공고가 요구하는 기준(업종별 상한, 상시근로자·매출 기준)을 원문에서 대조한 규칙으로만 한다 `[공고문 원문 확인 필수]` |
| `diagnosis_date` | date | 자동(오늘) | 수정 불가 | 모든 기준일 계산의 기본값. 공고가 별도 기준일(공고일, 접수 마감일, 직전 회계연도 말 등)을 요구하면 규칙의 `evaluation_point`(2.5 표)에 따르고, 표준 값으로 표현되지 않거나 값을 구할 수 없으면 `NEEDS_CHECK` |

### 2.2 추가 판별 변수 (`flags`)

| 변수명 | 의미 | 사용처 |
|---|---|---|
| `is_startup_within_period` | 창업 후 기간 요건 판정용 | 공고별 창업기간 슬롯과 비교 |
| `has_export_record` | 수출 실적 보유 | 수출 관련 공고 |
| `has_tech_cert` | 기술인증·벤처·이노비즈 등 보유 | 우대 요건 공고 |
| `is_youth_rep` / `is_female_rep` / `is_disabled_rep` | 대표자 특성 | 해당 요건이 원문에 명시된 공고만 |
| `has_tax_arrears` | 국세·지방세 체납 | 공고 제외 요건 |
| `has_participation_restriction` | 참여제한 이력 | 공고 제외 요건 |

- `flags` 의 `YES`/`NO` 는 규칙 비교 시 `true`/`false` 로 변환한다(예: `has_tax_arrears EQ false` 는 `NO` 입력과 같다). 미응답은 `None`.
- `flags` 의 값은 사용자 자가 입력이며 서비스가 증빙을 검증하지 않는다. 결과 화면에 "자가 입력 기준"을 표기한다.
- **입력 근거 등급 (`input_basis`)**: 2.1·2.2의 모든 입력 변수는 아래 표 중 정확히 하나에 속한다. 표에 없는 변수는 자격 규칙의 `input_field` 로 쓸 수 없다.

| `input_basis` | 해당 변수 | 판정에 쓸 수 있는 범위 |
|---|---|---|
| `STRUCTURED_SELF` | `biz_type`, `ksic_code`, `annual_revenue`, `annual_revenue_year`, `employee_count`, `opening_date`, `region_*`, `biz_registration_status` | 공고가 증빙 기준을 명시하지 않은 규칙(`needs_document = false`)에서만 `PASS` 와 `FAIL` 모두 가능. 결과 화면에 "자가 입력 기준" 표기. 공고가 증빙 기준(예: 사업자등록증상 값, 4대보험 가입자 수)을 명시한 규칙(`needs_document = true`)은 입력값이 맞든 틀리든 `PASS`/`FAIL` 을 확정하지 않고 `NEEDS_CHECK` 로 출력한다. 입력이 기준과 맞지 않으면 사유에 "자가 입력값이 공고 기준과 다름, 증빙 기준 확인 필요"를 표시한다 |
| `SELF_DECLARED_FLAG` | `flags` 전체 | `PASS` 가능. **`FAIL` 불가**. 제외 요건(체납, 참여제한)에 해당한다고 입력한 경우에도 `INELIGIBLE` 이 아니라 `NEEDS_CHECK`("제외 요건 해당 가능, 공고문 해당 조항과 증빙 확인 필요")로 출력. 해당하지 않는다고 입력한 경우에도 증빙 확인이 필요한 요건이면 `PASS` 가 아니라 `NEEDS_CHECK` |
| `DOCUMENT_ONLY` | 사업자등록증상 세부 기재 사항, 대표자 개인 이력, 협약 이력처럼 서류로만 확인되는 요건 | **입력 UI를 두지 않는다.** 해당 요건이 원문에 있으면 규칙은 항상 `NEEDS_CHECK` 이며 결과에 "필요 서류 목록"만 표시한다 |
| `REFERENCE_ONLY` | `enterprise_size_basis` | 안내 표시용이며 자격 규칙의 `input_field` 로 쓰지 않는다. 판정은 공고가 요구하는 기준 규칙(상시근로자·매출·업종 등)으로만 한다 |
| `SYSTEM` | `diagnosis_date` | 자동 값. 사용자가 수정할 수 없다 |
| `DUTY_CHECK_SELF` | 4.2의 의무 이행 상태 선택(`이행 중`/`불확실`/`이행 불가·위반 우려`, 미선택은 `불확실`과 같게 취급) | 4장 리스크 카드를 보여 줄지 정하는 용도와 6.1 세무·노무 상담 구획의 노출 조건에만 쓴다. 판정·확정에 쓰지 않으며 위반 판정이 아니다. S6-c 화면에서 입력 |
| `PROGRAM_HISTORY_SELF` | `received_programs`(`receipt_date`, `received_cost_items`) | 3장 중복 판독 전용 자가 입력. 자격 규칙(2.5)에는 쓰지 않는다. 결과 화면에 "자가 입력 기준" 표기. 입력이 필요한 규칙(`SAME_ITEM_BAN` 의 비용 항목)은 미입력 시 `unresolved`, 사업 쌍만으로 판독되는 `FULL_BAN` 은 입력 없이도 확정(3.3) |

- 사업자·대표자 정보의 보관·전송 범위는 5.3과 6.4에서 정의한다. 기본값은 "서버 저장 안 함, 외부 전송 안 함"이다.

### 2.3 누락·모호 입력 처리

| 상황 | 처리 |
|---|---|
| 필수 변수 누락 | 다음 단계 진행 불가. 누락 필드에 인라인 오류 표시 |
| 선택 변수 누락 | 해당 변수를 쓰는 요건만 `추가 확인 필요` |
| 모순 입력 (예: `opening_date`가 `annual_revenue_year` 보다 이후, `biz_type` 이 "프리랜서(사업자등록 없음)"인데 `biz_registration_status` 가 "있음") | 입력 단계에서 경고 후 수정 요구. 무시하고 진행하면 관련 필드를 `user.conflicted_fields` 에 담고, 그 필드를 쓰는 규칙은 `eval_rule` 에서 `NEEDS_CHECK`(2.5) |
| 업종 코드 불명 | "모름" 선택 허용. 값은 `None` 으로 저장되어(`user.ksic_code = None`) 업종 요건이 있는 공고만 `추가 확인 필요` |

**입력 정확성 경고 (고정 문구, S1 상단과 결과 화면 입력 요약)**: "입력값은 사업자등록증, 재무 자료 등 실제 서류와 같아야 합니다. 신청 단계에서 기관이 관련 자료로 확인할 수 있고, 사실과 다른 내용으로 신청해 지원을 받은 경우 지원 취소·환수 등의 사유가 될 수 있습니다." (근거: 「보조금 관리에 관한 법률」 제30조 ①-3, 제33조 ①-1·3, 제26조의3 `[PLAN_EXTERNAL_v0.4.md 2·3장, 최신 조문 확인 필요]`). 이 문구는 사용자 행동을 유도하는 광고·제휴 영역과 분리해 표시한다.

**이력형 입력의 MVP 범위**: 투자·추천 이력, 평가 결과, 과거 협약·수행 이력, 부채비율, 채무불이행·신용정보 등록 여부 같은 이력·외부 조회 사항은 MVP에서 입력받지 않는다. 체납과 참여제한 이력은 2.2의 자가 선언 `flags` 로만 받고 판정 확정에는 쓰지 않는다(해당한다고 입력하면 항상 `NEEDS_CHECK`, 해당하지 않는다고 입력해도 증빙이 필요한 요건이면 `NEEDS_CHECK`이며 어떤 경우에도 `FAIL` 로 확정하지 않는다). 휴·폐업은 `biz_registration_status` 로 받으며 별도 flag를 두지 않는다. 공고에 이런 요건이 있으면 규칙을 `DOCUMENT_ONLY`(입력 UI 없음, 항상 `NEEDS_CHECK`)로 저장하고 "필요 서류·조회처"만 표시한다(2.2, `required_documents`). 입력받는 이력은 `received_programs`(3장)와 4.2의 의무 이행 상태 선택(`DUTY_CHECK_SELF`, 위험 카드 표시 전용)뿐이다.

### 2.4 판정 상태 (3단계 + 확인 목록 전용)

| 상태 | 코드 | 부여 조건 | 출력 필드 |
|---|---|---|---|
| 충족(적격) | `ELIGIBLE` | 해당 공고의 **필수 규칙 집합(2.5 최소 충족 조건)** 이 모두 원문 기준으로 평가되어 전부 통과. 규칙이 0건이거나 하나라도 슬롯 공란·미검증이면 부여 불가 | 통과한 규칙별 `source_url`, `source_doc_name`, `source_locator`, `verified_at`. `source_quote` 는 `quote_public = true` 인 규칙만 |
| 불충족(부적격) | `INELIGIBLE` | `STRUCTURED_SELF` 입력으로 평가되는 규칙 중 `needs_document = false` 이고 `has_exception_quote = false`, `has_curable = false` 인 규칙이 원문 기준으로 실패해, 그 규칙이 속한 그룹이 2.5 그룹 로직상 `FAIL` 일 때 | 실패 규칙, 입력값, 원문 기준값, 출처 |
| 추가 확인 필요 | `NEEDS_CHECK` | 규칙 0건, 필수 규칙 집합 미충족, 입력 누락, 공고별 상이, 변경공고 미대조, 원문 해석 필요, 슬롯 공란, `SELF_DECLARED_FLAG`/`DOCUMENT_ONLY` 관련 | 확인해야 할 항목 목록, 원문 링크, `[공고문 원문 확인 필수]` |
| 확인 목록 전용 | `CHECKLIST` | 검수 완료·게시된 트랙의 `evaluation_mode = CHECKLIST_ONLY` (아래). 판정 상태가 아니라 표시 방식이다. 미검수·변경공고 미대조·`eligibility_complete = false` 인 트랙은 이 방식이 아니라 `NEEDS_CHECK` | 상태 배지 없이 "확인할 요건" 목록: 요건별 원문 위치·링크, 필요 서류, 입력과 비교 가능한 항목은 "입력값과 일치/불일치(참고)" 표시. 요약 건수에서 `ELIGIBLE`·`INELIGIBLE`·`NEEDS_CHECK` 와 합산하지 않고 "확인 목록 {n}건"으로 따로 센다 |
| 보조 표시(상태 아님) | `has_partial_fail` | `NEEDS_CHECK` 이면서 입력이 규칙과 맞지 않지만 그 규칙 자체에 원문 예외·단서가 있어 확정하지 못한 경우(2.5 `eval_rule`) | "일부 요건 불충족 가능, 예외·단서 확인 필요" 문구와 해당 규칙·예외를 함께 표시(예외 원문은 R-09에 따라 공개 허용일 때만, 아니면 문서 위치·링크와 "예외·단서 있음") |

**`evaluation_mode` 결정**: 검수자가 트랙 게시 전에 정한다(`program_track.evaluation_mode`).

| 값 | 조건 | 결과 |
|---|---|---|
| `MATCHABLE` | 자격 규칙 중 `input_basis = STRUCTURED_SELF` 이고 `needs_document = false` 이며 `requires_interpretation = false` 인 규칙이 **하나 이상** 있고, 그런 규칙의 비율이 `{슬롯: 파일럿 후 결정}` 이상 | 2.5 로직으로 상태 판정 |
| `CHECKLIST_ONLY` | 위 조건 미충족(핵심 요건이 모두 서류·외부 조회·해석 필요) | 상태 판정을 하지 않고 확인 목록만 출력 |

- `evaluation_mode` 와 그 판단 근거(해당 규칙 수 / 전체 규칙 수)를 `program_track.evaluation_mode_note` 에 저장한다.
- **확인 목록의 힌트 표시 규칙**: 규칙별 `eval_rule` 결과를 다음과 같이 표시한다. `PASS` → "입력값과 일치(참고)", `FAIL` → "입력값과 불일치(참고)", `NEEDS_CHECK`(`note` 가 '자가 입력 일치'이거나 '자가 입력값이 공고 기준과 다름') → 해당 note 문구, `note` 가 '자가 선언 — 증빙 확인 필요'인 `NEEDS_CHECK` → "제외 요건 해당 가능 또는 증빙 확인 필요"(2.2 문구), `partial_fail` 규칙 → "일부 요건 불충족 가능, 예외·단서 확인 필요"(2.4 문구), 그 밖의 `NEEDS_CHECK`(`note` 가 '해석 필요'·'입력 없음'이거나 note 없음: 서류 확인, 기준 시점 불명 등) → "입력으로 비교할 수 없음". 힌트는 참고 표시이며 상태 배지·건수·정렬에 쓰지 않는다.
- 비율 임계값이 확정되기 전에는 `MATCHABLE` 조건을 "입력으로 평가 가능한 규칙이 하나 이상이면서 검수자가 `eligibility_complete` 를 표시"로만 쓰고, 불확실하면 `CHECKLIST_ONLY` 로 둔다(보수 방향).

### 2.5 판정 평가 순서 (의사코드)

**규칙 구조**: 공고 1건의 자격 규칙은 `rule_group` 으로 묶는다. 같은 그룹 안의 규칙은 `group_logic`(`ALL` 또는 `ANY`)으로 결합하고, 서로 다른 그룹은 항상 AND다. 원문의 "A 또는 B" 는 `ANY` 그룹 하나로 표현한다. 모든 규칙은 "충족해야 하는 조건" 형태로 저장한다(예: 체납 제외 요건은 `has_tax_arrears EQ false`).

**최소 충족 조건**: 아래 두 조건을 모두 만족하는 사업만 `ELIGIBLE`/`INELIGIBLE` 평가 대상이 된다.
1. 자격 규칙이 1건 이상 존재한다.
2. 검수자가 원문 대조 후 해당 트랙의 `eligibility_complete = true` 로 표시했다(원문의 자격 요건 항목을 빠짐없이 옮겼다는 검수 확인). 위임된 문서(운영지침 등)가 있으면 그 문서까지 대조해야 표시할 수 있다(7.2).

```
# 결과 객체 Res(status, partial_fail=False, note=None, rule=None). status ∈ {PASS, FAIL, NEEDS_CHECK}. 아래에서 PASS/FAIL/NEEDS_CHECK(...) 는 Res 생성을 뜻하고,
# 위치 인자 NEEDS_CHECK('문구') 는 note 이다. 트랙 결과에서는 NEEDS_CHECK(partial_fail=...) 처럼 같은 이름의 키워드를 쓴다(has_partial_fail 은 표시 이름).
# t.rule_groups / g.rules 는 파생 구조다: 같은 사업(program_id = t.program_id)의 규칙 중 is_current = true 이고 verification_status = VERIFIED 이며 track_id = t 또는 NULL(공통) 인 것을 rule_group ID 로 묶고, 그룹의 group_logic 은 같은 그룹 규칙들이 같은 값이어야 한다(저장 시 검증).
# track.program 으로 사업(공고일 `program.notice_date` 등)에 접근한다. resolve_point(rule, user, track) 는 규칙의 evaluation_point(와 PRIOR_FISCAL_YEAR_END 일 때 fiscal_year_basis)를 읽어 아래 표의 값(날짜 또는 None)을 돌려준다.
def eval_rule(rule, user, track):
    if rule.input_basis == 'DOCUMENT_ONLY':                   return NEEDS_CHECK     # 입력 UI 없음. input_field 가 NULL 일 수 있으므로 가장 먼저 검사
    if rule.requires_interpretation:                          return NEEDS_CHECK(note='해석 필요')
    if rule.operator is None or (rule.value is None and rule.operator != 'EXISTS'):   return NEEDS_CHECK   # 슬롯 공란은 판정하지 않음(R-05). EXISTS 는 값이 필요 없음
    v = user.get(rule.input_field)                            # flags 는 YES/NO/미응답(None) 3상태. 미응답은 None
    if v is None:                                             return NEEDS_CHECK(note='입력 없음')
    deps = {rule.input_field} | ({'annual_revenue_year'} if rule.evaluation_point == 'PRIOR_FISCAL_YEAR_END' else set())
    if deps & user.conflicted_fields:                         return NEEDS_CHECK     # 2.3 모순 입력을 무시하고 진행한 필드(규칙이 의존하는 입력 포함)
    ref = resolve_point(rule, user, track)                    # 아래 표. 표준 시점을 못 구하면 None
    if ref is None:                                           return NEEDS_CHECK     # OTHER, BEFORE_AGREEMENT, application_end 없음, 기준 연도 미입력 등
    ok = compare(v, rule.operator, rule.value, ref_date=ref)
    if rule.input_basis == 'SELF_DECLARED_FLAG':              return PASS if (ok and not rule.needs_document) else NEEDS_CHECK(note='자가 선언 — 증빙 확인 필요')
    if rule.needs_document:                                   return NEEDS_CHECK(note='자가 입력 일치' if ok else '자가 입력값이 공고 기준과 다름, 증빙 기준 확인 필요')   # 증빙 규칙은 FAIL 확정 금지
    if ok:                                                    return PASS
    if rule.has_exception_quote or rule.has_curable:          return NEEDS_CHECK(partial_fail=True, rule=rule)   # 실패한 이 규칙 자체에 원문 예외·단서 또는 "신청 전/평가 전 해소 가능" 문구가 있음
    return FAIL

def eval_group(g, user, track):
    rs = [eval_rule(r, user, track) for r in g.rules]
    pf = any(r.partial_fail for r in rs)                      # 규칙의 partial_fail 을 그룹 결과로 전달
    if g.group_logic == 'ALL':
        if any(r.status == FAIL for r in rs):                 return Res(FAIL)
        return Res(NEEDS_CHECK, partial_fail=pf) if any(r.status == NEEDS_CHECK for r in rs) else Res(PASS)
    else:  # ANY
        if any(r.status == PASS for r in rs):                 return Res(PASS)
        return Res(NEEDS_CHECK, partial_fail=pf) if any(r.status == NEEDS_CHECK for r in rs) else Res(FAIL)

def eval_program(p, user):                  # 사업은 세부 트랙의 묶음. 트랙마다 따로 평가해 트랙별 행으로 표시한다
    return [eval_track(p, t, user) for t in p.tracks]    # 트랙이 없는 사업은 트랙 1개(전체)로 저장

def eval_track(p, t, user):
    # 0순위: 비노출 트랙. WITHDRAWN/DRAFT 는 표시하지 않고, EXPIRED 는 판정을 계산하되 만료 표시와 함께 목록 하단에 둔다(7.2 7단계)
    if t.status in ('DRAFT', 'WITHDRAWN'):
        return None
    # 0-1순위: 긴급 강등. 로드한 규칙이 구버전이어도 manifest 의 강등 목록에 있으면 판정하지 않는다(7.5)
    if t.track_id in manifest.demoted_track_ids:
        return NEEDS_CHECK('원문 변경 확인 중')
    # 1순위: 데이터 신뢰 조건
    if t.verification_status != 'VERIFIED' or t.has_unreconciled_amendment:       # 트랙 단위 파생값(7.1 program_track). 다른 트랙의 미검수가 이 트랙에 영향을 주지 않는다
        return NEEDS_CHECK('원문/변경공고 대조 미완료')
    # 2순위: 최소 충족 조건. 규칙 0건이 ELIGIBLE로 새지 않게 함. CHECKLIST_ONLY 트랙도 요건을 빠짐없이 옮겼을 때만 목록을 보여 준다
    if len(t.rule_groups) == 0 or not t.eligibility_complete:
        return NEEDS_CHECK('자격 규칙 미등록 또는 미완성')
    # 2-1순위: 확인 목록 전용 트랙은 상태 판정을 하지 않는다
    if t.evaluation_mode == 'CHECKLIST_ONLY':
        return CHECKLIST(t.rule_groups, hints=[eval_rule(r, user, t) for g in t.rule_groups for r in g.rules])   # 힌트는 "입력값과 일치/불일치(참고)" 표시용이며 상태로 쓰지 않는다
    gs = [(g, eval_group(g, user, t)) for g in t.rule_groups]
    failed = [g for g, r in gs if r.status == FAIL]
    # 3순위: 확정 실패. 예외·단서·해소 가능 문구는 eval_rule 에서 '실패한 개별 규칙' 단위로 이미 NEEDS_CHECK 로 바뀌었으므로
    #        여기서 FAIL 인 그룹은 예외·해소 가능 문구가 없는 규칙의 실패로만 구성된다
    if failed:
        return INELIGIBLE(failed, unresolved=[g for g, r in gs if r.status == NEEDS_CHECK])
    # 4순위: 미확정 항목 존재. 예외·단서로 실패 확정을 보류한 규칙이 있으면 has_partial_fail 표시
    if any(r.status == NEEDS_CHECK for _, r in gs):
        return NEEDS_CHECK(partial_fail=any(r.partial_fail for _, r in gs))
    return ELIGIBLE
```

- **판정 시점 표준값 (`evaluation_point`)**: 규칙마다 원문이 정한 기준 시점을 아래 값 중 하나로 저장한다. 표준 값으로 표현할 수 없으면 `OTHER`(→ `NEEDS_CHECK`).

| 값 | 의미 | 사용자 입력과의 관계 |
|---|---|---|
| `DIAGNOSIS_DATE` | 진단일 | 자동 값 사용 |
| `NOTICE_DATE` | 공고일 | `program.notice_date`(원문) 사용. 값이 없으면 `resolve_point` 가 None |
| `APPLICATION_DEADLINE` | 접수 마감일 | `track.application_end`(원문)가 있으면 사용, 없으면(상시·예산 소진시까지) None |
| `PRIOR_FISCAL_YEAR_END` | 직전 회계연도 말 | 기준 연도 = (규칙의 `fiscal_year_basis`(`NOTICE_DATE`/`APPLICATION_DEADLINE`/`DIAGNOSIS_DATE`)가 가리키는 날짜의 연도) − 1. 그 날짜를 구할 수 없으면 None. 사용자의 `annual_revenue_year` 가 이 기준 연도와 같으면 그 연도 12월 31일, 같지 않거나 입력이 없으면 None. 원문이 사업연도 종료일이 다른 회계연도를 정의하면 `evaluation_point = OTHER` |
| `BEFORE_AGREEMENT` | 협약(체결) 이전 | 사용자 입력으로 평가 불가 → None |
| `NOT_DATE_BASED` | 날짜와 무관한 규칙(지역, 업종, 사업자 유형, 휴·폐업 상태 등). 검수 화면의 **기본 선택값**이며 저장 시에는 명시된 값이 필요하다(7.1) | None 이 아니라 날짜 없음 표식(NO_DATE)을 돌려주고 `compare` 는 날짜를 쓰지 않는다 |
| `OTHER` | 위 외 | None |

- `PRIOR_FISCAL_YEAR_END` 는 매출(`annual_revenue`)처럼 입력에 기준 연도(`annual_revenue_year`)가 있는 회계연도 기준 값을 비교하는 규칙에만 쓴다. `employee_count` 는 입력에 기준 시점이 없어 진단일 기준 값으로만 비교하며, 원문이 다른 시점의 근로자 수를 요구하면 `evaluation_point = OTHER` 로 저장한다. `opening_date` 업력 규칙은 `NOTICE_DATE`/`APPLICATION_DEADLINE`/`DIAGNOSIS_DATE` 중 원문이 정한 시점을 쓴다(업력 판정이 매출 연도 입력에 종속되지 않게 함).

`resolve_point` 가 None 을 돌려주면 `eval_rule` 은 `NEEDS_CHECK` 를 반환한다.

- 원문이 "신청 전/평가 개시 전에 해소하면 예외" 처럼 해소 가능성을 규정한 규칙은 `curable_quote` 에 그 문구를 저장하며, 입력이 규칙과 맞지 않아도 `INELIGIBLE` 로 확정하지 않고 `NEEDS_CHECK`(`has_partial_fail`)로 둔다.
- **횟수·기간 기준**("최근 N년간 M회", "수행 중 과제 수")은 연산자 집합으로 표현하지 않고 `requires_interpretation = true` 로 저장한다. 이런 요건이 사업의 핵심이면 해당 트랙은 `CHECKLIST_ONLY` 가 될 수 있다.
- 우선순위는 위에서 아래다. `INELIGIBLE` 은 다른 그룹에 `NEEDS_CHECK` 가 남아 있어도 확정 실패 그룹이 있으면 출력하고, 미확정 항목은 `unresolved` 부가 목록으로 함께 보여준다.
- 예외·단서 판단 단위는 **실패한 개별 규칙**이다. 실패한 규칙과 무관한 다른 규칙의 예외는 판정에 영향을 주지 않는다. 예외가 적용되는 조건 원문은 `exception_applies_when_quote` 에 저장해 화면에 보여 주기만 하고, **서비스는 예외 적용 조건을 평가하지 않는다.** `has_exception_quote = true` 규칙이 실패하면 언제나 `NEEDS_CHECK`(`partial_fail`)이며 `INELIGIBLE` 로 확정하지 않는다.
- `ANY` 그룹은 모든 규칙이 `FAIL` 일 때만 그룹 `FAIL` 이며, 그중 예외가 있는 규칙은 `NEEDS_CHECK` 로 바뀌어 있으므로 그룹도 `NEEDS_CHECK` 가 된다.
- `operator` 허용 집합: `EQ`, `NE`, `GTE`, `LTE`, `GT`, `LT`, `IN`, `NOT_IN`, `BETWEEN`, `EXISTS`, `DATE_WITHIN_YEARS_OF`. 이 집합으로 표현되지 않는 조건(예: 업종별로 매출 상한이 다른 표, 평균 매출 산정, 계열사 합산 판단)은 임의로 연산자에 끼워 맞추지 않고 `requires_interpretation = true` 로 저장한다.
- `requires_interpretation = true` 는 원문이 "정책 목적에 부합하는", "심사위원회가 인정하는" 처럼 정량 판정이 불가능한 문구일 때, 또는 연산자로 표현할 수 없는 복합 조건일 때 검수자가 지정한다. 해제는 1.3-1의 R-08 절차로만 한다.
- 규칙 저장 시 `rule_group`, `group_logic`, `has_exception_quote`(해당 조건에 원문 예외·단서가 있음), `needs_document`(원문이 증빙 서류 기준을 명시함)을 필수 필드로 추가한다(7.1 `eligibility_rule`).

---

## 3. 중복 수혜 불가 조합 판독기

### 3.1 중복 제한 유형

| 유형 코드 | 정의 | 판정 단위 | 원문 확인 위치 |
|---|---|---|---|
| `SAME_PROGRAM_LIMIT` | 같은 사업 내 중복·반복 지원 제한 (차수 간, 연도 간 포함) | 사업 + 차수 | 해당 공고 "지원 제외 대상" 또는 "유의사항" 항목 `[공고문 원문 확인 필수]` |
| `CROSS_PROGRAM_LIMIT` | 타 부처·지자체·기관의 유사 사업과의 중복 수혜 제한 | 사업 쌍 | 공고 "중복 지원 제한" 항목, 사업 지침 `[주관기관/지침 최신본 대조 필요]` |
| `SAME_COST_ITEM_LIMIT` | 동일 비용 항목을 여러 사업에 계상 금지 | 비용 항목 | 공고 "사업비 사용 기준"·정산 지침 |
| `SAME_PURPOSE_LIMIT` | 동일 목적·동일 과제에 대한 중복 지원 제한 | 사업 쌍 | 공고 원문. 판정에 해석이 필요하므로 기본 `NEEDS_CHECK` |
| `FUND_COEXISTENCE_LIMIT` | 정책자금(융자) 간 동시 이용·잔액 한도 제한 | 자금 쌍 | 기관 정책자금 운용 지침, 공고 `[주관기관/지침 최신본 대조 필요]` |

### 3.2 판독 입력과 출력

- 입력: 사용자가 선택한 매칭 사업 A, `received_programs` 또는 사용자가 비교 대상으로 고른 사업 B.
- 출력 단위: 사업 쌍 1행.

| 출력 컬럼 | 값 | 규칙 |
|---|---|---|
| 조합 | `[A 사업명(차수)]` + `[B 사업명(차수)]` | |
| 판독 상태 | `RESTRICTED` / `RESTRICTED_PARTIAL` / `NEEDS_CHECK` / `NOT_RESTRICTED_BY_RECORDED_RULE` | 규칙이 DB에 없을 때는 3.3의 `duplicate_review_complete` 조건을 충족한 경우에만 `NOT_RESTRICTED_BY_RECORDED_RULE`, 아니면 `NEEDS_CHECK` |
| 제한 유형 | 3.1의 코드 | |
| 제한 범위 | `FULL_BAN`(전면 불가) / `SAME_ITEM_BAN`(동일 항목 불가) / `REDUCTION`(감액·차감) / `CONDITIONAL`(조건부) / `UNSPECIFIED`(원문이 범위를 특정하지 않음) | 원문 표현을 그대로 `scope_quote` 에 저장. 범위가 원문에서 특정되지 않으면 `NEEDS_CHECK` |
| 제한 근거 | 문서명, 항목 위치, 원문 발췌, URL | R-06 |
| 예외·단서 | 원문에 적힌 예외 문구 목록(R-09: 공개 허용일 때만 발췌, 아니면 문서 위치·링크와 "예외·단서 있음") | `exception_check_required = true` 이면 화면에 "예외·단서 조항 확인 필수" 표시 |
| 검증 기준일 | `verified_at` | |

### 3.3 판독 로직

```
def judge_pair(A, B, user):
    if not duplicate_ready(A) or not duplicate_ready(B):      # 사업 단위 게이트(아래 정의, manifest.demoted_program_ids 포함). 자격 판정의 트랙 단위 강등과 별개
        return Result(status='NEEDS_CHECK', confirmed=[], unresolved=[], note='원문/변경공고 대조 미완료')
    complete = A.duplicate_review_complete and B.duplicate_review_complete
    applicable, unresolved = [], []
    for r in duplicate_rule.where(program_id_a in (A, B), is_current=True, verification_status='VERIFIED'):                    # 양방향: A·B 양쪽 공고에 기재된 규칙
        other = B if r.program_id_a == A else A
        if r.counterpart_type == 'PROGRAM':
            if r.program_id_b == other: applicable.append(r)
        else:                                                           # AGENCY_CATEGORY / COST_ITEM / FUND_TYPE
            m = program_category_map.get(other, r.counterpart_selector_id)  # 검수자가 MATCH / NO_MATCH 로 명시 평가한 기록(해당 selector 버전 기준)
            if m is None:           unresolved.append(Unresolved(r, '범주 매핑 미평가'))   # 규칙은 있으나 상대 사업과의 해당 여부 모름
            elif m.match == 'MATCH': applicable.append(r)
            # m.match == 'NO_MATCH' 이면 이 규칙은 이 조합에 해당하지 않음
    return judge_rules(applicable, unresolved, user, B, complete)

def judge_rules(rules, unresolved, user, B, review_complete):
    confirmed = []                                   # 제한이 확인된 규칙
    # 비용 항목·수혜 시점은 사용자가 B(이미 받은/받을 사업)에 대해 입력한 값이다. 입력이 없으면 None
    rp = user.received_programs.get(B)
    cost_items = rp.received_cost_items if rp else None
    for r in rules:
        if r.exception_check_required or r.requires_interpretation or r.restriction_type == 'SAME_PURPOSE_LIMIT' or r.scope in ('CONDITIONAL', 'UNSPECIFIED') or r.has_applies_when:
            unresolved.append(Unresolved(r, unresolved_reason(r)))      # 사유는 아래 보조 함수 정의의 우선순위로 하나를 고른다
        elif r.scope == 'FULL_BAN':
            confirmed.append(Hit(r, 'RESTRICTED'))
        elif r.scope == 'SAME_ITEM_BAN':
            # 비용 항목 미입력이면 판단 불가. 입력했고 대상 항목과 겹칠 때만 제한, 겹치지 않으면 이 규칙은 영향 없음
            if cost_items is None:                                  unresolved.append(Unresolved(r, '비용 항목 미입력'))
            elif overlap(cost_items, r.item_selector):              confirmed.append(Hit(r, 'RESTRICTED_PARTIAL'))
        elif r.scope == 'REDUCTION':
            confirmed.append(Hit(r, 'RESTRICTED_PARTIAL'))   # 감액·차감. '전면 불가'로 표시하지 않음
        else:
            unresolved.append(Unresolved(r, '제한 범위가 원문에서 특정되지 않음'))
    # 대표 상태는 확정 제한의 가장 강한 값이며, 미확정 항목은 버리지 않고 함께 반환한다
    if confirmed:
        return Result(status=strongest(confirmed), confirmed=confirmed, unresolved=unresolved)
    if unresolved:
        return Result(status='NEEDS_CHECK', confirmed=[], unresolved=unresolved)
    return Result(status='NOT_RESTRICTED_BY_RECORDED_RULE' if review_complete else 'NEEDS_CHECK',
                  note=None if review_complete else '중복 제한 항목 검수 미완료')
```

- `unresolved_reason(r)` 는 다음 순서로 첫 번째 해당 사유를 돌려준다: `requires_interpretation` → "해석 필요(기관 확인)", `exception_check_required` → "예외·단서 있음", `SAME_PURPOSE_LIMIT` → "동일 목적 제한은 해석 필요", `has_applies_when` 또는 `scope = CONDITIONAL` → "조건부 규칙(기간·금액 등 적용 조건은 원문에서 확인)", `scope = UNSPECIFIED` → "제한 범위가 원문에서 특정되지 않음". 범주 매핑 미평가("범주 매핑 미평가")와 비용 항목 미입력("비용 항목 미입력")은 해당 분기에서 직접 사유를 붙인다.
- 보조 함수 정의: 규칙의 `requires_user_facts`(MVP는 `received_cost_items` 만)는 입력란을 띄우는 메타데이터이며, 부족한 입력의 처리는 해당 `scope` 분기가 한다(`SAME_ITEM_BAN` 은 비용 항목이 없으면 "비용 항목 미입력" 사유의 `unresolved`). 사업 쌍만으로 판독되는 `FULL_BAN` 은 `rp` 가 없어도 확정된다. `overlap(items, selector)` 는 사용자가 입력한 비용 항목 중 `item_selector` 가 지정한 항목과 일치하는 것이 하나라도 있으면 참. `strongest(hits)` 는 `RESTRICTED` > `RESTRICTED_PARTIAL` 순으로 가장 강한 상태를 고른다. `Hit`, `Unresolved`, `Result` 는 규칙 ID, 사유, 근거 위치를 가진 값 객체다.
- 쌍 판독(`judge_pair`·`judge_rules`)은 2.5의 `Res` 가 아니라 `Result(status, confirmed=[], unresolved=[], note=None)` 를 반환한다. 아래 의사코드의 `Result(...)` 는 이 형태이며, 확정 목록과 미확정 목록이 없는 경우는 빈 목록이다.
- 반환 구조 `Result`: 대표 `status`, 규칙별 근거를 가진 `confirmed` 목록, 규칙별 사유를 가진 `unresolved` 목록. 화면은 대표 상태 아래에 두 목록을 모두 표시한다.
- 확정 제한이 있고 `unresolved` 가 비어 있지 않으면 상태 배지에 "추가 확인 항목 {n}건"을 붙인다. 대표 상태가 `RESTRICTED` 라도 미확정 제한이 별도로 있다는 사실을 숨기지 않는다.

- 판독 상태 집합: `RESTRICTED`, `RESTRICTED_PARTIAL`(일부 항목·감액만 제한), `NEEDS_CHECK`, `NOT_RESTRICTED_BY_RECORDED_RULE`. 3.2 출력 컬럼의 판독 상태는 이 집합을 쓴다.
- `NOT_RESTRICTED_BY_RECORDED_RULE` 은 양쪽 사업의 `duplicate_review_complete = true` 일 때만 출력한다. 이 상태는 개별 규칙이 아니라 "양쪽 사업의 중복 제한 항목 검수 기록"이 근거이므로, 근거 행은 A·B 양쪽의 주관기관 원문 링크·문서명과 `duplicate_review_verified_at`(둘 중 더 오래된 값)이다. R-06의 `source_locator` 는 "중복 제한 항목 전체"를 뜻하는 문서 위치(공고의 해당 절)를 검수자가 `duplicate_review_locator` 로 기록한 값을 쓴다. 화면 표시명은 3.3-1의 "원문상 제한 규정 미확인 (검수일 {두 사업의 `duplicate_review_verified_at` 중 더 오래된 값})"이며 "중복 수혜 가능"이라고 쓰지 않는다.
- **쌍 판독 게이트는 사업 단위다.** 중복 규칙은 공고(사업) 단위로 저장되므로(`duplicate_rule.program_id_a`), `duplicate_ready(P)` = ① P에 `PUBLISHED` 또는 `EXPIRED` 트랙이 하나 이상(사용자가 이미 받은 종료 사업 B 도 쌍 판독 대상이 될 수 있음) ② P에 연결된 모든 문서가 `reconciled = true` ③ P의 `is_current` 중복 규칙이 모두 `VERIFIED` ④ P 가 `manifest.json` 의 `demoted_program_ids` 에 없음(로드한 규칙이 구버전이어도 긴급 강등이 적용됨, 7.5). 한 사업의 일부 트랙만 강등되어도 중복 판독은 자격 판정과 별개로 계산하며, `duplicate_ready` 가 거짓이면 그 사업이 낀 쌍은 `NEEDS_CHECK` 다. 중복 규칙은 사업 단위로만 저장되므로(`track_id` 없음) 트랙별로 나누어 평가하지 않는다.
- 양방향 대조: A 공고에 B 제한이 없어도 B 공고에 A 제한이 있을 수 있으므로 두 방향 모두 조회한다.
- **사업 묶음(범주) 매핑 기준**: "유사 사업", "동일 목적", "정책자금 잔액 한도" 는 사업명·기관만으로 판단하지 않는다. 기관 단위 규칙(예: "타 기관 유사 사업 수혜 시 제한")은 원문이 지정한 대상 기관·사업 분류·지원 내용 조건을 `duplicate_selector` 행으로 저장하고(7.1), 검수자가 `program_category_map(program_id, selector_id)` 에 **개별 사업과 selector의 매핑을 명시 등록한 경우에만** 일치로 본다.
  - 매핑 등록 근거는 원문 문구와 매핑 사유 한 줄이며, 서비스가 사업 설명의 유사성으로 자동 매핑하지 않는다.
  - 검수자는 사업 하나를 `duplicate_review_complete = true` 로 표시하기 전에, 시스템에 등록된 모든 범주형 selector(`AGENCY_CATEGORY`, `COST_ITEM`, `FUND_TYPE`)에 대해 그 사업이 `MATCH` 인지 `NO_MATCH` 인지 명시 평가해야 한다. 평가 기록이 없는 selector가 남아 있으면 완료 표시를 할 수 없다(시스템이 차단).
  - 새 범주형 규칙이 등록되거나 기존 selector가 새 버전이 되면(7.1 `duplicate_selector`), 이미 완료 표시된 모든 사업의 `duplicate_review_complete` 를 자동으로 false 로 되돌리고 재평가 대상으로 올린다. 이전 버전 selector에 대한 `program_category_map` 평가는 무효다.
  - 판독 시 `program_category_map` 에 기록이 없으면 그 규칙은 `unresolved`(사유: "범주 매핑 미평가")로 남고, 이 경우 `NOT_RESTRICTED_BY_RECORDED_RULE` 은 출력하지 않는다. 규칙 미등록(조회된 규칙 0건)과 범주 매핑 누락은 서로 다른 사유로 표시한다.
- **수혜 금액(`received_amount`)은 MVP에서 입력받지 않는다.** 원문이 금액·한도 기준으로 제한을 정하는 규칙(예: 잔액 한도)은 `scope = CONDITIONAL` 로 저장해 항상 `unresolved`(사유는 조건부 규칙 공통 문구이며, 화면에는 규칙 필드의 원문 위치와 "금액 기준은 원문에서 확인"을 함께 보여 준다) 로 처리한다. 금액 입력을 도입하려면 입력 위치, 단위, 기간 기준, 개인정보 취급을 먼저 정의한다.
- **추가 입력 요구**: `NEEDS_CHECK` 사유가 사용자 입력 부족(`received_cost_items`)이면 사업 쌍 카드에 해당 입력란을 바로 띄우고(수혜 시점 `receipt_date` 는 판독에 쓰지 않으므로 입력해도 상태가 바뀌지 않는다), 입력 후 재판독한다. 입력해도 원문 해석이 필요하면 `NEEDS_CHECK` 를 유지한다.

### 3.3-1 판독 상태 표시명 (모든 화면 공통)

상태 코드는 구현용이고, 사용자에게는 아래 표시명만 쓴다. 결과 요약, 상세, 인쇄·내보내기·공유 화면(도입하는 경우), 건수 집계 라벨, 접근성용 `aria-label` 에 같은 표를 적용한다.

| 코드 | 표시명 | 보조 문구 | 금지 표현 |
|---|---|---|---|
| `RESTRICTED` | 중복 제한 확인됨 | 근거 원문 링크 | |
| `RESTRICTED_PARTIAL` | 일부 항목 제한 확인됨 | 제한 범위(동일 항목·감액) 원문 표시 | "중복 가능", "일부 가능" |
| `NEEDS_CHECK` | 추가 확인 필요 (2.4와 같은 표시명) | 확인할 항목 목록 | |
| `NOT_RESTRICTED_BY_RECORDED_RULE` | 원문상 제한 규정 미확인 (검수일 {두 사업의 `duplicate_review_verified_at` 중 더 오래된 값}) | "중복 수혜 가능을 뜻하지 않습니다. 양쪽 공고와 변경공고를 직접 확인하세요" | "중복 가능", "문제 없음", "허용", 단독 "가능"(보조 문구의 부정형 "…가능을 뜻하지 않습니다"는 허용), 초록색 체크·성공 아이콘 |

- 건수 집계에서 `NOT_RESTRICTED_BY_RECORDED_RULE` 은 "제한 규정 미확인 {n}건"으로 표기하고, `RESTRICTED` 계열과 같은 줄에서 "가능/불가" 이분법으로 묶지 않는다.

### 3.4 데이터 스키마 (중복 제한 규칙)

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `rule_id` | uuid | Y | |
| `program_id_a` | fk | Y | 규칙이 기재된 공고 |
| `counterpart_type` | enum(`PROGRAM`,`AGENCY_CATEGORY`,`COST_ITEM`,`FUND_TYPE`) | Y | |
| `program_id_b` | fk | N | `PROGRAM` 일 때 |
| `counterpart_selector_id` | fk → `duplicate_selector.selector_id` | N | 범주형(`AGENCY_CATEGORY`,`COST_ITEM`,`FUND_TYPE`) 규칙일 때 필수. 규칙이 참조하는 selector의 **현재 버전 행** |
| `restriction_type` | enum | Y | 3.1 코드 |
| `scope` | enum | Y | 3.2 |
| `scope_quote` | text | Y | 원문 발췌 |
| `exception_quote` | text | N | 원문 예외 문구 |
| `exception_check_required` | bool | Y | 예외 문구 존재 또는 해석 필요 시 true. true 이면 `RESTRICTED` 로 출력하지 않고 `NEEDS_CHECK` |
| `item_selector` | json | N | `SAME_ITEM_BAN` 에서 원문이 지정한 비용 항목 |
| `requires_user_facts` | array(enum: `received_cost_items`) | N | 판독에 필요한 추가 입력. MVP에서는 비용 항목만 판독에 쓴다. `receipt_date`(수혜 시점)는 표시용 입력이며 판독에 쓰지 않는다 — 수혜 기간 조건이 있는 규칙은 `applies_when_quote` 로 저장해 항상 `unresolved` 로 처리한다. 금액은 MVP 제외 |
| `applies_when_quote` / `has_applies_when` | text / bool | N / Y(기본 false) | 규칙 적용 조건 원문(예: 특정 기간 내 수혜 시)과 그 유무를 나타내는 판정용 bool(`quote_public = false` 여도 bool 은 공개 JSON에 포함, 7.5). `has_applies_when = true` 이면 `scope` 가 `FULL_BAN` 이어도 3.3 판독은 확정 제한이 아니라 `unresolved` 로 처리한다(조건 충족 여부를 서비스가 판단하지 않음) |
| `출처_URL` / `source_url` | url | Y | |
| `문서_또는_법령명` / `source_doc_name` | string | Y | |
| `source_locator` | string | Y | 페이지·항 번호 |
| `검증_기준일` / `verified_at` | date | Y | |
| `verified_by` | string | Y | 검수자 ID |
| `amendment_reconciled` | bool | Y | 변경공고 대조 완료 여부 |

---

## 4. 사후 관리 실패 시 환수(반납) 리스크 진단기

### 4.1 법적·문서 근거 매핑

| 근거 | 위치 | 서비스에서 쓰는 방식 |
|---|---|---|
| 「보조금 관리에 관한 법률」 (확인: 국가법령정보센터 현행 본문, 시행 2026. 6. 2., 법률 제21751호, 확인일 2026-12-01) | 제30조(법령 위반 등에 따른 교부 결정의 취소), 제31조(보조금의 반환), 제31조의2(보조사업 수행 배제 등), 제32조(다른 보조금 교부의 일시 정지 등), 제33조(보조금수령자에 대한 보조금의 환수), 제33조의2(제재부가금 및 가산금의 부과·징수), 제33조의3(강제징수). 정의·적용 범위는 제2조(정의)·제3조(다른 법률과의 관계 등). 신청 정확성과 중복·부정 수급 확인 구조는 제26조의2(보조금통합관리망)·제26조의3(자료 또는 정보의 제공 요청 등)·제26조의5(정보의 파기). 구체 기간·비율·산정 방법은 대통령령에 위임된 부분이 있어 시행령 확인 전에는 슬롯 `[시행령 확인 필요]` | 4.4 `legal_basis_id` → 7.1 `legal_basis`(조항 번호, `law_version`) |
| 「중소기업기본법」, 「소상공인 보호 및 지원에 관한 법률」, 「중소기업진흥에 관한 법률」 | law.go.kr. 정책자금 지원 취소·회수·제한 관련 조항 `[조항 번호 슬롯]` | 정책자금 사후관리 |
| 개별 공고·사업 지침 | S2 출처. 협약서는 사용자 개별 문서라 서비스가 읽지 않으며 고정 문구로만 안내(1.3-1) | 의무 내용, 기간, 제재 비율 `[공고문 원문 확인 필수]` |

- 법령 조항과 공고 문구가 다르면 공고 문구를 우선 표시하지 않고 두 근거를 병기하며 `[주관기관/지침 최신본 대조 필요]` 를 붙인다.
- 특정 수치(비율·기간·가산금 이율)는 슬롯이며 이 기획서에서 확정하지 않는다. 법령에서 확인한 값은 `law_version`(시행일, 법률 번호, 확인일)과 함께 `legal_basis` 행에만 저장하고, 법 개정 추진 보도(2차 자료)는 근거로 쓰지 않는다.
- **적용 범위 주의**: 보조금법의 '보조금'은 시설자금·운영자금 등으로 교부하는 급부금으로 정의된다(제2조 1호). 정책자금 **융자**의 사후관리·기한이익상실 근거는 이 법 제30조~제33조의3이 아닐 수 있으므로, 융자(`LOAN`) 사업은 보조금법 단계 구조(취소→반환→제재부가금→배제)를 적용하지 않고 해당 융자 지침·약정서 원문으로만 규칙을 저장한다 `[정책자금 융자 사후관리 근거 조항 확인 필요]`.
- **법령 단계 구조 (보조금법 확인분)**: 취소(제30조) → 이자 포함 반환(제31조) → 제재부가금·가산금(제33조의2) → 수행 배제·수급 제한(제31조의2, 사유별 횟수 조건·기간은 원문 보존) → 타 중앙관서 통보·연쇄 적용(제31조의2 ④) → 일시 정지·상계(제32조) → 강제징수(제33조의3). 서비스는 이 단계를 사업별 원문과 법령 근거 행으로 보여 주며, 특정 사용자에게 실제 부과될 금액·기간을 계산하지 않는다.

### 4.2 입력과 진단 흐름

1. 사용자가 사후관리를 확인할 사업을 선택 (사업 단위, 차수 단위). 선택 UI는 S5 요약 화면에 있으며 기본값은 매칭 결과 사업 전체와 `received_programs` 로 입력한 사업이다.
2. 사업별로 저장된 `post_management_duty` (사후관리 의무) 행을 체크리스트로 표시.
3. 사용자가 각 의무에 대해 `이행 중` / `불확실` / `이행 불가·위반 우려` 중 선택.
4. `불확실`·`이행 불가·위반 우려` 항목, 그리고 선택하지 않은 항목(미응답, `불확실` 과 같게 취급)에 대해 리스크 시나리오 카드 출력. `이행 중` 으로 선택한 항목만 카드를 접어 둔다.

서비스는 위반 여부를 확정하지 않는다. 출력은 "원문상 이 행위는 반환·제재 사유로 기재되어 있음"까지다. 사용자의 의무 상태 선택은 위험을 발견하기 위한 참고 입력이며, 위반 판정이 아니다.

**유형 분류 기준 (`risk_type`)**: 검수자는 원문의 의무 문구를 아래 순서로 분류한다. 어느 유형에도 맞지 않으면 `RK-OTHER` 로 저장하고, 카드에는 원문 문구와 출처만 표시한다(서비스가 유형을 억지로 맞추지 않는다).

| 유형 | 분류 기준 |
|---|---|
| RK-1 | 비용 집행·정산·증빙에 관한 의무 |
| RK-2 | 사업 내용·용도·자산 사용 및 변경 승인에 관한 의무 |
| RK-3 | 일정 기간 유지해야 하는 고용·매출·성과·업력 요건 |
| RK-4 | 협약 존속, 사업 계속, 신고·승인이 필요한 지위 변동 |
| RK-5 | 신청 단계의 거짓·부정한 방법(허위·과장 입력, 증빙 조작) — 보조금법 제30조 ①-3, 제33조 ①-1에 해당하는 유형 |
| RK-6 | 지급받기 위한 요건을 갖추지 못한 채 수령 — 보조금법 제33조 ①-3에 해당하는 유형 |
| RK-OTHER | 위에 해당하지 않는 의무 |

- RK-5, RK-6은 사업별 의무 문구가 아니라 **신청 정확성에 관한 위험**이다. 이 두 유형은 사용자가 이행 상태를 선택하는 의무가 아니므로 `DUTY_CHECK_SELF` 선택·"전체 {t}건" 집계 대상에서 제외하고, 해당 행이 있으면 항상 카드로 표시한다. 카드에는 해당 사업의 원문 근거(허위 신청·요건 미충족 시 제재 문구, 발췌 표시는 R-09)와 2.3의 입력 정확성 경고를 함께 표시한다. 법령 근거가 없는 사업(예: 융자)에서는 해당 사업의 약정·지침 원문 문구만 표시하고 보조금법 조항을 인용하지 않는다.

**카드 필수 표시 항목**: 확인 기준 시점(`duty_period_quote`), 적용 문서(`source_doc_name`, `source_locator`), 신고·승인 필요 여부(`report_or_approval_required`, 원문 기준), 담당 기관 확인 경로(`contact_path`: 주관기관 문의 창구명과 공식 URL. 서비스는 전화번호·담당자를 임의로 적지 않는다).

### 4.3 리스크 유형별 분기

| ID | 리스크 유형 | 발생 조건 (사용자 입력 기준) | 제재 항목 (원문에서 채울 슬롯) | 사전 예방 체크리스트 (공고 원문 항목과 연결) |
|---|---|---|---|---|
| RK-1 | 정산·증빙 누락 및 불인정 비용 | 정산 증빙 미제출 / 증빙 서류 형식 불일치 / 지정 계좌·카드 외 사용 / 불인정 비용 항목 집행 | `{반환 대상 범위}`, `{반환금 산정 방식}`, `{제재부가금 해당 여부}`, `{가산금 해당 여부}`, `{참여제한 기간}` | ① 비용 항목별 인정·불인정 목록 확인 ② 증빙 서류 목록과 제출 기한 확인 ③ 지정 결제수단 요건 확인 ④ 정산 시스템 입력 기한 확인 |
| RK-2 | 사업계획 미이행·목적 외 사용 | 협약 사업계획과 다른 용도로 집행 / 변경 승인 없이 사업 내용·예산 변경 / 지원 대상 자산 임의 처분 | `{교부결정·협약 취소 여부}`, `{반환 범위}`, `{제재부가금}`, `{참여제한}` | ① 변경 승인이 필요한 변경 유형 확인 ② 취득 자산의 처분 제한 기간 확인 ③ 사용 용도 제한 조항 확인 |
| RK-3 | 고용·매출·업력 유지 요건 미충족 | 협약 기간 또는 사후관리 기간 중 상시근로자 수 감소 / 목표 매출·성과 미달 / 요건상 업력 지위 상실 | `{요건 미충족 시 조치}`, `{환수 범위}`, `{이후 지원 제한}` | ① 유지 의무 기간의 시작·종료 시점 확인 ② 유지 요건 산정 기준(상시근로자 정의, 산정 시점) 확인 ③ 성과 보고 제출 기한 확인 |
| RK-4 | 협약 해약·폐업·휴업·지위 변동 | 사업 중도 포기 / 폐업·휴업 / 양도·합병·대표자 변경 / 소재지 이전 / 업종 변경 | `{협약 해약 시 반환 범위}`, `{정책자금 기한 이익 상실 여부}`, `{참여제한}` | ① 변경 시 사전 신고·승인 필요 여부 확인 ② 중도 해지 절차와 정산 방식 확인 ③ 융자의 경우 기한 전 상환·이자 조항 확인 |
| RK-5 | 신청 단계의 거짓·부정한 방법 | 입력·제출 자료가 실제와 다름(허위·과장 입력, 증빙 조작) | 해당 사업 원문의 허위 신청 제재 문구와 법령 근거 행(보조금법 적용 사업에 한함, 4.1) `{슬롯}` | ① 입력값과 증빙 서류가 일치하는지 확인(2.3 경고) ② 증빙이 없는 항목은 입력하지 않고 공고에서 요구하는 서류 확인 |
| RK-6 | 지급받기 위한 요건을 갖추지 못한 수령 | 신청 시점 또는 수령 시점에 공고 요건(업력·업종·체납 등)을 충족하지 못함 | 해당 사업 원문의 요건 미충족 제재 문구와 법령 근거 행(4.1) `{슬롯}` | ① 공고의 판정 시점(`evaluation_point`)별 요건 확인 ② 요건 변동(휴·폐업, 체납 발생) 시 신고 여부 확인 |

### 4.4 스키마 (사후관리 의무·제재)

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `duty_id` | uuid | Y | |
| `program_id` | fk | Y | |
| `risk_type` | enum(`RK-1`..`RK-6`,`RK-OTHER`) | Y | 4.2 분류 기준 |
| `duty_text_quote` | text | Y | 원문 의무 문구. RK-5·RK-6 은 의무가 아니라 신청 정확성·요건 충족에 관한 원문 문구(허위 신청, 요건 미충족 관련 조항)를 저장 |
| `verification_status` | enum(`UNVERIFIED`,`VERIFIED`) | Y | 7.1 공통 필드와 동일 |
| `duty_period_quote` | text | N | 유지 기간 문구 (값은 파싱하지 않고 원문 보존) |
| `sanction_status` | enum(`STATED`,`NOT_STATED_IN_DOC`,`SEE_OTHER_DOC`,`NOT_CHECKED`) | Y | `STATED`: 이 문서에 제재 문구 있음 / `NOT_STATED_IN_DOC`: 검수자가 문서 전체를 확인했으나 이 의무에 대한 제재 문구가 없음 / `SEE_OTHER_DOC`: 원문이 다른 문서(협약서, 지침, 법령)를 참조함 / `NOT_CHECKED`: 미확인 |
| `sanction_ref_quote` | text | 조건부 | `SEE_OTHER_DOC` 일 때 필수. 참조 문구 원문 |
| `sanction_quote` | text | 조건부 | `STATED` 일 때 필수. 원문 제재 문구 |
| `sanction_types` | array(enum: `REFUND`,`REFUND_WITH_INTEREST`,`SURCHARGE`,`ADDITIONAL_CHARGE`,`PARTICIPATION_BAN`,`CASCADE_EXCLUSION`,`SET_OFF`,`FORCED_COLLECTION`,`AGREEMENT_TERMINATION`,`ACCELERATION`) | 조건부 | `STATED` 일 때 필수. 원문(공고·약정·법령 근거 행)에 있는 항목만. `CASCADE_EXCLUSION`: 타 기관 통보·연쇄 적용, `SET_OFF`: 일시 정지·상계, `FORCED_COLLECTION`: 강제징수 |
| `sanction_trigger_count_quote` | text | N | 배제·제한이 "N회 이상 취소를 받은 경우"처럼 횟수 조건에 달린 경우 그 원문(값 파싱 없이 보존) |
| `sanction_period_quote` | text | N | 배제·제한 기간 원문("사실 확인일부터 N년 이내" 등). 서비스가 개별 기간을 계산하지 않음 |
| `sanction_condition_quote` | text | 조건부 | `STATED` 일 때 필수. 제재가 적용되는 조건 원문 |
| `sanction_discretion` | enum(`MANDATORY`,`DISCRETIONARY`,`UNSPECIFIED`) | 조건부 | `STATED` 일 때 필수. 원문이 "하여야 한다/할 수 있다" 중 무엇인지. 판단이 어려우면 `UNSPECIFIED` |
| `sanction_scope_quote` | text | N | 대상 범위(전액·일부 등) 원문. 서비스가 계산하지 않음 |
| `sanction_calc_basis_quote` | text | N | 계산 근거 원문(비율·이율은 값 파싱 없이 원문 보존) |
| `report_or_approval_required` | enum(`REPORT`,`APPROVAL`,`NONE`,`UNSPECIFIED`) | Y | |
| `contact_path` | json | N | 기관 확인 경로(창구명, 공식 URL) |
| `topic_tags` | array(enum: `TAX`,`LABOR`,`OTHER`) | N | 검수자가 붙이는 주제 태그. `TAX`: 세무 상담이 도움이 될 수 있는 의무(정산·증빙 등), `LABOR`: 고용·인건비·근로자 관련 의무. 6.1 세무·노무 상담 구획의 노출 조건에만 쓰며 판정에는 쓰지 않는다 |
| `legal_basis_id` | fk → `legal_basis` | N | 법령 근거(조항 번호·`law_version` 은 `legal_basis` 에 저장). 개정 시 재검수 트리거(7.2 8단계). 법령 근거가 없는 사업(예: 융자)은 NULL |
| `source_url`, `source_doc_name`, `source_locator`, `verified_at`, `verified_by`, `amendment_reconciled` | — | Y | 3.4와 동일 |

### 4.5 결과 화면 고정 규칙

- 제재 수치가 슬롯 공란이면 "반환 범위·비율은 공고문/협약서 원문 확인 필수"로 표시한다.
- `sanction_status` 별 카드 문구: `STATED` 는 원문 제재 문구를 표시한다(R-09: `quote_public = false` 이면 문서 위치·링크와 `sanction_types` 렌더링). `NOT_STATED_IN_DOC` 는 "이 문서에서는 이 의무의 제재 문구를 찾지 못했습니다. 협약서·지침·관련 법령에 별도 규정이 있을 수 있습니다"를 표시하고 "제재 없음"이라고 쓰지 않는다. `SEE_OTHER_DOC` 는 참조 문구와 확인할 문서명을 표시한다. `NOT_CHECKED` 는 게시 차단 사유다. 사업에 `sanction_status = NOT_CHECKED` 인 의무가 하나라도 있으면 그 사업의 트랙은 `PUBLISHED` 로 바꿀 수 없다(7.2 4단계 게시 조건). 예외 게시는 허용하지 않는다. 게시 후 검수 과정에서 새로 `NOT_CHECKED` 가 생기면(예: 변경공고로 의무 추가) 해당 사업을 즉시 강등한다: 사후관리 카드만 `demoted_duty_program_ids` 에 그 사업을 반영해 "원문 확인 중"으로 표시하고(4.5 의무 행 규칙), 그 사업의 트랙 자격 판정과 중복 판독은 변하지 않는다(제재 정보 미확인은 자격·중복 요건이 아님). 7.2 5단계는 이 경우를 사후관리 카드 강등 트리거로만 본다.
- "~할 수 있습니다" 같은 가능성 문구는 원문이 그렇게 적은 경우에만 사용한다.
- 위험 점수(%)·등급 점수화는 하지 않는다. 근거 없는 수치가 되기 때문이다.
- 체크리스트 완료율(%)도 표시하지 않는다. 사업마다 의무 항목 수와 중요도가 달라 완료율이 사업 간 비교나 안전 보장으로 오해될 수 있다. 대신 "확인 필요 {n}건(불확실·위반 우려·미응답) / 이행 중 {m}건 / 전체 {t}건" 처럼 사업 단위 건수만 표시하고, 항목 간 가중치를 두지 않는다.
- 이 결과는 위반 판정이 아니라는 문구를 카드 상단에 고정한다.
- **의무 행의 검수 상태**: `post_management_duty` 행이 `UNVERIFIED`(근거 법령 개정 감지로 전환된 경우 포함)이거나 연결 문서가 `reconciled = false` 이면 카드는 의무·제재 내용을 보이지 않고 "원문 변경 확인 중, 원문을 직접 확인하세요"와 원문 링크만 표시한다. 이 강등은 사업 단위이며 `manifest.json` 의 `demoted_duty_program_ids`(사후관리 카드용, 사업 단위)에 반영한다. 자격 판정용 `demoted_track_ids`, 중복 판독용 `demoted_program_ids` 와는 별개 목록이라 사후관리 강등이 자격·중복 판정에 영향을 주지 않는다(7.5).

---

## 5. 화면 흐름(IA / User Flow) 및 PV·광고 배치

### 5.1 IA

| 단계 | 화면 | 핵심 요소 | 이탈 방지 규칙 |
|---|---|---|---|
| S0 | 랜딩 | 서비스 설명, 기준일 표시, 면책 문구, "진단 시작" 버튼 | 광고는 하단 영역만 |
| S1 | 사업자 정보 입력 (1/3) | `biz_type`, `biz_registration_status`, `ksic_code`, `opening_date`, 입력 정확성 경고(2.3) | 광고 없음 |
| S2 | 규모·소재지 입력 (2/3) | `annual_revenue`(기준 연도 포함), `employee_count`, `region_*`, `enterprise_size_basis`(선택, 참고용) | 광고 없음 |
| S3 | 추가 조건·수령 이력 (3/3) | `flags`, `received_programs` | 광고 없음 |
| S4 | 검증·로딩 | 규칙 평가 중 표시, 기준일·출처 목록 | 전면 광고 금지. 로딩 중 광고 노출 금지 |
| S5 | 결과 요약 | 트랙 단위 상태별 건수(`ELIGIBLE`, `NEEDS_CHECK`, `INELIGIBLE`)와 별도 "확인 목록 {n}건"(`CHECKLIST_ONLY`, 합산하지 않음), 중복 제한 경고 건수, 사후관리 확인 대상 사업 선택(4.2 1단계, 체크박스), 사후관리 의무 건수(S5에서 선택한 사업의 `post_management_duty` 행 중 RK-5·RK-6 을 제외한 수. 이행 상태는 S6-c에서 입력하므로 요약에서는 구분하지 않음) | 요약 카드와 광고 사이 최소 간격 확보 |
| S6-a | 매칭 목록 | 트랙별 행(트랙이 하나뿐인 사업은 사업별 행): 상태 또는 확인 목록, 사유, 출처 링크, 기준일, 주관기관 공고 바로가기 | 목록 행과 같은 모양의 광고 금지 |
| S6-b | 중복 불가 조합 | 3.2 출력 포맷 | |
| S6-c | 환수 리스크 | 4.3 카드, 체크리스트, 의무 이행 상태 선택(`DUTY_CHECK_SELF`, 4.2) | |
| S7 | 출처·기준일 페이지 | 모든 사용 출처, 마지막 검수일 | |
| S8 | 외부 연계 | 별도 화면이 아니라 6.1이 지정한 결과 탭(MVP는 S6-c) 하단 제휴 구획의 이름(MVP에서는 세무사·노무사 상담만) | 결과 상세 하단 별도 구획 |

### 5.2 광고 배치 원칙

| 원칙 | 구현 |
|---|---|
| 입력 방해 금지 | S1–S4 광고 노출 0 |
| 오클릭 유도 금지 | 광고와 버튼·링크 간 최소 간격 확보, 광고 영역에 "광고" 라벨 고정, 결과 행·"다음" 버튼과 동일한 스타일 사용 금지 |
| 맥락 분리 | 광고는 별도 구획(`<aside>`)에만 배치. 판정 결과 표 안에 삽입 금지 |
| 전면·전환형 광고 | 사용하지 않음. 정보 탐색 흐름을 끊고 오클릭 위험이 큼 |
| 허용 유형 | 디스플레이 배너(S0 하단, S5 하단, S6 하단, S7 하단) |
| 신뢰 보호 | 광고주가 판정 결과·정렬 순서에 영향을 주지 않음. 정렬은 상태 → 마감일(원문) 순 고정 |

### 5.3 PV 설계

**입력 데이터 보관·전송 범위 (기본값)**

| 항목 | 기본 처리 |
|---|---|
| 서버 저장 | 하지 않음. 입력값과 판정 결과는 브라우저 메모리와 `sessionStorage` 에만 둔다 |
| 판정 실행 위치 | 공개 규칙 데이터(검수 완료본, 공개 범위·캐시 갱신 기준은 7.5)를 내려받아 브라우저에서 평가한다. 입력값이 서버로 전송되지 않는다 |
| 분석 도구·광고 | 입력값, 결과 상태, 사업명 조합을 이벤트 파라미터로 보내지 않는다. 전송 허용 이벤트는 화면 조회(`screen_view`)와 버튼 클릭 종류까지만 `[개인정보 보호법 기준 검토 필요]` |
| 광고 스크립트 | 결과 데이터가 있는 영역(DOM)에서 분리된 `<aside>` 에만 삽입한다. 광고 맞춤 설정에 입력값을 사용하지 않는다 |
| 저장·재방문 기능 | MVP 제외. 넣을 경우 별도 동의 화면, 보관 기간, 삭제 요청 경로를 먼저 정의한다 |

**탭 URL과 상태 유지의 충돌 해소**: 결과 탭(S6-a/b/c)은 경로(`/result/matches`, `/result/duplicates`, `/result/risks`)를 분리하되 입력값은 URL에 싣지 않는다. 탭을 오갈 때 `sessionStorage` 에서 상태를 읽어 재평가한다. 새로고침은 같은 브라우저 탭에서는 유지되고, 새 탭·링크 공유로 진입하면 `sessionStorage` 가 비어 있으므로 S1로 돌려보내며 "입력값은 저장되지 않아 공유할 수 없습니다"를 표시한다. PV 집계는 경로 변경 이벤트 기준이다.

- PV 증대를 위한 인위적 페이지 분할, 강제 다단계 클릭은 하지 않는다.

### 5.4 결과 재확인·정렬·필터·기준일

| 항목 | 설계 |
|---|---|
| 판정 근거 연결 | 각 사업 행에서 "판정 근거 보기"를 열면 (입력값 → 규칙 요약 → 원문 문서명·위치·URL → 검수일) 순서로 한 화면에 표시. 입력값 수정 링크는 해당 입력 화면으로 이동 |
| 원문 발췌 표시 | 규칙의 `quote_public = true` 이면 "규칙 요약" 아래에 원문 발췌를 함께 표시한다. `false` 이면 발췌 칸을 두지 않고 "원문 발췌는 공개하지 않습니다. 아래 문서 위치에서 직접 확인하세요" 와 함께 문서명·`source_locator`·원문 링크를 표시한다. 규칙 요약은 서비스가 쓴 문장이 아니라 규칙 필드(`input_field`, `operator`, `value`, `value_unit`)를 정해진 틀로 렌더링한 것이며, 원문 문장을 대체하지 않는다는 문구를 붙인다 |
| 정렬 | 원문 공지로 확인된 `EXPIRED` 트랙은 상태와 무관하게 전체 목록 맨 아래 별도 구획("접수 종료 확인됨")에 두고, 나머지는 다음 순서로 정렬한다: 1순위 상태(`ELIGIBLE` → `NEEDS_CHECK` → `INELIGIBLE` → 확인 목록 전용(`CHECKLIST`)) → 2순위 접수 종료일이 `diagnosis_date` 이후이거나 같은 날인 트랙을 종료일이 가까운 순(오름차순) → 종료일이 `NULL` 인 트랙 → `만료 가능`(종료일이 진단일보다 앞선 날) 트랙 → 3순위 사업명. 광고·제휴 여부가 정렬에 영향 없음 |
| 마감 처리 | 접수 종료일(원문)이 `diagnosis_date` 보다 앞선 날(종료일이 진단일과 같은 날이면 아직 지나지 않은 것으로 봄)이면 `만료 가능` 배지와 "접수 상태는 주관기관 공고에서 확인". 마감 확정·예산 소진은 서비스가 판단하지 않음(R-07). 종료일이 원문에 없거나 해석이 필요하면 배지 없이 `[공고문 원문 확인 필수]` |
| 마감일 없는 사업 | 접수 종료일이 `NULL` 인 트랙(예: "예산 소진시까지", 상시)은 같은 상태 안에서 종료일이 아직 지나지 않은 트랙 뒤, `만료 가능` 트랙 앞에 정렬하고, 날짜 자리에 원문 표기(`application_period_quote`)를 그대로 보여 준다. "상시 신청 가능"처럼 서비스가 바꿔 쓰지 않으며, 접수 상태는 주관기관 공고 확인 문구(R-07)를 붙인다 |
| 필터 | 상태, 사업 유형(`SUBSIDY`/`LOAN`), 주관기관, 접수 종료일 구간. 검색은 사업명·기관명 텍스트 한정 |
| 기준일 표시 | 결과 상단에 "규칙 검수 기준일 {verified_at 중 가장 오래된 값}" 과 사업별 `verified_at`(그 사업에 적용되는 게시 규칙의 `verified_at` 중 가장 오래된 값, 파생). 이 `verified_at` 이후 경과 일수가 7.3의 `검수 경과 표시 기준`(`{슬롯}`)을 넘으면 "검수 후 {n}일 경과, 원문 재확인" 을 표시한다 |
| 오류 신고 | 모든 판정 행에 "원문과 다릅니다" 신고 버튼. 신고 후 처리는 7.6 |

---

## 6. 수익화 연계 설계

### 6.1 연계 영역과 노출 트리거

| 영역 | 노출 위치 | 트리거 조건 (결과 데이터 기준) | 연결 대상 |
|---|---|---|---|
| 세무사 제휴(CPA) | S6-c 하단 | RK-1 항목이거나 `topic_tags` 에 `TAX` 가 있는 항목 중 사용자가 `불확실`·`이행 불가·위반 우려` 를 선택했거나 미응답(`불확실` 과 같게 취급, 4.2)인 것이 1건 이상 | 세무 상담 제휴 |
| 노무사 제휴(CPA) | S6-c 하단 | `topic_tags` 에 `LABOR` 가 있는 항목(RK-3 의 고용·인건비 관련 의무 등) 중 `불확실`·`이행 불가·위반 우려` 선택 또는 미응답(`불확실` 과 같게 취급) | 노무 상담 제휴 |
| ~~정책자금 컨설팅 제휴(CPA)~~ | **MVP 보류** | 공식 기관이 경계 대상으로 안내한 브로커 유형과 겹칠 수 있음(6.3). 보류 해제 조건은 6.3 | — |
| ~~기업대출 비교~~ | **MVP 보류** | 성과 연동 수수료 구조와 금융 관련 법령 검토 전(6.3) | — |

### 6.2 안내 문구 원칙

| 금지 | 허용 |
|---|---|
| "선정 보장", "100% 승인", "무조건 받을 수 있음" | "상담 연결 서비스이며 선정 여부는 심사기관이 결정합니다" |
| 수수료 미고지 | 제휴사가 성공 수수료·상담료를 받는 경우 노출 영역에 "수수료 발생 가능, 계약 전 요율 확인" 고지 |
| 서비스가 제휴사 자격을 보증하는 듯한 표현 | "제휴사 자격(세무사·노무사 등록 여부)은 {협회 조회 URL 슬롯}에서 확인" |
| 결과를 제휴사에 임의 전달 | 사용자가 별도 동의 체크한 입력값만 전달 |
| 대출 금리·한도 확정 표시 | 제휴사 제공 값을 "예시·변동 가능"으로 표시하고 기준일 표기 |

### 6.3 법적·윤리적 주의

| 항목 | 설계 |
|---|---|
| 알선·브로커 오인 | 서비스는 상담 소개 링크만 제공. 정책자금 신청 대행·알선 대가를 수취하는 구조는 `[법률 자문 필수]`. 소상공인시장진흥공단 정책자금 사이트의 불법 브로커 안내(원문 확인, 2026-12-01)는 다음을 경계 대상으로 든다: 성공 조건부 계약과 수수료 선지급 후 반환 거부, 허위·과장 서류 작성 대행, 자격이 안 되는 기업에 받아 주겠다며 대가 요구, 정부기관 사칭, 대출금 비율 수수료(대부업법 위반 등 처벌 가능 안내). 이 유형과 겹치는 수익 구조는 도입하지 않는다 |
| MVP 보류 해제 조건 | `정책자금 컨설팅 제휴(CPA)`·`기업대출 비교` 는 ① 제휴사 계약 형태(성과 연동 여부, 수수료 체계) 법무 검토 완료 ② 위 브로커 유형에 해당하지 않음을 계약서에 명시 ③ 결과 화면에 "신청 방식(직접·대리 등)은 공고에서 확인하세요. 대가를 요구하며 합격·승인을 약속하는 제안은 주의하세요"와 공식 신고 창구 안내 추가 ④ 사용자 안내에서 선정·승인 보장 표현 금지가 충족된 뒤에만 도입한다. 세무사·노무사 상담 제휴는 자격 보유 확인과 위 ③ ④ 를 조건으로 유지한다 |
| 세무·노무·법률 대리 한계 | 서비스는 세무·노무·법률 자문을 하지 않는다. 결과 화면에 고정 표시 |
| 대출 중개 | 금융 상품 비교·중개는 관련 법령 등록·신고 요건 `[금융 관련 법령 검토 필수]` 확인 전까지 도입하지 않는다(MVP 보류) |
| 광고 표시 | 제휴 링크에 "광고·제휴" 라벨 필수 |
| 이해충돌 | 제휴 계약 여부가 판정 상태·정렬에 영향 주지 않는다 |

### 6.4 제휴 연결 시 개인정보 전달과 안내 기준

| 항목 | 설계 |
|---|---|
| 기본 | 제휴 링크는 일반 외부 링크이며 입력값·결과를 파라미터로 붙이지 않는다 |
| 전달이 필요한 경우 | 사용자가 "상담 신청"을 눌러 별도 동의 화면에서 전달 항목별 체크박스(예: 업종, 매출 구간, 상담 희망 분야)를 직접 선택한 경우에만 전달. 판정 결과 전체는 전달하지 않음 |
| 동의 화면 필수 고지 | 전달받는 제휴사 상호, 전달 항목, 이용 목적, 보관 기간, 수수료 발생 가능 여부 `[개인정보 보호법 기준 검토 필요]` |
| 동의 철회·삭제 | 철회 접수 경로(문의 창구)와 제휴사에 삭제를 요청하는 절차를 동의 화면에 표시. 서비스 서버에는 입력값이 없으므로 서비스 측 삭제 대상은 동의 이력(동의 시각, 전달 항목, 제휴사)뿐 |
| `NEEDS_CHECK` 사용자 | 제휴 영역 문구는 "결과가 확정이 아니라서 상담이 필요하다"가 아니라 "원문 확인이 필요한 항목에 대해 전문가 상담을 선택할 수 있습니다"로 한정. "상담을 받아야 한다"는 권유 표현 금지. 제휴 영역은 `NEEDS_CHECK` 사유 목록과 시각적으로 분리 |

---

## 7. 데이터 스키마 및 운영·업데이트 프로세스

### 7.1 핵심 테이블

#### `source_document`

| 필드 | 타입 | 설명 |
|---|---|---|
| `doc_id` | uuid | |
| `source_tier` | enum(`S1`,`S2`,`S3`) | |
| `source_site` | enum(`data.go.kr`,`bizinfo.go.kr`,`sbiz24.kr`,`k-startup.go.kr`,`gov.kr`,`kosmes.or.kr`,`semas.or.kr`,`ols.semas.or.kr`,`law.go.kr`) | |
| `source_url` | url | |
| `doc_name` | string | 공고명, 첨부 파일명, 법령명 |
| `doc_type` | enum(`NOTICE`,`ATTACHMENT`,`AMENDMENT`,`GUIDELINE`,`LAW`,`INQUIRY_REPLY`) | |
| `published_at`, `fetched_at` | datetime | |
| `content_hash` | string | 변경 감지 |
| `file_archive_path` | string | 원본 보관 위치 |
| `law_effective_date`, `law_promulgation_no` | date, string | `doc_type = LAW` 일 때 시행일과 법률 번호. 개정 감지 시 이 값이 바뀌면 해당 법령을 근거로 한 `legal_basis` 규칙 전체를 재검수(7.2 8단계) |
| `reconciled` | bool | 이 문서의 최신 내용(해시)이 검수자 대조를 마쳤는지. 해시가 바뀌면 false 로 되돌림(7.2 5단계) |
| `extraction_status` | enum(`OK`,`PARTIAL`,`FAILED`,`NOT_ATTEMPTED`) | 텍스트 추출 결과. `FAILED`/`PARTIAL` 이면 검수자가 원문을 직접 열어 대조(7.5) |

#### `program`

| 필드 | 타입 | 설명 |
|---|---|---|
| `program_id` | uuid | |
| `program_name` | string | 공고 원문 표기 그대로 |
| `agency` | string | 주관기관 |
| `fiscal_year`, `round` | string | |
| `program_kind` | enum(`SUBSIDY`,`LOAN`,`VOUCHER`,`OTHER`) | 원문 기준 |
| `application_period_quote` | text | 접수 기간 원문 |
| `status` | enum(`DRAFT`,`PUBLISHED`,`EXPIRED`,`WITHDRAWN`) (파생·읽기 전용) | 저장값은 `program_track.status`. 파생 순서: 게시 트랙이 하나라도 있으면 `PUBLISHED` → (없고) `EXPIRED` 트랙이 하나라도 있으면 `EXPIRED` → (없고) 모든 트랙이 `WITHDRAWN` 이면 `WITHDRAWN` → 그 외 `DRAFT` |
| `verification_status` | enum(`UNVERIFIED`,`VERIFIED`) (파생·읽기 전용) | `is_current = true` 인 규칙이 하나라도 `UNVERIFIED` 이면 `UNVERIFIED`(7.1 공통 필드, 이전 버전 행은 제외) |
| `has_unreconciled_amendment` | bool (파생·읽기 전용) | 7.1 공통 필드 참조: 연결 문서 중 `reconciled = false` 인 것이 있거나 `is_current = true` 규칙의 `amendment_reconciled = false` 이면 true |
| `superseded_by` | fk | |
| `primary_doc_id` | fk → source_document | |
| `notice_date` | date | 공고일(원문). `evaluation_point = NOTICE_DATE` 규칙용 |
| `eligibility_complete` | bool (파생·읽기 전용) | 저장값은 `program_track.eligibility_complete` 이며, 사업 값은 모든 게시 트랙이 true 일 때만 true 인 파생값이다 |
| `duplicate_review_complete` | bool | 중복 제한 항목을 빠짐없이 옮겼다고 확인(3.3) |
| `duplicate_review_locator` | string | 공고에서 중복 제한 항목이 있는 절·페이지(검수자 기록). `NOT_RESTRICTED_BY_RECORDED_RULE` 의 근거 위치 |
| `duplicate_review_verified_at` | date | `duplicate_review_complete` 를 true 로 표시한 검수일. 쌍 판독의 `NOT_RESTRICTED_BY_RECORDED_RULE` 표시 근거(3.3) |
| `duty_review_complete` | bool | 사후관리 의무·제재 항목을 빠짐없이 옮겼다고 확인(4장). false 이면 4장 카드 상단에 "사후관리 항목 일부만 수록" 표시 |
| `link_status` / `link_checked_at` | enum(`OK`,`BROKEN`,`FILE_REPLACED`) / datetime | 원문 링크·첨부 상태(7.6) |
| `published_in_ruleset_version` | string | 이 사업의 현재 게시 규칙이 처음 반영된 **전역** `ruleset_version`(정보용). `ruleset_version` 은 규칙 JSON 전체의 배포 단위 버전(7.5)이며 결과 화면에는 전역 버전을 표시한다 |

#### `program_track`

공고 1건 안에서 지원 대상·한도·기간이 다른 세부 사업(트랙)을 나눠 저장한다. 트랙이 없는 사업은 트랙 1개(`track_name = 전체`)로 저장한다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `track_id` | uuid | |
| `program_id` | fk | |
| `track_name` | string | 원문 표기 그대로 |
| `application_start`, `application_end` | date | 원문 접수 기간. "예산 소진시까지", 상시 등 날짜가 없으면 NULL |
| `application_period_quote` | text | 이 트랙의 접수 기간 원문 표기(트랙마다 다를 수 있음). 사업 단위 `program.application_period_quote` 는 공고 전체 기간 |
| `evaluation_mode` | enum(`MATCHABLE`,`CHECKLIST_ONLY`) | 2.4 |
| `evaluation_mode_note` | text | 판단 근거(입력으로 평가 가능한 규칙 수/전체 규칙 수) |
| `eligibility_complete` | bool | 2.5 최소 충족 조건 |
| `status` | enum(`DRAFT`,`PUBLISHED`,`EXPIRED`,`WITHDRAWN`) | 사업 `status` 와 별개로 트랙 게시 여부 |
| `delegated_doc_ids` | array(fk) | 이 트랙의 규정을 위임받은 상위 문서(운영지침 등). 모두 `source_document` 로 저장·대조되어야 `eligibility_complete` 표시 가능 |
| `verification_status` | enum(`UNVERIFIED`,`VERIFIED`) (파생·읽기 전용) | 이 트랙에 적용되는 `is_current = true` 자격 규칙(`track_id` = 이 트랙 또는 NULL 공통)이 하나라도 `UNVERIFIED` 이면 `UNVERIFIED` |
| `has_unreconciled_amendment` | bool (파생·읽기 전용) | 이 트랙에 적용되는 `is_current = true` 자격 규칙의 `amendment_reconciled = false`, 또는 사업에 연결된 모든 문서(`program_document_link` 의 본문·첨부·변경공고·지침)와 `delegated_doc_ids` 문서 중 `reconciled = false` 가 있으면 true |

#### `program_document_link`

| 필드 | 타입 | 설명 |
|---|---|---|
| `program_id` | fk | |
| `doc_id` | fk | |
| `role` | enum(`BASE_NOTICE`,`ATTACHMENT`,`AMENDMENT`,`GUIDELINE`,`INQUIRY_REPLY`) | 한 공고에 연결되는 여러 문서의 역할. 기관 답변의 정본 관계는 `agency_inquiry.reply_doc_id` 이며, 답변을 승인할 때 같은 문서를 `INQUIRY_REPLY` 역할로 이 테이블에도 연결하고 `valid_to` 에 `agency_inquiry.valid_until` 을 복사한다. 두 값이 다르면 `agency_inquiry` 가 우선 |
| `effective_order` | int | 변경공고 적용 순서 |
| `valid_from`, `valid_to` | date | 문서 효력 구간(원문 기준) |

#### `duplicate_selector`

범주형 중복 제한 규칙이 지정하는 대상 조건을 담는 별도 테이블이다. selector를 수정하면 기존 행을 바꾸지 않고 새 `selector_version` 행을 만든다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `selector_id` | uuid | 버전별 행의 기본키 |
| `selector_key` | string | 같은 selector의 모든 버전이 공유하는 식별자 |
| `selector_version` | int | 수정 시 증가. (`selector_key`, `selector_version`) 유일 |
| `selector_type` | enum(`AGENCY_CATEGORY`,`COST_ITEM`,`FUND_TYPE`) | |
| `definition` | json | 원문이 지정한 대상 기관·분류·지원 내용 조건 |
| `definition_quote` | text | 정의의 원문 발췌 |
| `quote_public` | bool (기본 false) | `definition_quote` 공개 여부(R-09). 이 selector 를 쓰는 규칙의 공개 여부와 별개로 이 값만 따른다 |
| `source_doc_id`, `source_locator`, `verified_at`, `verified_by` | — | R-06 |
| `is_current` | bool | `selector_key` 당 true 인 행은 하나 |

- selector가 새 버전이 되면 그것을 참조하는 `duplicate_rule` 마다 새 `rule_version`(새 행, `counterpart_selector_id` 만 새 selector 행으로 교체, 이전 행은 `is_current = false`)을 만들고 `UNVERIFIED` 로 두어 7.3 승인 절차(작성자≠승인자)를 다시 거치게 한다. 승인 전까지 이전 버전이 사용되며(`is_current` 는 승인 시 전환), 승인된 규칙이 재승인 없이 바뀌지 않는다. 그리고 이전 버전에 대한 `program_category_map` 평가는 무효로 보아 모든 사업을 재평가 대상으로 올린다(3.3).

#### `program_category_map`

| 필드 | 타입 | 설명 |
|---|---|---|
| `program_id` | fk | |
| `selector_id` | fk → `duplicate_selector.selector_id` | 평가한 selector 버전 행. 조회는 현재 버전(`is_current`)과 일치하는 행만 유효 |
| `match` | enum(`MATCH`,`NO_MATCH`) | 검수자의 명시 평가. 행이 없으면 "미평가"이며 `NO_MATCH` 로 간주하지 않음 |
| `mapping_basis_quote` | text | 매핑 근거 원문 (`NO_MATCH` 도 사유 한 줄 필수) |
| `mapped_by`, `mapped_at` | string, datetime | |
| `selector_version_evaluated` | int | `selector_id` 가 가리키는 행의 `selector_version`(조회 편의용 복사). 현재 버전과 다르면 미평가로 취급 |

#### `agency_inquiry`

| 필드 | 타입 | 설명 |
|---|---|---|
| `inquiry_id` | uuid | |
| `program_id` | fk | 답변이 명시한 공고·차수와 일치해야 함 |
| `target_table`, `target_id` | enum(`eligibility_rule`,`duplicate_rule`,`post_management_duty`), uuid | 해석을 해제하려는 규칙(세 규칙 테이블 중 하나를 가리킴) |
| `inquiry_date`, `reply_date` | date | |
| `answer_form` | enum(`WRITTEN_OFFICIAL`,`ORAL`) | `ORAL` 은 해제 근거로 쓸 수 없음(1.3-1) |
| `reply_doc_id` | fk → source_document | `doc_type = INQUIRY_REPLY` |
| `reply_summary` | text | 답변 요지 |
| `applies_to_round_quote` | text | 답변이 명시한 공고명·회계연도·차수 원문 |
| `valid_until` | date | 1.3-1 기준 |
| `confirmed_by` / `approved_by` | string | 서로 달라야 함 |

#### `eligibility_rule`

| 필드 | 타입 | 설명 |
|---|---|---|
| `rule_id` | uuid | |
| `program_id` | fk | |
| `input_field` | enum | 2.1·2.2 변수명. `input_basis = DOCUMENT_ONLY` 규칙은 NULL 허용(이 경우 `required_documents` 필수, 2.5 `eval_rule` 이 먼저 처리) |
| `operator` | enum | 2.5 |
| `value` | json | 원문 값 |
| `value_unit` | string | |
| `track_id` | fk → `program_track` | 규칙이 속한 트랙. 공고 전체에 공통인 규칙은 트랙마다 복제하지 않고 `track_id = NULL`(공통)로 저장하며, 평가 시 각 트랙에 적용한다 |
| `evaluation_point` | enum(`NOT_DATE_BASED`,`DIAGNOSIS_DATE`,`NOTICE_DATE`,`APPLICATION_DEADLINE`,`PRIOR_FISCAL_YEAR_END`,`BEFORE_AGREEMENT`,`OTHER`) | 필수. 판정 시점(2.5). 날짜와 무관한 규칙은 `NOT_DATE_BASED`. 저장 시 검증: `operator = DATE_WITHIN_YEARS_OF` 이거나 `input_field` 가 `opening_date` 인 규칙은 `NOT_DATE_BASED` 를 쓸 수 없다(`NOTICE_DATE`/`APPLICATION_DEADLINE`/`DIAGNOSIS_DATE` 중 하나 필수) |
| `fiscal_year_basis` | enum(`NOTICE_DATE`,`APPLICATION_DEADLINE`,`DIAGNOSIS_DATE`) | `evaluation_point = PRIOR_FISCAL_YEAR_END` 일 때 필수. "직전 회계연도"의 기준일 |
| `reference_date_rule_quote` | text | 매출·업력 산정 기준 원문 보존용(판정에는 `evaluation_point` 를 쓴다) |
| `curable_quote` / `has_curable` | text / bool | "신청 전/평가 개시 전 해소 가능" 등 해소 가능성 원문과, 그 유무를 나타내는 판정용 bool. `has_curable = true` 이면 실패해도 `INELIGIBLE` 확정 금지. 판정은 bool 만 쓰므로 `quote_public = false` 여도 bool 은 공개 JSON에 포함된다(7.5) |
| `required_documents` | array(string) | 원문이 요구하는 증빙·조회처(`DOCUMENT_ONLY`·`needs_document` 규칙의 화면 표시용) |
| `requires_interpretation` | bool | |
| `rule_group` | string | 같은 사업 안의 그룹 ID (2.5) |
| `group_logic` | enum(`ALL`,`ANY`) | 그룹 결합 방식 |
| `input_basis` | enum(`STRUCTURED_SELF`,`SELF_DECLARED_FLAG`,`DOCUMENT_ONLY`) | 2.2. `REFERENCE_ONLY`, `SYSTEM`, `PROGRAM_HISTORY_SELF` 변수는 이 테이블에 저장할 수 없다 |
| `has_exception_quote` / `exception_quote` | bool / text | 이 규칙 자체에 붙은 원문 예외·단서(다른 규칙의 예외를 상속하지 않음) |
| `exception_applies_when_quote` | text | 예외가 적용되는 조건 원문 |
| `needs_document` | bool | 원문이 증빙 서류 기준을 명시 |
| `source_doc_id` | fk → source_document | 이 규칙의 근거 문서(본문, 첨부, 변경공고 중 어느 것인지) |
| `rule_version` / `supersedes_rule_id` | int / fk | 규칙 수정 이력. 수정 시 기존 행을 덮어쓰지 않고 새 버전을 만들고 이전 버전 연결 |
| `source_quote`, `source_url`, `source_doc_name`, `source_locator`, `verified_at`, `verified_by` | — | R-06 |

#### `duplicate_rule`, `post_management_duty`

3.4, 4.4 스키마 사용.

#### 공통 필드 (규칙 테이블)

`eligibility_rule`, `duplicate_rule`, `post_management_duty` 는 아래 필드를 공통으로 가진다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `requires_interpretation` | bool (기본 false) | 원문이 정량·명시 판정을 허용하지 않아 해석이 필요한 규칙(R-08). true 이면 판정에서 항상 확정을 하지 않는다: 자격 규칙은 `NEEDS_CHECK`, 중복 규칙은 `unresolved`(3.3), 사후관리 의무는 카드에 "해석 필요 `[주관기관 확인 필요]`" 표시. 기관 문의 해제 조건(1.3-1)을 충족한 `agency_inquiry` 가 있을 때만 false 로 바꾼다 |
| `quote_public` | bool (기본 false) | 원문 발췌 공개 여부. 발췌 저장(R-01)과 공개 배포(7.5)는 별개이며, false 여도 내부 검수에서는 원문 발췌 필드를 보존한다 |
| `verification_status` | enum(`UNVERIFIED`,`VERIFIED`) | 규칙 단위 검수 상태. 사용자 신고(7.6)는 규칙을 `UNVERIFIED` 로 되돌린다. 변경 감지(7.2 5단계)는 규칙 상태를 바꾸지 않고 문서 `reconciled = false` 로 판정을 차단한다. 사업 단위 `program.verification_status` 는 `is_current = true` 규칙이 하나라도 `UNVERIFIED` 이면 `UNVERIFIED` 인 파생값이다(이전 버전 행은 제외) |
| `amendment_reconciled` | bool | 이 규칙이 변경공고까지 대조되었는지. 사업 단위 `has_unreconciled_amendment` 는 이 값이 false 인 규칙이 있거나 연결된 `source_document.reconciled = false` 인 문서가 있으면 true 인 파생값이다(해시만 바뀌고 변경공고 문서가 없는 경우 포함) |
| `source_doc_id` | fk → `source_document` | 이 규칙의 근거 문서 |
| `is_current` | bool | 같은 규칙 계보(`supersedes_rule_id` 체인)에서 현재 버전만 true. 판정·배포·게시 게이트는 `is_current = true` 이고 `verification_status = VERIFIED` 인 행만 사용한다(이전 버전 행은 이력으로만 보존) |
| `rule_version` / `supersedes_rule_id` | int / fk | 규칙 수정 이력. 수정 시 기존 행을 덮어쓰지 않고 새 버전을 만들고 이전 버전 연결. `review_log.target_version` 과 7.3 승인 분리는 이 버전 단위로 적용 |

#### `legal_basis`

법령 근거를 규칙과 분리해 저장한다. 의무·제재 행(`post_management_duty`)이 `legal_basis_id` 로 참조한다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `legal_basis_id` | uuid | |
| `law_doc_id` | fk → `source_document` (`doc_type = LAW`) | 법령 문서와 시행일·법률 번호(`law_effective_date`, `law_promulgation_no`) |
| `locator` | string | 조항 번호(예: 장·조·항·호). 확인한 값만 기입 |
| `law_version` | json | `{법령명, 시행일, 법률 번호, 확인일}` |
| `quote` | text | 조문 발췌 |
| `quote_public` | bool (기본 true) | 조문 발췌 공개 여부. 법령 조문은 공개 법령이라 기본 true 이며, 여러 의무 행이 한 `legal_basis` 를 공유해도 공개 여부는 이 값 하나만 따른다(의무 행의 `quote_public` 과 충돌하지 않음). 이용 조건 확인 결과 비공개가 필요하면 false |
| `verified_at`, `verified_by` | — | R-06 |

#### `correction_notice`

7.6 정정 기록. 정정 공지 페이지(S7)와 영향 구간 기록에 쓴다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `notice_id` | uuid | |
| `program_id`, `track_id`, `rule_id` | fk | 정정 대상 |
| `corrected_at` | datetime | |
| `affected_period_start`, `affected_period_end` | datetime | 잘못된 규칙 버전이 게시된 기간 |
| `affected_ruleset_versions` | array(string) | 영향받은 `ruleset_version` 목록 |
| `summary_before`, `summary_after` | text | 정정 전·후 요지 |
| `affected_judgement_types` | array(enum) | 영향받은 판정 유형 |

#### `review_log`

| 필드 | 타입 | 설명 |
|---|---|---|
| `log_id` | uuid | |
| `target_table`, `target_id` | string | |
| `target_version` | int | 승인 대상이 된 `rule_version` 또는 `ruleset_version`. 승인은 특정 버전에만 유효 |
| `action` | enum(`CREATE`,`UPDATE`,`APPROVE`,`REJECT`,`EXPIRE`,`AGENCY_INQUIRY`,`CORRECTION`) | |
| `actor` / `author` / `approver` | string | `APPROVE` 는 `author != approver` 일 때만 유효 |
| `agency_inquiry_id` | fk | 기관 문의 근거는 `agency_inquiry` 테이블 참조(1.3-1) |
| `diff` | json | |
| `acted_at` | datetime | |

### 7.2 수집 → 검수 → 게시 → 만료 워크플로우

| 단계 | 작업 | 담당 | 산출 | 통과 조건 |
|---|---|---|---|---|
| 1 수집 | S3 Open API·사이트 목록 주기 수집, S2 원문·첨부 다운로드 | 수집 배치 | `source_document`, `program(DRAFT)` | `content_hash` 신규 또는 변경 |
| 2 규칙 초안 | 원문에서 자격·중복·사후관리 문구 추출 후 규칙 레코드 초안 작성. 자동 추출은 초안일 뿐이다 | 데이터 담당 | 규칙(`UNVERIFIED`) | 각 규칙에 원문 발췌 필드(R-01에 정의된 테이블별 필드) 존재 |
| 3 원문 대조 검수 | 검수자가 본문·첨부 공고문·변경공고·법령 원문과 규칙을 1건씩 대조. 변경공고 유무 확인. 본문이 "공고문 및 첨부파일 확인"처럼 세부를 위임하면 위임된 첨부와 운영지침(`program_track.delegated_doc_ids`)까지 대조해야 `eligibility_complete` 를 표시할 수 있다 | 검수자 (작성자와 다른 사람) | `VERIFIED`, `amendment_reconciled=true`, 연결 문서의 `source_document.reconciled=true`, 해당 시 `eligibility_complete` / `duplicate_review_complete` / `duty_review_complete` 표시 | 모든 필수 필드 충족, 작성자≠승인자(`review_log.APPROVE`, 승인 대상 버전 명시) |
| 4 게시 | 운영자가 게시 게이트를 확인한 **트랙 단위로** `program_track.status=PUBLISHED` 로 바꾼다. 사업 `status=PUBLISHED` 는 게시 트랙이 하나 이상일 때 파생 | 운영자 | 서비스 노출 | 3단계 통과 **그리고** 게시 게이트 충족: ① `sanction_status = NOT_CHECKED` 의무 0건 ② 자격 규칙·중복 규칙·사후관리 의무의 원문 발췌 필드(R-01에 정의된 테이블별 필드)와 `source_url`/`source_locator`/`verified_at` 공란 0건 ③ 부록 A 자동 테스트 전부 통과(7.5) ④ `author != approver` |
| 5 변경 감지 | ① 게시된 공고의 `content_hash` 변경 또는 변경공고 등록: 해당 `source_document.reconciled = false` 로 설정한다(→ 파생값 `program.has_unreconciled_amendment = true`, 7.1 공통 필드). 해당 사업의 자격 판정·중복 판독·사후관리 카드를 즉시 `NEEDS_CHECK`/"원문 확인 중"으로 강등한다. ② 검수 중 새로 생긴 `sanction_status = NOT_CHECKED` 의무 발견(4.5): 사후관리 카드만 강등한다. 강등은 `manifest.json` 에 즉시 반영해 배포한다(7.5): 자격 판정은 `demoted_track_ids`(영향받는 트랙. 문서 단위 변경이면 그 사업의 모든 트랙 ID), 중복 판독은 `demoted_program_ids`(그 사업 ID), 사후관리 카드는 `demoted_duty_program_ids`(그 사업 ID). 문서 변경(①)은 세 목록 모두에 반영한다 | 배치 | 알림 | 자동 |
| 6 재검수 | 변경 전·후 문서를 비교(`diff`)해 바뀐 부분과 연결된 규칙만 우선 재검수한다. 변경공고가 "수정 내용 한 줄 요약"만 있어 바뀐 범위를 특정할 수 없으면 해당 트랙 전체를 3단계로 재검수한다. 완료 후 규칙의 `amendment_reconciled=true` 와 해당 문서의 `source_document.reconciled=true` 를 설정한다(둘 다 설정되어야 파생값 `has_unreconciled_amendment` 가 해제됨) | 검수자 | | |
| 7 만료 | 원문의 접수 종료·예산 소진 공지 확인 시 해당 트랙을 `EXPIRED` 로 표시(R-07) | 운영자 | 정렬상 마지막(5.4)·만료 표시와 원문 링크 | 원문 확인 |
| 8 법령 개정 | law.go.kr 개정 감지(`law_effective_date`·`law_promulgation_no` 변경) 시 해당 `legal_basis` 를 참조하는 `post_management_duty` 행을 즉시 `UNVERIFIED` 로 전환하고 그 사업을 `manifest.json` 의 `demoted_duty_program_ids` 에 반영해 배포한 뒤(재검수 전까지 사후관리 카드에 "근거 법령 개정 확인 중" 표시, 4.5), 전체 재검수 | 검수자 | | |
| 9 해석 해제 만료 | 배치가 `agency_inquiry.valid_until` 경과를 감지하면 해당 규칙의 `requires_interpretation` 을 true 로 복원하고(정적 JSON 재생성·배포), 영향받는 트랙·사업을 `manifest.json` 강등 목록에 반영한다 | 배치 | 알림 | 자동 |

### 7.3 운영 기준과 검수 인력

| 항목 | 값 |
|---|---|
| 검수 역할 | 작성자(원문→규칙 입력), 승인자(원문 재대조 후 승인), 운영자(게시·만료·정정) |
| 승인 분리 규칙 | ① 한 규칙·사업 버전에 대해 `author` 와 `approver` 는 같은 계정일 수 없다. 시스템이 `APPROVE` 저장 시 `author == approver` 를 거부한다. ② 운영자 역할은 작성자나 승인자가 겸할 수 있으나, 겸하는 경우에도 ①을 우회할 수 없고 자신이 작성한 버전의 게시 승인은 할 수 없다. ③ 기관 문의 기록(`agency_inquiry`)은 `confirmed_by` ≠ `approved_by`. ④ MVP 최소 인원은 2인(A 작성·B 승인, 다음 건은 교차). 1인 운영 시에는 게시를 하지 않는다 |
| 검수 처리량 | `{슬롯: 사업 1건당 검수 소요 시간 측정 후 확정}`. 측정 전에는 초기 게시 규모(1.1-1)를 확정하지 않는다 |
| 파일럿 측정 항목 | 사업 N건을 파일럿 검수하면서 역할별(작성·승인·문의 대응·정정) 소요 시간, 사업당 규칙 수, 원문 변경 발생률, 재검수 반려율, 1인이 하루에 소화한 건수를 `pilot_metrics` 로 기록하고, 이 값으로 처리량·수집 주기·초기 게시 규모를 정한다 `{슬롯: 파일럿 건수}` |
| 검수 우선순위 | ① 접수 중이거나 곧 접수 예정인 공고 ② 이용자 입력이 많은 업종 대상 공고 ③ 그 외 |
| 검수 경과 표시 기준 | 사업의 `verified_at` 이후 `{슬롯: 일수}` 가 지나면 결과 화면에 "원문 재확인" 문구를 표시(5.4). 이 일수는 파일럿 후 정한다 |
| 신규 공고 수집 주기 | `{슬롯: 운영 중 결정}` |
| 변경 감지 후 재검수 목표 시간 | `{슬롯}` |
| 법령 개정 확인 주기 | `{슬롯}` |
| 검수 지연 중 노출 | 변경 감지 시 해당 사업은 즉시 `NEEDS_CHECK`(2.5 1순위)로 강등되고 "원문 변경 확인 중" 표시. 재검수 완료 전까지 확정 상태(`ELIGIBLE`/`INELIGIBLE`, `RESTRICTED`/`RESTRICTED_PARTIAL`/`NOT_RESTRICTED_BY_RECORDED_RULE`)와 `CHECKLIST` 확인 목록을 출력하지 않는다 |
| 변경 감지 실패 대응 | 게시된 사업의 `link_checked_at` 이 `{슬롯: 일수}` 를 넘기면 "원문 확인 후 {일수} 경과" 표시. 정기 링크·해시 점검 배치가 실패하면 운영자에게 알리고, 실패 지속 시 해당 사업을 `NEEDS_CHECK` 로 강등 |
| 서비스 노출 검증 기준일 표시 위치 | 모든 결과 화면 상단 + S7 |
| 출시 가능 판단 | 7.3 슬롯(검수 처리량, 수집 주기, 재검수 목표 시간), 7.5의 긴급 강등 최대 전파 시간이 모두 채워지고 1.1-1 초기 게시 규모가 확정되기 전에는 공개 출시하지 않는다 |

### 7.4 품질 지표

- 게시된 규칙 중 원문 발췌 필드(R-01에 정의된 테이블별 필드) 공란 비율 = 0 (게시 차단).
- 게시된 사업 중 `amendment_reconciled=false` 비율 = 0 (또는 `NEEDS_CHECK` 강제).
- `author == approver` 인 `APPROVE` 기록 = 0 (시스템 차단, 감사 시 전수 점검).
- `duplicate_review_complete = true` 사업 중 미평가 범주 selector가 남은 건수 = 0.
- 게시된 사업 중 `sanction_status = NOT_CHECKED` 의무가 있는 건수 = 0 (4.5, 7.2 게시 게이트가 차단).
- 규칙별 샘플 재검수 오류율 `{슬롯}`.
- 사용자 신고(원문 불일치) 접수 시 해당 규칙 즉시 `UNVERIFIED` 로 전환.

### 7.5 수집·파싱·배포 구조 (GitHub → Vercel 전제)

| 구성 | 설계 | 열린 쟁점 |
|---|---|---|
| 공고 발견 | data.go.kr Open API 호출(서버 측, API 키는 환경변수), 기업마당 등은 이용약관·robots 허용 범위 안에서만 | 사이트별 수집 허용 여부, API 호출 한도 `[약관 확인 필요]` |
| 원문 확보 | 첨부(HWPX/HWP/PDF)는 원본을 그대로 보관하고 `content_hash` 계산. 텍스트 추출은 검수자 보조용. **HWPX를 우선**(압축 문서 안 XML에서 텍스트 추출, 2026-12-01 공고 1건에서 정상 추출 확인), 같은 문서의 PDF는 한글이 누락되는 경우가 있어(같은 공고에서 확인) 보조 수단으로만 쓰고 OCR 필요 여부를 평가. 첨부가 HWP(구형) 또는 이미지 PDF뿐이면 추출 실패로 보고 검수자가 원문을 직접 열어 대조 | 구형 HWP 추출 도구, OCR 정확도, 추출 오류율. 추출 텍스트는 규칙 근거가 아니라 검수 초안이며, 근거는 원본 문서의 위치(`source_locator`) |
| 규칙 초안 | 자동 추출 결과는 `UNVERIFIED` 초안. 게시는 검수 승인 후에만 | 자동 추출 사용 범위 |
| 수집·점검 배치 | 장시간 실행이 필요한 수집·파싱·링크 점검은 Vercel 서버리스 함수 제한(실행 시간, 파일 시스템) 안에서 처리 가능한지 확인한다. 불가하면 별도 실행 환경(예: GitHub Actions 스케줄)에서 수행하고 결과만 저장소/스토리지에 반영 | Vercel 플랜별 함수 실행 제한과 Cron 사용 가능 범위 `[Vercel 문서 최신본 확인 필요]` |
| 원문 보관 | 원본 파일은 저장소 소스가 아니라 객체 스토리지에 보관(용량·저작권 이용 조건 확인). 저장소에는 해시·메타데이터만 | 저작권·이용 조건 `[약관 확인 필요]` |
| 규칙 배포 | 검수 승인된 규칙을 `ruleset_version` 이 붙은 정적 JSON으로 생성해 GitHub에 커밋하고 Vercel이 배포. 브라우저가 이 JSON으로 판정(5.3) | 규칙 JSON 크기, 공개 범위(아래) |
| 공개 데이터 범위 | 공개 JSON에는 판정에 필요한 규칙 필드, `source_url`, `source_doc_name`, `source_locator`, `verified_at` 를 넣는다. **판정에 쓰는 bool 필드**(`has_exception_quote`, `has_curable`, `has_applies_when`, `exception_check_required`, `requires_interpretation`, `needs_document`)는 발췌 공개 여부와 무관하게 항상 공개 JSON에 포함한다(판정이 텍스트 유무에 의존하지 않도록). **판정·표시에 필요한 메타 필드**(`program.notice_date`, `program_track.track_id/track_name/status/application_start/application_end`, `evaluation_mode`, `eligibility_complete`, `duplicate_review_complete`, `duplicate_review_locator`, `duplicate_review_verified_at`, `program_category_map` 의 `MATCH/NO_MATCH`, `duplicate_selector.definition`, 규칙 구조 필드)와 기간 표기 필드(`duty_period_quote`, `application_period_quote`, `reference_date_rule_quote`: 날짜·기간 표기이며 의무·제한·제재 문구의 발췌가 아님)는 `quote_public` 과 무관하게 항상 공개 JSON에 포함한다. 모든 원문 발췌 필드(`source_quote`, `exception_quote`, `scope_quote`, `duty_text_quote`, `sanction_quote`, `sanction_condition_quote`, `sanction_ref_quote`, `definition_quote`, 법령 `quote` 등)는 검수자가 이용 조건을 확인해 `quote_public = true` 로 표시한 행만 포함한다(규칙 테이블 기본 false, `duplicate_selector` 기본 false, `legal_basis` 기본 true — 각 행의 자기 `quote_public` 만 따름). false 인 규칙은 3.2 제한 근거, 4장 카드, 5.4 판정 근거 어디서나 발췌문 대신 **원문 문서명·위치·링크와 규칙 필드(연산자·값, 제한 범위, 제재 유형 `sanction_types`)를 정해진 틀로 렌더링한 요약**만 보여 준다. `sanction_status` 별 안내 문구(4.5)는 발췌문이 아니므로 공개 여부와 무관하게 표시한다 `[이용 조건·저작권 확인 필요]`. 검수자 이름, 내부 메모, 기관 문의 요지, 미게시 초안은 공개 JSON에 넣지 않는다 | 발췌 공개 허용 기준 |
| 캐시·갱신 | `rules.<ruleset_version>.json` 은 파일명에 버전을 포함해 장기 캐시를 허용한다. `manifest.json` 은 CDN·브라우저 캐시에 남지 않도록 `Cache-Control: no-cache`(매번 재검증) 로 내려주고 클라이언트는 `fetch(..., { cache: 'no-store' })` 로 요청한다. 이 manifest가 최신 버전, `min_supported_version`, 미검수(DRAFT) 공고 수 `unreviewed_program_count`(1.1-1 "미검수 공고 {N}건" 표시용, 사업명은 포함하지 않음), 자격 판정 강등 대상 트랙 목록(`demoted_track_ids`)과 중복 판독 강등 대상 사업 목록(`demoted_program_ids`, 사업 단위), 사후관리 카드 강등 대상 사업 목록(`demoted_duty_program_ids`, 사업 단위)을 가리킨다. 브라우저는 결과 화면을 열 때마다 manifest를 확인하고, 로드한 버전이 `min_supported_version` 보다 낮으면 판정을 표시하지 않고 새로고침을 요구한다. 판정 중 새 버전이 확인되면 "규칙이 갱신되었습니다, 다시 판정합니다" 배너와 함께 재평가한다. `demoted_track_ids` 에 있는 트랙은 로드한 규칙이 구버전이어도 `NEEDS_CHECK` 로 강등 표시한다 | 긴급 강등 전파 기준(아래) |

**긴급 강등 전파 기준**: "즉시"는 "강등 배포가 완료된 시점부터 다음 manifest 확인 시"를 뜻한다. 보장 범위는 다음과 같다.
- manifest 확인 시점: 결과 화면 진입, 결과 탭 전환, 판정 재실행 직전, 결과 화면을 열어 둔 경우 `{슬롯: 폴링 간격}` 마다.
- 최대 전파 시간 = 강등 배포 소요 시간 + manifest 폴링 간격. 출시 전 스테이징에서 `{슬롯: 최대 전파 시간}` 을 측정해 기준값으로 확정하고, 이 값이 확정되기 전에는 공개 출시하지 않는다(7.3 출시 가능 판단).
- 전파 시간 동안 이미 열려 있는 결과 화면은 구버전 판정을 보여 줄 수 있다. 이 한계를 이용 안내와 S7 페이지에 명시한다.
- manifest를 가져오지 못하면(네트워크 오류) 판정을 표시하지 않고 "규칙 최신 여부를 확인하지 못했습니다" 를 표시한다(구버전 판정을 조용히 보여 주지 않음).
- 규칙 JSON 생성 CI는 부록 A 테스트를 실행하고 하나라도 실패하면 배포하지 않는다. 테스트는 부록 A의 사례를 자동화 테스트로 이전한 것이다.

**그 밖의 구성**

| 구성 | 설계 | 열린 쟁점 |
|---|---|---|
| 접근 통제 | 검수 도구(작성·승인 화면)는 로그인 보호. 공개 사이트와 분리된 경로 | 인증 방식 |
| 비밀값 | API 키·토큰은 저장소에 커밋하지 않고 Vercel 환경변수·GitHub Secrets에 보관 | |

### 7.6 오류 신고와 정정 절차

| 단계 | 처리 |
|---|---|
| 접수 | 사용자가 "원문과 다릅니다" 신고(사업명, 행, 내용, 연락 수단은 선택 입력). 전송 항목은 사업 ID, 규칙 ID, `ruleset_version`, 사용자가 쓴 내용으로 한정한다. 사용자의 사업자 입력값과 진단 결과는 자동으로 첨부하지 않는다. 연락 수단은 답변이 필요한 경우에만 선택 입력하며 개인정보 처리 안내를 함께 표시한다 `[개인정보 보호법 기준 검토 필요]` |
| 즉시 조치 | 해당 규칙 `UNVERIFIED` 전환, 해당 사업 판정은 `NEEDS_CHECK` 로 강등하고 `manifest.json` 에 추가해 배포한다(자격 규칙이 특정 트랙에만 속하면 그 트랙, 공통 규칙이면 사업의 모든 트랙을 `demoted_track_ids` 에, 신고 대상이 중복 규칙이면 그 사업을 `demoted_program_ids` 에, 사후관리 의무 행이면 그 사업을 `demoted_duty_program_ids` 에). 사용자에게 적용되는 시점은 7.5의 긴급 강등 전파 기준을 따른다 |
| 검수 | 7.2의 3단계 재대조. 결과가 정정이면 새 `rule_version` 생성, 이전 버전과 `diff` 를 `review_log`(`CORRECTION`)에 남김 |
| 이미 결과를 본 사용자 | 서버에 사용자 입력이 없어 개별 통지는 불가. 대신 정정 공지 페이지(S7)에 정정일, 사업명, 정정 전·후 요지, 영향받는 판정 유형을 게시하고, 결과 화면에서 정정된 사업에 "정정됨 {정정일}" 배지를 표시 |
| 영향 범위 추적 | 개인 단위 추적은 하지 않는다. `correction_notice` 의 `affected_period_start/end`(잘못된 버전이 게시된 기간)와 `affected_ruleset_versions` 로 영향 구간을 기록 |
| 원문 링크 끊김·첨부 교체 | `link_status` 가 `BROKEN` 또는 `FILE_REPLACED` 이면 7.2의 5단계(변경 감지)와 동일하게 강등. 대체 원문 URL이 확인되면 검수자가 재등록 |

---

## 8. 구현 전 열린 항목 (확인 필요)

| # | 항목 | 확인 대상 |
|---|---|---|
| 1 | data.go.kr Open API(15157820) 응답 필드 중 자격 요건·마감 필드 제공 범위, 호출 한도, 이용 약관 | 공공데이터포털 API 명세 |
| 2 | 사업자 정보 및 업종 코드 검증용 공공 API 사용 여부 | 공공데이터포털 |
| 3 | 주요 사업별 중복 제한 문구 위치와 변경공고 이력 | 각 주관기관 공고 원문 |
| 4 | 환수·제재부가금·참여제한 관련 법령 조항 번호와 현행 수치 | law.go.kr 현행본 |
| 5 | 제휴(CPA) 계약 형태의 법적 검토. 정책자금 컨설팅 제휴·기업대출 비교의 MVP 보류 해제 조건(6.3) 충족 여부 | 법무 |
| 6 | 사용자 입력 저장 여부와 개인정보 처리 방침 | 법무·개인정보 보호 |
| 7 | 규칙 JSON 크기, 원문 발췌(`quote_public`)의 공개 허용 기준, manifest 폴링 간격과 긴급 강등 최대 전파 시간(7.5) | 이용 조건·저작권 확인, 스테이징 측정 |
| 8 | Vercel 함수·Cron 제한과 수집 배치 실행 위치(7.5) | Vercel 문서 최신본 |
| 9 | 검수 처리량 측정, 초기 게시 규모(1.1-1) 확정 | 파일럿 검수 |
| 10 | `정책자금길잡이(시범운영)` 의 입력 항목·판정 방식 확인(1.1-0 차별 가설 갱신) | 소상공인정책자금 사이트(로그인 필요) |
| 11 | 지자체 단독 사업(보증, 직접지불 등)을 MVP 범위(1.1-1)에 포함할지 결정. 현재 제외이며 포털 공고의 상당수가 이 유형 | 파일럿 결과, 범위 결정 |
| 12 | 정책자금 융자 사후관리·기한이익상실 근거 조항과 약정서 구조 | 융자 지침, 법령 |
| 13 | 보조금법 시행령(제재부가금 산정, 수행 배제 기간) 확인 | 국가법령정보센터 |
| 14 | `evaluation_mode` 임계값(입력 평가 가능 규칙 비율) 결정 | 파일럿 |
| 15 | 실제 신청서·사업계획서 서식 파일 조사(필요 서류 목록의 `required_documents` 수집 방식) | 주관기관 공고 첨부 |

---

## 부록 A. 판정 로직 테스트 케이스 (구현 전 합의용)

로직 변경 시 아래 케이스가 모두 기대 결과를 내야 한다. 값은 전부 가상 예시이며 실제 사업·수치가 아니다.

| # | 대상 | 상황 | 기대 결과 |
|---|---|---|---|
| T1 | 2.5 | 사업에 자격 규칙 0건 | `NEEDS_CHECK` (`ELIGIBLE` 금지) |
| T2 | 2.5 | 규칙은 있으나 `eligibility_complete = false` | `NEEDS_CHECK` |
| T3 | 2.5 | `needs_document = true` 규칙, 자가 입력이 기준과 다름 | `NEEDS_CHECK` + "자가 입력값이 공고 기준과 다름" (`INELIGIBLE` 금지) |
| T4 | 2.5 | `needs_document = false` 규칙, 입력이 기준과 다르고 예외 없음 | `INELIGIBLE` |
| T5 | 2.5 | 규칙 R1은 실패(예외 없음), 같은 그룹 규칙 R2에만 예외 있음 (`ALL` 그룹) | `INELIGIBLE` (R2의 예외가 R1 실패를 가리지 않음) |
| T6 | 2.5 | 실패한 규칙 R1 자체에 예외·단서 있음 | `NEEDS_CHECK` + `has_partial_fail` |
| T7 | 2.5 | 한 그룹 `FAIL`, 다른 그룹 `NEEDS_CHECK` | `INELIGIBLE` + `unresolved` 목록 표시 |
| T8 | 2.5 | `flags` 로 체납 해당 입력 | `NEEDS_CHECK` (`INELIGIBLE` 금지) |
| T9 | 3.3 | 사업 쌍에 규칙 0건, 양쪽 `duplicate_review_complete = true`, 미평가 범주 selector 없음 | `NOT_RESTRICTED_BY_RECORDED_RULE`, 표시명은 3.3-1 |
| T10 | 3.3 | 규칙 0건, 한쪽 `duplicate_review_complete = false` | `NEEDS_CHECK` |
| T11 | 3.3 | A 공고에 범주형 규칙 있음, B와의 `program_category_map` 기록 없음 | `NEEDS_CHECK`("범주 매핑 미평가"), `NOT_RESTRICTED` 금지 |
| T12 | 3.3 | 범주형 규칙 있음, B가 `NO_MATCH` 로 명시 평가됨 | 이 규칙은 제외하고 나머지로 판독 |
| T13 | 3.3 | `FULL_BAN` 규칙 1건 확정 + 다른 규칙 1건 예외 때문에 미확정 | 대표 `RESTRICTED`, `unresolved` 1건 보존, "추가 확인 항목 1건" 표시 |
| T14 | 3.3 | `SAME_ITEM_BAN`, 사용자가 비용 항목을 입력했고 겹치지 않음, 다른 규칙 없음, 검수 완료 | `NOT_RESTRICTED_BY_RECORDED_RULE` |
| T15 | 3.3 | `SAME_ITEM_BAN`, 사용자가 비용 항목 미입력 | `NEEDS_CHECK` + 입력란 표시 |
| T16 | 4.4 | 제재 문구를 찾지 못한 의무 (`NOT_STATED_IN_DOC`) | 저장 가능, 카드에 "제재 문구를 찾지 못함, 별도 규정 확인", "제재 없음" 표기 금지 |
| T17 | 7.3 | `author == approver` 로 승인 시도 | 시스템 거부 |
| T18 | 1.3-1 | 구두 안내(`ORAL`)로 `requires_interpretation` 해제 시도 | 거부 |
| T19 | 7.5 | 로드한 규칙 버전이 manifest의 `min_supported_version` 보다 낮음 | 판정 미표시, 새로고침 요구 |
| T20 | 7.5 | manifest 요청 실패(네트워크 오류) | 판정 미표시, "규칙 최신 여부를 확인하지 못했습니다" |
| T21 | 7.5 | 트랙이 `demoted_track_ids` 에 있고 로드한 규칙은 구버전 | 해당 트랙 `NEEDS_CHECK` 강등 표시(같은 사업의 다른 트랙은 영향 없음) |
| T22 | 7.2 | 사업에 `sanction_status = NOT_CHECKED` 의무가 1건 있음 | 해당 사업의 트랙을 `PUBLISHED` 로 전환하는 것을 거부 |
| T23 | 5.4 | `quote_public = false` 규칙의 판정 근거 보기 | 발췌 칸 없음, 문서명·위치·링크·검수일 표시. 규칙 요약은 필드 렌더링 |
| T24 | 3.3 | 범주 selector가 새 버전이 됨 | 이전 버전 `program_category_map` 평가는 무효, 완료 표시된 모든 사업의 `duplicate_review_complete` 가 false 로 되돌려짐 |
| T25 | 3.3 | 금액 기준 중복 제한 규칙(`CONDITIONAL`) | 항상 `unresolved`(조건부 규칙 사유, 화면에 금액 기준은 원문 확인 안내) |
| T26 | 2.2 | `REFERENCE_ONLY`(`enterprise_size_basis`) 변수를 `input_field` 로 하는 규칙 저장 시도 | 저장 거부 |
| T27 | 2.4 | `evaluation_mode = CHECKLIST_ONLY` 트랙 | 상태 배지 없이 확인 목록 출력, 요약 건수에서 `ELIGIBLE`/`INELIGIBLE`/`NEEDS_CHECK` 와 분리 집계 |
| T28 | 2.5 | 공고 1건에 트랙 3개, 트랙 A만 입력 규칙이 충족 | 트랙별 행으로 각각 평가, 한 트랙 결과가 다른 트랙에 영향 없음 |
| T29 | 2.5 | `evaluation_point = APPLICATION_DEADLINE` 규칙이고 트랙의 `application_end` 가 NULL | `NEEDS_CHECK` |
| T30 | 2.5 | 규칙에 `curable_quote` 가 있고 입력이 기준과 다름 | `NEEDS_CHECK` + `has_partial_fail`, `INELIGIBLE` 금지 |
| T31 | 2.5 | 횟수·기간 기준("최근 N년간 M회") 규칙 | `requires_interpretation = true` 로 저장, 항상 `NEEDS_CHECK`(또는 `CHECKLIST_ONLY`) |
| T32 | 5.4 | 접수 종료일 NULL 트랙과 종료일 있는 트랙이 같은 상태 | 종료일이 아직 지나지 않은 트랙 → 종료일 NULL 트랙(원문 표기 `application_period_quote` 표시) → 종료일이 지난 `만료 가능` 트랙 순(5.4) |
| T33 | 7.2 | 위임 문서(`delegated_doc_ids`) 중 하나가 미대조 | `eligibility_complete` 표시 불가 |
| T34 | 4.1 | 융자(`LOAN`) 사업의 환수 카드 | 보조금법 조항을 인용하지 않고 해당 약정·지침 원문만 표시 |
| T35 | 6.1 | 정책자금 컨설팅 제휴·대출 비교 영역 | MVP에서 노출되지 않음(6.3 해제 조건 충족 전) |
| T36 | 2.5 | 지역·업종 규칙(`evaluation_point = NOT_DATE_BASED`) | 날짜 없이 평가되어 `PASS`/`FAIL` 가능(`NEEDS_CHECK` 로 떨어지지 않음) |
| T37 | 3.3 | 한 사업의 게시 트랙이 0개(DRAFT 만 있음)인 쌍 | `duplicate_ready` 거짓 → `NEEDS_CHECK` |
| T38 | 5.4 | `EXPIRED` 로 확인된 `ELIGIBLE` 트랙과 만료되지 않은 `NEEDS_CHECK` 트랙 | `EXPIRED` 트랙은 별도 "접수 종료 확인됨" 구획의 맨 아래, `NEEDS_CHECK` 가 먼저 |
| T39 | 7.1 | 같은 규칙의 이전 버전 행(`is_current = false`)이 남아 있음 | 판정·배포·게시 게이트가 이전 버전 행을 무시 |
| T40 | 2.3 | `biz_type = 프리랜서(사업자등록 없음)` 이면서 `biz_registration_status = 있음`, 경고를 무시하고 진행 | 관련 필드가 `conflicted_fields` 에 담겨 그 필드를 쓰는 규칙은 `NEEDS_CHECK` |
| T41 | 4.2 | 이행 상태를 선택하지 않은 의무 | `불확실` 과 같게 카드 출력, 건수 "확인 필요"에 포함 |
