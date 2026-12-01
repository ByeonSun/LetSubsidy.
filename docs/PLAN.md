# 숨은 정부지원금·정책자금 매칭 및 반납 리스크 진단기 — 세부 기획서

- 문서 버전: v0.4 (PLAN_REVIEW_v0.3.md 7건 대조 반영 + 자체 점검). 이전 판은 `PLAN_v0.2.md`, 변경 이력은 GitHub 커밋으로 보관
- 작성 기준일: 2026-12-01
- v0.4 변경 요약: 범주 selector 별도 테이블과 FK 정리(3.4·7.1), `quote_public` 별 화면 동작과 R-01/R-06 정합(1.3·5.4·7.5), `NOT_CHECKED` 제재 의무는 게시 차단으로 통일(4.5·7.2·7.4), 모든 입력 변수의 `input_basis` 매핑(2.2), `received_amount` MVP 제외(3.3·3.4), `INQUIRY_REPLY` 문서 링크 역할(7.1), 긴급 강등 전파 기준(7.5·7.6), 신고 전송 범위(7.6), 테스트 자동화 게이트(7.5·부록 A)
- v0.3 변경 요약: 증빙 필요 규칙은 자가 입력 불일치로 `FAIL` 확정 금지, 예외·단서 개별 규칙 판정, 확정 제한과 미확정 동시 보존, 범주 매핑 누락 구분, 제재 상태 모델, 기관 문의 조건, 규칙 JSON 공개·캐시, 승인 분리, 표시명 통일, 테스트 케이스
- v0.2 변경 요약: 판정 로직 경계 조건 수정(2.5), 자가 입력 판정 한계(2.2·2.4), 중복 판독 상태 정리(3.3), 사업 범위·근거 충돌 기준(1.1-1·1.3-1), 사후관리 제재 표현 확장(4.4), 개인정보·URL 상태 충돌 해소(5.3), 제휴 개인정보 전달(6.4), 수집·배포 구조(7.5), 정정 절차(7.6)
- 관할: 대한민국
- 표기 규칙: `[공고문 원문 확인 필수]`, `[주관기관/지침 최신본 대조 필요]`, `{슬롯}` 은 공식 출처 원문으로 채워야 하는 값이다. 이 문서는 금액·금리·비율·기한·조항 번호를 기재하지 않는다.

---

## 1. 서비스 개요 및 무추론·무추상 설계 원칙

### 1.1 목적과 사용자 가치

| 항목 | 정의 |
|---|---|
| 대상 | 소상공인, 프리랜서(개인사업자), 중소기업 대표 |
| 해결하는 판단 | (a) 내 사업체가 공고문상 신청 자격을 충족하는 사업은 무엇인가 (b) 그중 동시에 받을 수 없는 조합은 무엇인가 (c) 받은 뒤 어떤 행위가 반환·제재 사유가 되는가 |
| 산출물 | 사업별 적격 상태(3단계) + 사업 쌍별 중복 제한 판독 + 사후관리 리스크 체크리스트. 모든 행에 출처 URL·문서명·검증 기준일 부착 |
| 비목적 | 선정 가능성 예측, 수령 가능 금액 산정, 신청서 대필, 세무·노무·법률 자문 |

### 1.1-1 다루는 사업의 범위 (MVP 기준)

| 구분 | MVP 포함 | MVP 제외 | 비고 |
|---|---|---|---|
| 사업 유형 | 보조금·지원금(`SUBSIDY`), 정책자금 융자(`LOAN`) | 바우처(`VOUCHER`), 세제 혜택, 보증, 지자체 단독 소규모 사업 | 제외 유형은 2차 범위. 포함 시 유형별 사후관리 근거(보조금법 계열 / 정책자금 지침)가 달라 4장 구조를 따로 설계해야 함 |
| 주관기관 | `kosmes.or.kr`, `semas.or.kr`(`ols.semas.or.kr` 포함), `k-startup.go.kr` 에 공고가 게시된 사업 | 그 외 기관 | 그 외 기관 공고는 S3(bizinfo.go.kr 등)에서 발견되어도 `program.status = DRAFT` 로 두고 게시하지 않음 |
| 게시 단위 | 검수 완료된 공고만 | 미검수 공고 | 미검수 공고는 결과에 "미검수 공고 {N}건 존재, 원문 직접 확인"으로 건수만 표시할 수 있고 판정은 표시하지 않음 |
| 초기 게시 규모 | `{슬롯: 검수 인력(7.3) 결정 후 확정}` | | 규모가 확정되기 전에는 서비스명에 "전체 지원금 매칭"을 쓰지 않는다. "검수 완료 공고 {N}건 기준"으로 표기 |

### 1.2 공식 출처 등급 (Source Tier)

| 등급 | 출처 | 용도 | 판정 근거 사용 가능 여부 |
|---|---|---|---|
| S1 법령 | law.go.kr (국가법령정보센터) | 환수·제재·중복 금지의 법적 근거 | 가능 |
| S2 공고 원문 | 공고 본문, 첨부 공고문(HWP/PDF), 변경공고, 사업 지침 (kosmes.or.kr, semas.or.kr, ols.semas.or.kr, k-startup.go.kr, sbiz24.kr, bizinfo.go.kr) | 자격 요건, 중복 제한, 사후관리 의무 | 가능 |
| S3 통합 목록 | data.go.kr Open API (https://www.data.go.kr/data/15157820/openapi.do), bizinfo.go.kr, gov.kr | 공고 발견(Discovery)과 메타데이터 | 목록·링크 수집용. 자격·중복·환수 판정 근거로는 단독 사용 금지 |

- 같은 공고가 포털(bizinfo.go.kr, sbiz24.kr, gov.kr 등)과 주관기관 사이트에 함께 게시된 경우, 판정 근거는 공고를 낸 주관기관 원문이며 포털 게시본은 발견용이다. 두 문구가 다르면 1.3-1의 R-08을 따른다.
- S3에서 수집한 요약문 필드는 S2 원문과 대조되기 전까지 `verification_status = 'UNVERIFIED'`로 두고 사용자 화면에 판정 결과로 노출하지 않는다.
- 공식 출처 밖의 블로그, 뉴스, 컨설팅사 요약은 근거로 저장하지 않는다.

### 1.3 무추론 규칙 (Rule Set)

| 규칙 ID | 내용 |
|---|---|
| R-01 | 원문에 명시된 문구만 규칙으로 저장한다. 원문 발췌문(`source_quote`)이 없는 규칙은 게시할 수 없다. 발췌문은 내부 검수 저장소에 항상 보존하며, 공개 배포 여부는 `quote_public` 이 별도로 정한다(7.5). |
| R-02 | 원문에 요건이 없으면 `충족`이 아니라 `추가 확인 필요`로 처리한다. "제한이 없다"는 원문에 그렇게 적혀 있을 때만 쓴다. |
| R-03 | 공고별·차수별·회계연도별로 규칙을 분리 저장한다. 다른 공고의 규칙을 같은 사업명이라는 이유로 재사용하지 않는다. |
| R-04 | 변경공고가 있으면 원 공고와 변경공고를 모두 저장하고 `superseded_by` 로 연결한다. 변경공고 대조가 끝나지 않은 공고는 `[공고문 원문 확인 필수]` 를 표시한다. |
| R-05 | 금액·금리·비율·기간·조항 번호는 DB 슬롯에 원문 값과 페이지(또는 항번호)로만 저장한다. 슬롯이 비어 있으면 화면에 "원문 확인 필수"로 표시한다. |
| R-06 | 모든 판정 결과 행에 `source_url`, `source_doc_name`, `source_locator`, `verified_at` 을 출력한다. 하나라도 없으면 그 행은 판정이 아니라 `추가 확인 필요`로 출력한다. 원문 발췌(`source_quote`)는 출처 요건이 아니라 부가 정보이며, 공개 허용(`quote_public = true`)일 때만 화면에 보인다(5.4). |
| R-07 | 접수 마감·예산 소진 여부는 서비스가 확정하지 않는다. 화면에 "접수 상태는 주관기관 공고에서 확인"을 고정 문구로 표시한다. |

### 1.3-1 근거 충돌 시 처리 기준 (R-08)

| 충돌 상황 | 처리 |
|---|---|
| 공고 본문과 첨부 공고문이 다름 | 두 문구를 모두 `source_quote` 로 저장하고 해당 규칙 `requires_interpretation = true` → `NEEDS_CHECK`. 어느 쪽이 우선인지 서비스가 정하지 않음 |
| 원 공고와 변경공고가 다름 | 변경공고가 해당 항목을 명시적으로 변경한 경우에 한해 변경 후 문구를 적용(`superseded_by`). 변경 범위가 불명확하면 `NEEDS_CHECK` |
| 공고 문구와 법령(S1)이 다름 | 두 근거를 병기하고 `NEEDS_CHECK`. 서비스가 법령 해석으로 공고를 무효 처리하지 않음 `[주관기관/지침 최신본 대조 필요]` |
| 협약서 등 사용자 개별 문서가 있음 | 서비스는 협약서를 보지 못하므로 결과 화면에 "개별 협약서가 우선할 수 있음" 고정 표시 |
| 충돌을 해소할 수 있는 담당 | 아래 "기관 문의 해제 조건"을 모두 충족한 `agency_inquiry` 기록이 있을 때만 `requires_interpretation` 을 해제할 수 있음 |

**기관 문의 해제 조건** (모두 충족해야 함)

| 조건 | 기준 |
|---|---|
| 답변 형태 | 공식 서면 답변(공문, 기관 공식 이메일, 기관 사이트의 공식 Q&A·FAQ 게시)만 인정. 전화·구두 안내는 해제 근거로 쓰지 않고 메모로만 보관 |
| 적용 범위 | 답변이 해당 공고명·회계연도·차수를 명시한 경우만 해당 사업에 적용. 다른 차수·유사 사업에 준용하지 않음 |
| 확인자 | 답변 원본을 확인한 검수자(`confirmed_by`)와 승인자가 달라야 함 |
| 유효 기간 | `valid_until`: 답변이 명시한 기간이 있으면 그 기간, 없으면 해당 공고의 접수·사업 종료일. 지나면 `requires_interpretation` 을 자동 복원 |
| 보관 | 답변 원본 파일 또는 URL을 `source_document` 로 저장(`doc_type = INQUIRY_REPLY`) |
| 효력 | 답변이 공고 원문과 다른 경우에도 서비스가 원문을 대체하지 않는다. 두 문구를 병기하고 `NEEDS_CHECK` 유지(R-08 2행 준용) |

### 1.4 면책 고정 문구 (모든 결과 화면 상단)

> 본 결과는 {검증_기준일} 시점에 저장된 공고 원문을 기준으로 입력값을 대조한 것이며, 신청 자격과 선정 여부를 확정하지 않습니다. 최종 판단은 주관기관의 공고문·지침과 변경공고에 따릅니다.

---

## 2. 사용자 입력 스펙 및 조건 필터링 로직

### 2.1 입력 변수

| 변수명 | 타입 | UI | 유효성 검증 | 비고 |
|---|---|---|---|---|
| `biz_type` | enum | 단일 선택 | 필수. {개인사업자(일반), 개인사업자(간이), 법인사업자, 프리랜서(사업자등록 없음)} | 프리랜서는 사업자등록 보유 여부를 추가 질문. 미등록이면 대부분 공고의 자격 판정이 `추가 확인 필요` |
| `ksic_code` | string | 업종 검색 자동완성 | 필수. 한국표준산업분류 세분류 이상 코드 목록에 존재해야 함 | 코드 목록 출처: 통계분류포털 {KSIC 개정차수 슬롯}. 공고별 제외업종은 공고 원문 기준 |
| `annual_revenue` | integer(원) | 숫자 입력 | 필수. 0 이상. 기준 연도 선택 필수 | 공고가 요구하는 매출 산정 기준(직전연도, 직전 사업연도 등)은 공고별 슬롯 |
| `employee_count` | integer | 숫자 입력 | 필수. 0 이상 정수 | 공고별 "상시근로자" 산정 기준이 다르므로 판정은 공고별 슬롯과 비교 |
| `opening_date` | date | 날짜 선택 | 필수. 오늘 이후 불가. 사업자등록증상 개업일 | 업력은 저장하지 않고 공고 기준일에서 계산 |
| `region_sido` | enum | 선택 | 필수. 17개 시·도 | 사업장 소재지 기준. 주민등록지가 아님 |
| `region_sigungu` | enum | 연동 선택 | 필수 | 행정구역 코드 {행정안전부 법정동코드 슬롯} |
| `flags` | multi-select | 체크박스 | 선택 | 아래 2.2 |
| `received_programs` | multi-entry | 검색 선택 | 선택 | 이미 수령 중인 사업. 3장 중복 판독기 입력. 각 항목에 `receipt_date`(수혜 시점), `received_cost_items`(집행 비용 항목, 선택 입력)를 함께 받음. 수혜 금액은 MVP에서 받지 않는다(3.3) |
| `biz_registration_status` | enum | 단일 선택 | 필수. {사업자등록 있음, 없음(예정), 휴업, 폐업} | 사업자등록 유무·상태를 요건으로 하는 공고용 |
| `enterprise_size_basis` | enum | 단일 선택 | 선택. {소상공인, 중소기업, 모름} | 사용자 자가 인지 값일 뿐이며, 소상공인·중소기업 해당 여부 판정은 공고가 요구하는 기준(업종별 상한, 상시근로자·매출 기준)을 원문에서 대조한 규칙으로만 한다 `[공고문 원문 확인 필수]` |
| `diagnosis_date` | date | 자동(오늘) | 수정 불가 | 모든 기준일 계산의 기본값. 공고가 별도 기준일(공고일, 접수일, 신청일, 직전연도 말 등)을 요구하면 규칙의 `reference_date_rule_quote` 에 따르고, 그 기준 해석이 필요하면 `NEEDS_CHECK` |

### 2.2 추가 판별 변수 (`flags`)

| 변수명 | 의미 | 사용처 |
|---|---|---|
| `is_startup_within_period` | 창업 후 기간 요건 판정용 | 공고별 창업기간 슬롯과 비교 |
| `has_export_record` | 수출 실적 보유 | 수출 관련 공고 |
| `has_tech_cert` | 기술인증·벤처·이노비즈 등 보유 | 우대 요건 공고 |
| `is_youth_rep` / `is_female_rep` / `is_disabled_rep` | 대표자 특성 | 해당 요건이 원문에 명시된 공고만 |
| `has_tax_arrears` | 국세·지방세 체납 | 공고 제외 요건 |
| `has_participation_restriction` | 참여제한 이력 | 공고 제외 요건 |
| `is_closed_or_suspended` | 휴·폐업 상태 | 공고 제외 요건 |

- `flags` 의 값은 사용자 자가 입력이며 서비스가 증빙을 검증하지 않는다. 결과 화면에 "자가 입력 기준"을 표기한다.
- **입력 근거 등급 (`input_basis`)**: 2.1·2.2의 모든 입력 변수는 아래 표 중 정확히 하나에 속한다. 표에 없는 변수는 자격 규칙의 `input_field` 로 쓸 수 없다.

| `input_basis` | 해당 변수 | 판정에 쓸 수 있는 범위 |
|---|---|---|
| `STRUCTURED_SELF` | `biz_type`, `ksic_code`, `annual_revenue`, `employee_count`, `opening_date`, `region_*`, `biz_registration_status` | 공고가 증빙 기준을 명시하지 않은 규칙(`needs_document = false`)에서만 `PASS` 와 `FAIL` 모두 가능. 결과 화면에 "자가 입력 기준" 표기. 공고가 증빙 기준(예: 사업자등록증상 값, 4대보험 가입자 수)을 명시한 규칙(`needs_document = true`)은 입력값이 맞든 틀리든 `PASS`/`FAIL` 을 확정하지 않고 `NEEDS_CHECK` 로 출력한다. 입력이 기준과 맞지 않으면 사유에 "자가 입력값이 공고 기준과 다름, 증빙 기준 확인 필요"를 표시한다 |
| `SELF_DECLARED_FLAG` | `flags` 전체 | `PASS` 가능. **`FAIL` 불가**. 제외 요건(체납, 참여제한, 휴폐업)에 해당한다고 입력한 경우에도 `INELIGIBLE` 이 아니라 `NEEDS_CHECK`("제외 요건 해당 가능, 공고문 해당 조항과 증빙 확인 필요")로 출력. 해당하지 않는다고 입력한 경우에도 증빙 확인이 필요한 요건이면 `PASS` 가 아니라 `NEEDS_CHECK` |
| `DOCUMENT_ONLY` | 사업자등록증상 세부 기재 사항, 대표자 개인 이력, 협약 이력처럼 서류로만 확인되는 요건 | **입력 UI를 두지 않는다.** 해당 요건이 원문에 있으면 규칙은 항상 `NEEDS_CHECK` 이며 결과에 "필요 서류 목록"만 표시한다 |
| `REFERENCE_ONLY` | `enterprise_size_basis` | 안내 표시용이며 자격 규칙의 `input_field` 로 쓰지 않는다. 판정은 공고가 요구하는 기준 규칙(상시근로자·매출·업종 등)으로만 한다 |
| `SYSTEM` | `diagnosis_date` | 자동 값. 사용자가 수정할 수 없다 |
| `PROGRAM_HISTORY_SELF` | `received_programs`(`receipt_date`, `received_cost_items`) | 3장 중복 판독 전용 자가 입력. 자격 규칙(2.5)에는 쓰지 않는다. 결과 화면에 "자가 입력 기준" 표기. 항목 미입력 시 해당 규칙은 `unresolved` |

- 사업자·대표자 정보의 보관·전송 범위는 5.3과 6.4에서 정의한다. 기본값은 "서버 저장 안 함, 외부 전송 안 함"이다.

### 2.3 누락·모호 입력 처리

| 상황 | 처리 |
|---|---|
| 필수 변수 누락 | 다음 단계 진행 불가. 누락 필드에 인라인 오류 표시 |
| 선택 변수 누락 | 해당 변수를 쓰는 요건만 `추가 확인 필요` |
| 모순 입력 (예: `opening_date`가 `annual_revenue` 기준 연도보다 이후) | 입력 단계에서 경고 후 수정 요구. 무시하고 진행 시 해당 요건 `추가 확인 필요` |
| 업종 코드 불명 | "모름" 선택 허용. 업종 요건이 있는 공고만 `추가 확인 필요` |

### 2.4 판정 상태 3단계

| 상태 | 코드 | 부여 조건 | 출력 필드 |
|---|---|---|---|
| 충족(적격) | `ELIGIBLE` | 해당 공고의 **필수 규칙 집합(2.5 최소 충족 조건)** 이 모두 원문 기준으로 평가되어 전부 통과. 규칙이 0건이거나 하나라도 슬롯 공란·미검증이면 부여 불가 | 통과한 규칙별 `source_url`, `source_doc_name`, `source_locator`, `verified_at`. `source_quote` 는 `quote_public = true` 인 규칙만 |
| 불충족(부적격) | `INELIGIBLE` | `STRUCTURED_SELF` 입력으로 평가되는 규칙 중 `needs_document = false` 이고 `has_exception_quote = false` 인 규칙이 원문 기준으로 실패해, 그 규칙이 속한 그룹이 2.5 그룹 로직상 `FAIL` 일 때 | 실패 규칙, 입력값, 원문 기준값, 출처 |
| 추가 확인 필요 | `NEEDS_CHECK` | 규칙 0건, 필수 규칙 집합 미충족, 입력 누락, 공고별 상이, 변경공고 미대조, 원문 해석 필요, 슬롯 공란, `SELF_DECLARED_FLAG`/`DOCUMENT_ONLY` 관련 | 확인해야 할 항목 목록, 원문 링크, `[공고문 원문 확인 필수]` |
| 보조 표시 | `has_partial_fail` | `NEEDS_CHECK` 이면서 입력이 규칙과 맞지 않지만 그 규칙 자체에 원문 예외·단서가 있어 확정하지 못한 경우(2.5 `eval_rule`) | "일부 요건 불충족 가능, 예외·단서 확인 필요" 문구와 해당 규칙·예외 원문을 함께 표시 |

### 2.5 판정 평가 순서 (의사코드)

**규칙 구조**: 공고 1건의 자격 규칙은 `rule_group` 으로 묶는다. 같은 그룹 안의 규칙은 `group_logic`(`ALL` 또는 `ANY`)으로 결합하고, 서로 다른 그룹은 항상 AND다. 원문의 "A 또는 B" 는 `ANY` 그룹 하나로 표현한다. 모든 규칙은 "충족해야 하는 조건" 형태로 저장한다(예: 체납 제외 요건은 `has_tax_arrears EQ false`).

**최소 충족 조건**: 아래 두 조건을 모두 만족하는 사업만 `ELIGIBLE`/`INELIGIBLE` 평가 대상이 된다.
1. 자격 규칙이 1건 이상 존재한다.
2. 검수자가 원문 대조 후 `program.eligibility_complete = true` 로 표시했다(원문의 자격 요건 항목을 빠짐없이 옮겼다는 검수 확인).

```
def eval_rule(rule, user):
    if rule.requires_interpretation:                          return NEEDS_CHECK
    v = user.get(rule.input_field)
    if v is None:                                             return NEEDS_CHECK
    if rule.input_basis == 'DOCUMENT_ONLY':                   return NEEDS_CHECK
    if rule.reference_date_rule_ambiguous:                    return NEEDS_CHECK
    ok = compare(v, rule.operator, rule.value, ref_date=rule.reference_date or user.diagnosis_date)
    if rule.input_basis == 'SELF_DECLARED_FLAG':              return PASS if (ok and not rule.needs_document) else NEEDS_CHECK
    if rule.needs_document:                                   return NEEDS_CHECK(note='자가 입력 일치' if ok else '자가 입력값이 공고 기준과 다름, 증빙 기준 확인 필요')   # 증빙 규칙은 FAIL 확정 금지
    if ok:                                                    return PASS
    if rule.has_exception_quote:                              return NEEDS_CHECK(partial_fail=True, rule=rule)   # 실패한 이 규칙 자체에 원문 예외·단서가 있음
    return FAIL

def eval_group(g, user):
    rs = [eval_rule(r, user) for r in g.rules]
    if g.logic == 'ALL':
        if FAIL in rs: return FAIL
        return NEEDS_CHECK if NEEDS_CHECK in rs else PASS
    else:  # ANY
        if PASS in rs: return PASS
        return NEEDS_CHECK if NEEDS_CHECK in rs else FAIL

def eval_program(p, user):
    # 1순위: 데이터 신뢰 조건
    if p.verification_status != 'VERIFIED' or p.has_unreconciled_amendment:
        return NEEDS_CHECK('원문/변경공고 대조 미완료')
    # 2순위: 최소 충족 조건. 규칙 0건이 ELIGIBLE로 새지 않게 함
    if len(p.rule_groups) == 0 or not p.eligibility_complete:
        return NEEDS_CHECK('자격 규칙 미등록 또는 미완성')
    gs = [(g, eval_group(g, user)) for g in p.rule_groups]
    failed = [g for g, r in gs if r == FAIL]
    # 3순위: 확정 실패. 예외·단서는 eval_rule 에서 '실패한 개별 규칙' 단위로 이미 NEEDS_CHECK 로 바뀌었으므로
    #        여기서 FAIL 인 그룹은 예외 없는 규칙 실패로만 구성된다
    if failed:
        return INELIGIBLE(failed, unresolved=[g for g, r in gs if r == NEEDS_CHECK])
    # 4순위: 미확정 항목 존재. 예외·단서로 실패 확정을 보류한 규칙이 있으면 has_partial_fail 표시
    if any(r == NEEDS_CHECK for _, r in gs):
        return NEEDS_CHECK(has_partial_fail=any_partial_fail(gs))
    return ELIGIBLE
```

- 우선순위는 위에서 아래다. `INELIGIBLE` 은 다른 그룹에 `NEEDS_CHECK` 가 남아 있어도 확정 실패 그룹이 있으면 출력하고, 미확정 항목은 `unresolved` 부가 목록으로 함께 보여준다.
- 예외·단서 판단 단위는 **실패한 개별 규칙**이다. 실패한 규칙과 무관한 다른 규칙의 예외는 판정에 영향을 주지 않는다. 예외가 적용되는 조건 원문은 `exception_applies_when_quote` 에 저장하고, 사용자 입력만으로 그 조건 충족 여부를 판단할 수 없으면 `NEEDS_CHECK` 를 유지한다.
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
| 제한 범위 | `FULL_BAN`(전면 불가) / `SAME_ITEM_BAN`(동일 항목 불가) / `REDUCTION`(감액·차감) / `CONDITIONAL`(조건부) | 원문 표현을 그대로 `scope_quote` 에 저장. 범위가 원문에서 특정되지 않으면 `NEEDS_CHECK` |
| 제한 근거 | 문서명, 항목 위치, 원문 발췌, URL | R-06 |
| 예외·단서 | 원문에 적힌 예외 문구 목록 | `exception_check_required = true` 이면 화면에 "예외·단서 조항 확인 필수" 표시 |
| 검증 기준일 | `verified_at` | |

### 3.3 판독 로직

```
def judge_pair(A, B, user):
    if A.verification_status != 'VERIFIED' or B.verification_status != 'VERIFIED' \
       or A.has_unreconciled_amendment or B.has_unreconciled_amendment:
        return NEEDS_CHECK('원문/변경공고 대조 미완료')
    complete = A.duplicate_review_complete and B.duplicate_review_complete
    applicable, unresolved = [], []
    for r in dup_rules.where(program_id_a in (A, B)):                    # 양방향: A·B 양쪽 공고에 기재된 규칙
        other = B if r.program_id_a == A else A
        if r.counterpart_type == 'PROGRAM':
            if r.program_id_b == other: applicable.append(r)
        else:                                                           # AGENCY_CATEGORY / COST_ITEM / FUND_TYPE
            m = program_category_map.get(other, r.counterpart_selector_id)  # 검수자가 MATCH / NO_MATCH 로 명시 평가한 기록(해당 selector 버전 기준)
            if m is None:           unresolved.append(Unresolved(r, '범주 매핑 미평가'))   # 규칙은 있으나 상대 사업과의 해당 여부 모름
            elif m.match == 'MATCH': applicable.append(r)
            # m.match == 'NO_MATCH' 이면 이 규칙은 이 조합에 해당하지 않음
    return judge_rules(applicable, unresolved, user, complete)

def judge_rules(rules, unresolved, user, review_complete):
    confirmed = []                                   # 제한이 확인된 규칙
    for r in rules:
        if r.exception_check_required or r.scope == 'CONDITIONAL' or r.requires_user_facts_missing(user):
            unresolved.append(Unresolved(r, '예외·단서 / 조건부 / 필요 입력 없음'))
        elif r.scope == 'FULL_BAN':
            confirmed.append(Hit(r, 'RESTRICTED'))
        elif r.scope == 'SAME_ITEM_BAN':
            # 비용 항목 미입력이면 판단 불가. 입력했고 대상 항목과 겹칠 때만 제한, 겹치지 않으면 이 규칙은 영향 없음
            if user.received_cost_items is None:                    unresolved.append(Unresolved(r, '비용 항목 미입력'))
            elif overlap(user.received_cost_items, r.item_selector): confirmed.append(Hit(r, 'RESTRICTED_PARTIAL'))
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

- 반환 구조 `Result`: 대표 `status`, 규칙별 근거를 가진 `confirmed` 목록, 규칙별 사유를 가진 `unresolved` 목록. 화면은 대표 상태 아래에 두 목록을 모두 표시한다.
- 확정 제한이 있고 `unresolved` 가 비어 있지 않으면 상태 배지에 "추가 확인 항목 {n}건"을 붙인다. 대표 상태가 `RESTRICTED` 라도 미확정 제한이 별도로 있다는 사실을 숨기지 않는다.

- 판독 상태 집합: `RESTRICTED`, `RESTRICTED_PARTIAL`(일부 항목·감액만 제한), `NEEDS_CHECK`, `NOT_RESTRICTED_BY_RECORDED_RULE`. 3.2 출력 컬럼의 판독 상태는 이 집합을 쓴다.
- `NOT_RESTRICTED_BY_RECORDED_RULE` 은 양쪽 사업의 `duplicate_review_complete = true` 일 때만 출력한다. 화면 문구는 "검수일 {verified_at} 기준 원문에서 이 조합의 제한 규정을 확인하지 못함"이며 "중복 수혜 가능"이라고 쓰지 않는다.
- 양방향 대조: A 공고에 B 제한이 없어도 B 공고에 A 제한이 있을 수 있으므로 두 방향 모두 조회한다.
- **사업 묶음(범주) 매핑 기준**: "유사 사업", "동일 목적", "정책자금 잔액 한도" 는 사업명·기관만으로 판단하지 않는다. 기관 단위 규칙(예: "타 기관 유사 사업 수혜 시 제한")은 원문이 지정한 대상 기관·사업 분류·지원 내용 조건을 `duplicate_selector` 행으로 저장하고(7.1), 검수자가 `program_category_map(program_id, selector_id)` 에 **개별 사업과 selector의 매핑을 명시 등록한 경우에만** 일치로 본다.
  - 매핑 등록 근거는 원문 문구와 매핑 사유 한 줄이며, 서비스가 사업 설명의 유사성으로 자동 매핑하지 않는다.
  - 검수자는 사업 하나를 `duplicate_review_complete = true` 로 표시하기 전에, 시스템에 등록된 모든 범주형 selector(`AGENCY_CATEGORY`, `COST_ITEM`, `FUND_TYPE`)에 대해 그 사업이 `MATCH` 인지 `NO_MATCH` 인지 명시 평가해야 한다. 평가 기록이 없는 selector가 남아 있으면 완료 표시를 할 수 없다(시스템이 차단).
  - 새 범주형 규칙이 등록되면 이미 완료 표시된 모든 사업의 `duplicate_review_complete` 를 자동으로 false 로 되돌리고 재평가 대상으로 올린다.
  - 판독 시 `program_category_map` 에 기록이 없으면 그 규칙은 `unresolved`(사유: "범주 매핑 미평가")로 남고, 이 경우 `NOT_RESTRICTED_BY_RECORDED_RULE` 은 출력하지 않는다. 규칙 미등록(조회된 규칙 0건)과 범주 매핑 누락은 서로 다른 사유로 표시한다.
- **수혜 금액(`received_amount`)은 MVP에서 입력받지 않는다.** 원문이 금액·한도 기준으로 제한을 정하는 규칙(예: 잔액 한도)은 `scope = CONDITIONAL` 로 저장해 항상 `unresolved`(사유: "금액 기준 규칙, MVP에서는 원문 확인") 로 처리한다. 금액 입력을 도입하려면 입력 위치, 단위, 기간 기준, 개인정보 취급을 먼저 정의한다.
- **추가 입력 요구**: `NEEDS_CHECK` 사유가 사용자 입력 부족(`receipt_date`, `received_cost_items`)이면 사업 쌍 카드에 해당 입력란을 바로 띄우고, 입력 후 재판독한다. 입력해도 원문 해석이 필요하면 `NEEDS_CHECK` 를 유지한다.

### 3.3-1 판독 상태 표시명 (모든 화면 공통)

상태 코드는 구현용이고, 사용자에게는 아래 표시명만 쓴다. 결과 요약, 상세, 인쇄·내보내기·공유 화면(도입하는 경우), 건수 집계 라벨, 접근성용 `aria-label` 에 같은 표를 적용한다.

| 코드 | 표시명 | 보조 문구 | 금지 표현 |
|---|---|---|---|
| `RESTRICTED` | 중복 제한 확인됨 | 근거 원문 링크 | |
| `RESTRICTED_PARTIAL` | 일부 항목 제한 확인됨 | 제한 범위(동일 항목·감액) 원문 표시 | "중복 가능", "일부 가능" |
| `NEEDS_CHECK` | 원문 확인 필요 | 확인할 항목 목록 | |
| `NOT_RESTRICTED_BY_RECORDED_RULE` | 원문상 제한 규정 미확인 (검수일 {verified_at}) | "중복 수혜 가능을 뜻하지 않습니다. 양쪽 공고와 변경공고를 직접 확인하세요" | "중복 가능", "문제 없음", "허용", "가능", 초록색 체크·성공 아이콘 |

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
| `requires_user_facts` | array(enum: `receipt_date`,`received_cost_items`) | N | 판독에 필요한 추가 입력(금액은 MVP 제외) |
| `applies_when_quote` | text | N | 규칙 적용 조건 원문(예: 특정 기간 내 수혜 시) |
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
| 「보조금 관리에 관한 법률」 | law.go.kr. 교부결정 취소, 반환, 제재부가금, 참여제한 관련 조항 `[조항 번호는 law.go.kr 현행본에서 확인하여 슬롯에 기입]` | 4.4 `legal_basis_doc` / `legal_basis_locator` |
| 「중소기업기본법」, 「소상공인 보호 및 지원에 관한 법률」, 「중소기업진흥에 관한 법률」 | law.go.kr. 정책자금 지원 취소·회수·제한 관련 조항 `[조항 번호 슬롯]` | 정책자금 사후관리 |
| 개별 공고·협약서·사업 지침 | S2 출처 | 의무 내용, 기간, 제재 비율 `[공고문 원문 확인 필수]` |

- 법령 조항과 공고 문구가 다르면 공고 문구를 우선 표시하지 않고 두 근거를 병기하며 `[주관기관/지침 최신본 대조 필요]` 를 붙인다.
- 특정 수치(비율·기간·가산금 이율)는 슬롯이며 이 기획서에서 확정하지 않는다.

### 4.2 입력과 진단 흐름

1. 사용자가 이미 받았거나 받을 사업을 선택 (사업 단위, 차수 단위).
2. 사업별로 저장된 `post_management_duties` (사후관리 의무) 를 체크리스트로 표시.
3. 사용자가 각 의무에 대해 `이행 중` / `불확실` / `이행 불가·위반 우려` 중 선택.
4. `불확실`·`위반 우려` 항목에 대해 리스크 시나리오 카드 출력.

서비스는 위반 여부를 확정하지 않는다. 출력은 "원문상 이 행위는 반환·제재 사유로 기재되어 있음"까지다. 사용자의 의무 상태 선택은 위험을 발견하기 위한 참고 입력이며, 위반 판정이 아니다.

**유형 분류 기준 (`risk_type`)**: 검수자는 원문의 의무 문구를 아래 순서로 분류한다. 어느 유형에도 맞지 않으면 `RK-OTHER` 로 저장하고, 카드에는 원문 문구와 출처만 표시한다(서비스가 유형을 억지로 맞추지 않는다).

| 유형 | 분류 기준 |
|---|---|
| RK-1 | 비용 집행·정산·증빙에 관한 의무 |
| RK-2 | 사업 내용·용도·자산 사용 및 변경 승인에 관한 의무 |
| RK-3 | 일정 기간 유지해야 하는 고용·매출·성과·업력 요건 |
| RK-4 | 협약 존속, 사업 계속, 신고·승인이 필요한 지위 변동 |
| RK-OTHER | 위에 해당하지 않는 의무 |

**카드 필수 표시 항목**: 확인 기준 시점(`duty_period_quote`), 적용 문서(`source_doc_name`, `source_locator`), 신고·승인 필요 여부(`report_or_approval_required`, 원문 기준), 담당 기관 확인 경로(`contact_path`: 주관기관 문의 창구명과 공식 URL. 서비스는 전화번호·담당자를 임의로 적지 않는다).

### 4.3 리스크 유형별 분기

| ID | 리스크 유형 | 발생 조건 (사용자 입력 기준) | 제재 항목 (원문에서 채울 슬롯) | 사전 예방 체크리스트 (공고 원문 항목과 연결) |
|---|---|---|---|---|
| RK-1 | 정산·증빙 누락 및 불인정 비용 | 정산 증빙 미제출 / 증빙 서류 형식 불일치 / 지정 계좌·카드 외 사용 / 불인정 비용 항목 집행 | `{반환 대상 범위}`, `{반환금 산정 방식}`, `{제재부가금 해당 여부}`, `{가산금 해당 여부}`, `{참여제한 기간}` | ① 비용 항목별 인정·불인정 목록 확인 ② 증빙 서류 목록과 제출 기한 확인 ③ 지정 결제수단 요건 확인 ④ 정산 시스템 입력 기한 확인 |
| RK-2 | 사업계획 미이행·목적 외 사용 | 협약 사업계획과 다른 용도로 집행 / 변경 승인 없이 사업 내용·예산 변경 / 지원 대상 자산 임의 처분 | `{교부결정·협약 취소 여부}`, `{반환 범위}`, `{제재부가금}`, `{참여제한}` | ① 변경 승인이 필요한 변경 유형 확인 ② 취득 자산의 처분 제한 기간 확인 ③ 사용 용도 제한 조항 확인 |
| RK-3 | 고용·매출·업력 유지 요건 미충족 | 협약 기간 또는 사후관리 기간 중 상시근로자 수 감소 / 목표 매출·성과 미달 / 요건상 업력 지위 상실 | `{요건 미충족 시 조치}`, `{환수 범위}`, `{이후 지원 제한}` | ① 유지 의무 기간의 시작·종료 시점 확인 ② 유지 요건 산정 기준(상시근로자 정의, 산정 시점) 확인 ③ 성과 보고 제출 기한 확인 |
| RK-4 | 협약 해약·폐업·휴업·지위 변동 | 사업 중도 포기 / 폐업·휴업 / 양도·합병·대표자 변경 / 소재지 이전 / 업종 변경 | `{협약 해약 시 반환 범위}`, `{정책자금 기한 이익 상실 여부}`, `{참여제한}` | ① 변경 시 사전 신고·승인 필요 여부 확인 ② 중도 해지 절차와 정산 방식 확인 ③ 융자의 경우 기한 전 상환·이자 조항 확인 |

### 4.4 스키마 (사후관리 의무·제재)

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `duty_id` | uuid | Y | |
| `program_id` | fk | Y | |
| `risk_type` | enum(`RK-1`..`RK-4`,`RK-OTHER`) | Y | 4.2 분류 기준 |
| `duty_text_quote` | text | Y | 원문 의무 문구 |
| `duty_period_quote` | text | N | 유지 기간 문구 (값은 파싱하지 않고 원문 보존) |
| `sanction_status` | enum(`STATED`,`NOT_STATED_IN_DOC`,`SEE_OTHER_DOC`,`NOT_CHECKED`) | Y | `STATED`: 이 문서에 제재 문구 있음 / `NOT_STATED_IN_DOC`: 검수자가 문서 전체를 확인했으나 이 의무에 대한 제재 문구가 없음 / `SEE_OTHER_DOC`: 원문이 다른 문서(협약서, 지침, 법령)를 참조함 / `NOT_CHECKED`: 미확인 |
| `sanction_ref_quote` | text | N | `SEE_OTHER_DOC` 일 때 참조 문구 원문 |
| `sanction_quote` | text | 조건부 | `STATED` 일 때 필수. 원문 제재 문구 |
| `sanction_types` | array(enum: `REFUND`,`SURCHARGE`,`ADDITIONAL_CHARGE`,`PARTICIPATION_BAN`,`AGREEMENT_TERMINATION`,`ACCELERATION`) | 조건부 | `STATED` 일 때 필수. 원문에 있는 항목만 |
| `sanction_condition_quote` | text | 조건부 | `STATED` 일 때 필수. 제재가 적용되는 조건 원문 |
| `sanction_discretion` | enum(`MANDATORY`,`DISCRETIONARY`,`UNSPECIFIED`) | 조건부 | `STATED` 일 때 필수. 원문이 "하여야 한다/할 수 있다" 중 무엇인지. 판단이 어려우면 `UNSPECIFIED` |
| `sanction_scope_quote` | text | N | 대상 범위(전액·일부 등) 원문. 서비스가 계산하지 않음 |
| `sanction_calc_basis_quote` | text | N | 계산 근거 원문(비율·이율은 값 파싱 없이 원문 보존) |
| `report_or_approval_required` | enum(`REPORT`,`APPROVAL`,`NONE`,`UNSPECIFIED`) | Y | |
| `contact_path` | json | N | 기관 확인 경로(창구명, 공식 URL) |
| `legal_basis_doc` / `legal_basis_locator` | string | N | 법령명, 조항 `[슬롯]` |
| `source_url`, `source_doc_name`, `source_locator`, `verified_at`, `verified_by`, `amendment_reconciled` | — | Y | 3.4와 동일 |

### 4.5 결과 화면 고정 규칙

- 제재 수치가 슬롯 공란이면 "반환 범위·비율은 공고문/협약서 원문 확인 필수"로 표시한다.
- `sanction_status` 별 카드 문구: `STATED` 는 원문 제재 문구를 표시한다. `NOT_STATED_IN_DOC` 는 "이 문서에서는 이 의무의 제재 문구를 찾지 못했습니다. 협약서·지침·관련 법령에 별도 규정이 있을 수 있습니다"를 표시하고 "제재 없음"이라고 쓰지 않는다. `SEE_OTHER_DOC` 는 참조 문구와 확인할 문서명을 표시한다. `NOT_CHECKED` 는 게시 차단 사유다. 사업에 `sanction_status = NOT_CHECKED` 인 의무가 하나라도 있으면 그 사업은 `PUBLISHED` 로 바꿀 수 없다(7.2 4단계 게시 조건). 예외 게시는 허용하지 않는다. 게시 후 검수 과정에서 새로 `NOT_CHECKED` 가 생기면(예: 변경공고로 의무 추가) 7.2 5단계와 같이 해당 사업을 즉시 `NEEDS_CHECK` 로 강등한다.
- "~할 수 있습니다" 같은 가능성 문구는 원문이 그렇게 적은 경우에만 사용한다.
- 위험 점수(%)·등급 점수화는 하지 않는다. 근거 없는 수치가 되기 때문이다.
- 체크리스트 완료율(%)도 표시하지 않는다. 사업마다 의무 항목 수와 중요도가 달라 완료율이 사업 간 비교나 안전 보장으로 오해될 수 있다. 대신 "확인 필요 {n}건 / 이행 중 {m}건 / 전체 {t}건" 처럼 사업 단위 건수만 표시하고, 항목 간 가중치를 두지 않는다.
- 이 결과는 위반 판정이 아니라는 문구를 카드 상단에 고정한다.

---

## 5. 화면 흐름(IA / User Flow) 및 PV·광고 배치

### 5.1 IA

| 단계 | 화면 | 핵심 요소 | 이탈 방지 규칙 |
|---|---|---|---|
| S0 | 랜딩 | 서비스 설명, 기준일 표시, 면책 문구, "진단 시작" 버튼 | 광고는 하단 영역만 |
| S1 | 사업자 정보 입력 (1/3) | `biz_type`, `ksic_code`, `opening_date` | 광고 없음 |
| S2 | 규모·소재지 입력 (2/3) | `annual_revenue`, `employee_count`, `region_*` | 광고 없음 |
| S3 | 추가 조건·수령 이력 (3/3) | `flags`, `received_programs` | 광고 없음 |
| S4 | 검증·로딩 | 규칙 평가 중 표시, 기준일·출처 목록 | 전면 광고 금지. 로딩 중 광고 노출 금지 |
| S5 | 결과 요약 | 상태별 건수(`ELIGIBLE`, `NEEDS_CHECK`, `INELIGIBLE`), 중복 제한 경고 건수, 리스크 체크 건수 | 요약 카드와 광고 사이 최소 간격 확보 |
| S6-a | 매칭 목록 | 사업별 행: 상태, 사유, 출처 링크, 기준일, 주관기관 공고 바로가기 | 목록 행과 같은 모양의 광고 금지 |
| S6-b | 중복 불가 조합 | 3.2 출력 포맷 | |
| S6-c | 환수 리스크 | 4.3 카드, 체크리스트 | |
| S7 | 출처·기준일 페이지 | 모든 사용 출처, 마지막 검수일 | |
| S8 | 외부 연계 | 6장 제휴 영역 | 결과 상세 하단 별도 구획 |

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
| 정렬 | 상태(`ELIGIBLE` → `NEEDS_CHECK` → `INELIGIBLE`) → 원문상 접수 종료일 임박순 → 사업명. 광고·제휴 여부가 정렬에 영향 없음 |
| 마감 처리 | 접수 종료일(원문)이 `diagnosis_date` 이전이면 `만료 가능` 배지와 "접수 상태는 주관기관 공고에서 확인". 마감 확정·예산 소진은 서비스가 판단하지 않음(R-07). 종료일이 원문에 없거나 해석이 필요하면 배지 없이 `[공고문 원문 확인 필수]` |
| 필터 | 상태, 사업 유형(`SUBSIDY`/`LOAN`), 주관기관, 접수 종료일 구간. 검색은 사업명·기관명 텍스트 한정 |
| 기준일 표시 | 결과 상단에 "규칙 검수 기준일 {verified_at 중 가장 오래된 값}" 과 사업별 `verified_at`. 사업별 기준일이 오래되었는지 판단하는 일수는 `{슬롯: 7.3 결정}` |
| 오류 신고 | 모든 판정 행에 "원문과 다릅니다" 신고 버튼. 신고 후 처리는 7.6 |

---

## 6. 수익화 연계 설계

### 6.1 연계 영역과 노출 트리거

| 영역 | 노출 위치 | 트리거 조건 (결과 데이터 기준) | 연결 대상 |
|---|---|---|---|
| 세무사 제휴(CPA) | S6-c 하단 | RK-1 항목 중 사용자가 `불확실` 또는 `위반 우려` 선택 1건 이상 | 세무 상담 제휴 |
| 노무사 제휴(CPA) | S6-c 하단 | RK-3 항목 중 고용 유지 관련 `불확실` 또는 `위반 우려` 선택 | 노무 상담 제휴 |
| 정책자금 컨설팅 제휴(CPA) | S6-a 하단 | `ELIGIBLE` 또는 `NEEDS_CHECK` 정책자금 사업 1건 이상 | 컨설팅 제휴 |
| 기업대출 비교 | S5·S6-a 하단 | `ELIGIBLE` 정책자금이 0건이고 사용자가 "대출 비교 보기" 클릭한 경우에만 | 대출 비교 제휴 |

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
| 알선·브로커 오인 | 서비스는 상담 소개 링크만 제공. 정책자금 신청 대행·알선 대가를 수취하는 구조는 `[법률 자문 필수]`. 불법 브로커 행위로 오인되지 않도록 계약 형태 법무 검토 후 도입 |
| 세무·노무·법률 대리 한계 | 서비스는 세무·노무·법률 자문을 하지 않는다. 결과 화면에 고정 표시 |
| 대출 중개 | 금융 상품 비교·중개는 관련 법령 등록·신고 요건 `[금융 관련 법령 검토 필수]` 확인 전까지 외부 링크 이동만 허용 |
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

#### `program`

| 필드 | 타입 | 설명 |
|---|---|---|
| `program_id` | uuid | |
| `program_name` | string | 공고 원문 표기 그대로 |
| `agency` | string | 주관기관 |
| `fiscal_year`, `round` | string | |
| `program_kind` | enum(`SUBSIDY`,`LOAN`,`VOUCHER`,`OTHER`) | 원문 기준 |
| `application_period_quote` | text | 접수 기간 원문 |
| `status` | enum(`DRAFT`,`PUBLISHED`,`EXPIRED`,`WITHDRAWN`) | |
| `verification_status` | enum(`UNVERIFIED`,`VERIFIED`) | |
| `has_unreconciled_amendment` | bool | |
| `superseded_by` | fk | |
| `primary_doc_id` | fk → source_document | |
| `eligibility_complete` | bool | 검수자가 자격 요건 항목을 빠짐없이 옮겼다고 확인(2.5 최소 충족 조건) |
| `duplicate_review_complete` | bool | 중복 제한 항목을 빠짐없이 옮겼다고 확인(3.3) |
| `duty_review_complete` | bool | 사후관리 의무·제재 항목을 빠짐없이 옮겼다고 확인(4장). false 이면 4장 카드 상단에 "사후관리 항목 일부만 수록" 표시 |
| `link_status` / `link_checked_at` | enum(`OK`,`BROKEN`,`FILE_REPLACED`) / datetime | 원문 링크·첨부 상태(7.6) |
| `ruleset_version` | string | 이 사업의 게시 규칙 묶음 버전. 결과 화면에 표시 |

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
| `source_doc_id`, `source_locator`, `verified_at`, `verified_by` | — | R-06 |
| `is_current` | bool | `selector_key` 당 true 인 행은 하나 |

- selector가 새 버전이 되면 `duplicate_rule.counterpart_selector_id` 를 새 행으로 옮기고, 이전 버전에 대한 `program_category_map` 평가는 무효로 보아 모든 사업을 재평가 대상으로 올린다(3.3).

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
| `rule_id` | fk | 해석을 해제하려는 규칙 |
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
| `input_field` | enum | 2.1·2.2 변수명 |
| `operator` | enum | 2.5 |
| `value` | json | 원문 값 |
| `value_unit` | string | |
| `reference_date_rule_quote` | text | 매출·업력 산정 기준 원문 |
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

#### 공통 공개 제어 필드

`eligibility_rule`, `duplicate_rule`, `post_management_duty` 모두 `quote_public`(bool, 기본 false)을 가진다. 원문 발췌 저장(R-01)과 공개 배포(7.5)는 별개이며, false 여도 내부 검수에서는 `source_quote` 를 보존한다.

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
| 2 규칙 초안 | 원문에서 자격·중복·사후관리 문구 추출 후 규칙 레코드 초안 작성. 자동 추출은 초안일 뿐이다 | 데이터 담당 | 규칙(`UNVERIFIED`) | 각 규칙에 `source_quote` 존재 |
| 3 원문 대조 검수 | 검수자가 첨부 공고문·변경공고·법령 원문과 규칙을 1건씩 대조. 변경공고 유무 확인 | 검수자 (작성자와 다른 사람) | `VERIFIED`, `amendment_reconciled=true`, 해당 시 `eligibility_complete` / `duplicate_review_complete` / `duty_review_complete` 표시 | 모든 필수 필드 충족, 작성자≠승인자(`review_log.APPROVE`, 승인 대상 버전 명시) |
| 4 게시 | `status=PUBLISHED` | 운영자 | 서비스 노출 | 3단계 통과 **그리고** 게시 게이트 충족: ① `sanction_status = NOT_CHECKED` 의무 0건 ② 자격 규칙·중복 규칙·사후관리 의무의 `source_quote`/`source_url`/`source_locator`/`verified_at` 공란 0건 ③ 부록 A 자동 테스트 전부 통과(7.5) ④ `author != approver` |
| 5 변경 감지 | 게시된 공고의 `content_hash` 변경 또는 변경공고 등록 시 `has_unreconciled_amendment=true` 설정, 해당 사업 판정을 즉시 `NEEDS_CHECK` 로 강등. 강등은 `manifest.json` 의 `demoted_program_ids` 에 즉시 반영해 배포한다(7.5) | 배치 | 알림 | 자동 |
| 6 재검수 | 3단계 반복 후 `amendment_reconciled=true` | 검수자 | | |
| 7 만료 | 원문의 접수 종료·예산 소진 공지 확인 시 `EXPIRED` | 운영자 | 목록 하단 이동·만료 표시 | 원문 확인 |
| 8 법령 개정 | law.go.kr 개정 감지 시 해당 `legal_basis` 규칙 전체 재검수 | 검수자 | | |

### 7.3 운영 기준과 검수 인력

| 항목 | 값 |
|---|---|
| 검수 역할 | 작성자(원문→규칙 입력), 승인자(원문 재대조 후 승인), 운영자(게시·만료·정정) |
| 승인 분리 규칙 | ① 한 규칙·사업 버전에 대해 `author` 와 `approver` 는 같은 계정일 수 없다. 시스템이 `APPROVE` 저장 시 `author == approver` 를 거부한다. ② 운영자 역할은 작성자나 승인자가 겸할 수 있으나, 겸하는 경우에도 ①을 우회할 수 없고 자신이 작성한 버전의 게시 승인은 할 수 없다. ③ 기관 문의 기록(`agency_inquiry`)은 `confirmed_by` ≠ `approved_by`. ④ MVP 최소 인원은 2인(A 작성·B 승인, 다음 건은 교차). 1인 운영 시에는 게시를 하지 않는다 |
| 검수 처리량 | `{슬롯: 사업 1건당 검수 소요 시간 측정 후 확정}`. 측정 전에는 초기 게시 규모(1.1-1)를 확정하지 않는다 |
| 파일럿 측정 항목 | 사업 N건을 파일럿 검수하면서 역할별(작성·승인·문의 대응·정정) 소요 시간, 사업당 규칙 수, 원문 변경 발생률, 재검수 반려율, 1인이 하루에 소화한 건수를 `pilot_metrics` 로 기록하고, 이 값으로 처리량·수집 주기·초기 게시 규모를 정한다 `{슬롯: 파일럿 건수}` |
| 검수 우선순위 | ① 접수 중이거나 곧 접수 예정인 공고 ② 이용자 입력이 많은 업종 대상 공고 ③ 그 외 |
| 신규 공고 수집 주기 | `{슬롯: 운영 중 결정}` |
| 변경 감지 후 재검수 목표 시간 | `{슬롯}` |
| 법령 개정 확인 주기 | `{슬롯}` |
| 검수 지연 중 노출 | 변경 감지 시 해당 사업은 즉시 `NEEDS_CHECK`(2.5 1순위)로 강등되고 "원문 변경 확인 중" 표시. 재검수 완료 전까지 `ELIGIBLE`/`INELIGIBLE`/`RESTRICTED` 를 출력하지 않는다 |
| 변경 감지 실패 대응 | 게시된 사업의 `link_checked_at` 이 `{슬롯: 일수}` 를 넘기면 "원문 확인 후 {일수} 경과" 표시. 정기 링크·해시 점검 배치가 실패하면 운영자에게 알리고, 실패 지속 시 해당 사업을 `NEEDS_CHECK` 로 강등 |
| 서비스 노출 검증 기준일 표시 위치 | 모든 결과 화면 상단 + S7 |
| 출시 가능 판단 | 7.3 슬롯(검수 처리량, 수집 주기, 재검수 목표 시간), 7.5의 긴급 강등 최대 전파 시간이 모두 채워지고 1.1-1 초기 게시 규모가 확정되기 전에는 공개 출시하지 않는다 |

### 7.4 품질 지표

- 게시된 규칙 중 `source_quote` 공란 비율 = 0 (게시 차단).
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
| 원문 확보 | 첨부(HWP/PDF)는 원본을 그대로 보관하고 `content_hash` 계산. 텍스트 추출은 검수자 보조용 | HWP 추출 도구 선정과 추출 오류율. 추출 텍스트는 규칙 근거가 아니라 검수 초안이며, 근거는 원본 문서의 위치(`source_locator`) |
| 규칙 초안 | 자동 추출 결과는 `UNVERIFIED` 초안. 게시는 검수 승인 후에만 | 자동 추출 사용 범위 |
| 수집·점검 배치 | 장시간 실행이 필요한 수집·파싱·링크 점검은 Vercel 서버리스 함수 제한(실행 시간, 파일 시스템) 안에서 처리 가능한지 확인한다. 불가하면 별도 실행 환경(예: GitHub Actions 스케줄)에서 수행하고 결과만 저장소/스토리지에 반영 | Vercel 플랜별 함수 실행 제한과 Cron 사용 가능 범위 `[Vercel 문서 최신본 확인 필요]` |
| 원문 보관 | 원본 파일은 저장소 소스가 아니라 객체 스토리지에 보관(용량·저작권 이용 조건 확인). 저장소에는 해시·메타데이터만 | 저작권·이용 조건 `[약관 확인 필요]` |
| 규칙 배포 | 검수 승인된 규칙을 `ruleset_version` 이 붙은 정적 JSON으로 생성해 GitHub에 커밋하고 Vercel이 배포. 브라우저가 이 JSON으로 판정(5.3) | 규칙 JSON 크기, 공개 범위(아래) |
| 공개 데이터 범위 | 공개 JSON에는 판정에 필요한 규칙 필드, `source_url`, `source_doc_name`, `source_locator`, `verified_at` 를 넣는다. `source_quote`·`exception_quote` 같은 원문 발췌는 검수자가 이용 조건을 확인해 `quote_public = true` 로 표시한 규칙만 포함한다(기본 false). false 인 규칙은 화면에 원문 위치와 링크만 보이고 발췌문은 보이지 않는다 `[이용 조건·저작권 확인 필요]`. 검수자 이름, 내부 메모, 기관 문의 요지, 미게시 초안은 공개 JSON에 넣지 않는다 | 발췌 공개 허용 기준 |
| 캐시·갱신 | `rules.<ruleset_version>.json` 은 파일명에 버전을 포함해 장기 캐시를 허용한다. `manifest.json` 은 CDN·브라우저 캐시에 남지 않도록 `Cache-Control: no-cache`(매번 재검증) 로 내려주고 클라이언트는 `fetch(..., { cache: 'no-store' })` 로 요청한다. 이 manifest가 최신 버전, `min_supported_version`, 정정·강등 대상 사업 목록(`demoted_program_ids`)을 가리킨다. 브라우저는 결과 화면을 열 때마다 manifest를 확인하고, 로드한 버전이 `min_supported_version` 보다 낮으면 판정을 표시하지 않고 새로고침을 요구한다. 판정 중 새 버전이 확인되면 "규칙이 갱신되었습니다, 다시 판정합니다" 배너와 함께 재평가한다. `demoted_program_ids` 에 있는 사업은 로드한 규칙이 구버전이어도 `NEEDS_CHECK` 로 강등 표시한다 | 긴급 강등 전파 기준(아래) |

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
| 즉시 조치 | 해당 규칙 `UNVERIFIED` 전환, 해당 사업 판정은 `NEEDS_CHECK` 로 강등하고 `manifest.json` 의 `demoted_program_ids` 에 추가해 배포한다. 사용자에게 적용되는 시점은 7.5의 긴급 강등 전파 기준을 따른다 |
| 검수 | 7.2의 3단계 재대조. 결과가 정정이면 새 `rule_version` 생성, 이전 버전과 `diff` 를 `review_log`(`CORRECTION`)에 남김 |
| 이미 결과를 본 사용자 | 서버에 사용자 입력이 없어 개별 통지는 불가. 대신 정정 공지 페이지(S7)에 정정일, 사업명, 정정 전·후 요지, 영향받는 판정 유형을 게시하고, 결과 화면에서 정정된 사업에 "정정됨 {정정일}" 배지를 표시 |
| 영향 범위 추적 | 개인 단위 추적은 하지 않는다. 정정 기록의 `affected_period`(잘못된 버전이 게시된 기간)와 `ruleset_version` 으로 영향 구간을 기록 |
| 원문 링크 끊김·첨부 교체 | `link_status` 가 `BROKEN` 또는 `FILE_REPLACED` 이면 7.2의 5단계(변경 감지)와 동일하게 강등. 대체 원문 URL이 확인되면 검수자가 재등록 |

---

## 8. 구현 전 열린 항목 (확인 필요)

| # | 항목 | 확인 대상 |
|---|---|---|
| 1 | data.go.kr Open API(15157820) 응답 필드 중 자격 요건·마감 필드 제공 범위, 호출 한도, 이용 약관 | 공공데이터포털 API 명세 |
| 2 | 사업자 정보 및 업종 코드 검증용 공공 API 사용 여부 | 공공데이터포털 |
| 3 | 주요 사업별 중복 제한 문구 위치와 변경공고 이력 | 각 주관기관 공고 원문 |
| 4 | 환수·제재부가금·참여제한 관련 법령 조항 번호와 현행 수치 | law.go.kr 현행본 |
| 5 | 제휴(CPA) 계약 형태의 법적 검토 | 법무 |
| 6 | 사용자 입력 저장 여부와 개인정보 처리 방침 | 법무·개인정보 보호 |
| 7 | 규칙 JSON 크기, 원문 발췌(`quote_public`)의 공개 허용 기준, manifest 폴링 간격과 긴급 강등 최대 전파 시간(7.5) | 이용 조건·저작권 확인, 스테이징 측정 |
| 8 | Vercel 함수·Cron 제한과 수집 배치 실행 위치(7.5) | Vercel 문서 최신본 |
| 9 | 검수 처리량 측정, 초기 게시 규모(1.1-1) 확정 | 파일럿 검수 |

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
| T21 | 7.5 | 사업이 `demoted_program_ids` 에 있고 로드한 규칙은 구버전 | 해당 사업 `NEEDS_CHECK` 강등 표시 |
| T22 | 7.2 | 사업에 `sanction_status = NOT_CHECKED` 의무가 1건 있음 | `PUBLISHED` 전환 거부 |
| T23 | 5.4 | `quote_public = false` 규칙의 판정 근거 보기 | 발췌 칸 없음, 문서명·위치·링크·검수일 표시. 규칙 요약은 필드 렌더링 |
| T24 | 3.3 | 범주 selector가 새 버전이 됨 | 이전 버전 `program_category_map` 평가는 무효, 해당 사업 `duplicate_review_complete` false |
| T25 | 3.3 | 금액 기준 중복 제한 규칙(`CONDITIONAL`) | 항상 `unresolved`("금액 기준 규칙, MVP에서는 원문 확인") |
| T26 | 2.2 | `REFERENCE_ONLY`(`enterprise_size_basis`) 변수를 `input_field` 로 하는 규칙 저장 시도 | 저장 거부 |
