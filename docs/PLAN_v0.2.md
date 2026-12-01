# 숨은 정부지원금·정책자금 매칭 및 반납 리스크 진단기 — 세부 기획서

- 문서 버전: v0.2 (PLAN_REVIEW.md 및 자체 점검 반영)
- 작성 기준일: 2026-12-01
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
| R-01 | 원문에 명시된 문구만 규칙으로 저장한다. 원문 발췌문(`source_quote`)이 없는 규칙은 게시할 수 없다. |
| R-02 | 원문에 요건이 없으면 `충족`이 아니라 `추가 확인 필요`로 처리한다. "제한이 없다"는 원문에 그렇게 적혀 있을 때만 쓴다. |
| R-03 | 공고별·차수별·회계연도별로 규칙을 분리 저장한다. 다른 공고의 규칙을 같은 사업명이라는 이유로 재사용하지 않는다. |
| R-04 | 변경공고가 있으면 원 공고와 변경공고를 모두 저장하고 `superseded_by` 로 연결한다. 변경공고 대조가 끝나지 않은 공고는 `[공고문 원문 확인 필수]` 를 표시한다. |
| R-05 | 금액·금리·비율·기간·조항 번호는 DB 슬롯에 원문 값과 페이지(또는 항번호)로만 저장한다. 슬롯이 비어 있으면 화면에 "원문 확인 필수"로 표시한다. |
| R-06 | 모든 판정 결과 행에 `source_url`, `source_doc_name`, `verified_at` 을 출력한다. 하나라도 없으면 그 행은 판정이 아니라 `추가 확인 필요`로 출력한다. |
| R-07 | 접수 마감·예산 소진 여부는 서비스가 확정하지 않는다. 화면에 "접수 상태는 주관기관 공고에서 확인"을 고정 문구로 표시한다. |

### 1.3-1 근거 충돌 시 처리 기준 (R-08)

| 충돌 상황 | 처리 |
|---|---|
| 공고 본문과 첨부 공고문이 다름 | 두 문구를 모두 `source_quote` 로 저장하고 해당 규칙 `requires_interpretation = true` → `NEEDS_CHECK`. 어느 쪽이 우선인지 서비스가 정하지 않음 |
| 원 공고와 변경공고가 다름 | 변경공고가 해당 항목을 명시적으로 변경한 경우에 한해 변경 후 문구를 적용(`superseded_by`). 변경 범위가 불명확하면 `NEEDS_CHECK` |
| 공고 문구와 법령(S1)이 다름 | 두 근거를 병기하고 `NEEDS_CHECK`. 서비스가 법령 해석으로 공고를 무효 처리하지 않음 `[주관기관/지침 최신본 대조 필요]` |
| 협약서 등 사용자 개별 문서가 있음 | 서비스는 협약서를 보지 못하므로 결과 화면에 "개별 협약서가 우선할 수 있음" 고정 표시 |
| 충돌을 해소할 수 있는 담당 | 검수자가 주관기관 문의 결과(문의일, 답변 요지)를 `review_log` 에 첨부한 경우에만 `requires_interpretation` 을 해제할 수 있음 |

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
| `received_programs` | multi-entry | 검색 선택 | 선택 | 이미 수령 중인 사업. 3장 중복 판독기 입력. 각 항목에 `receipt_date`(수혜 시점), `received_cost_items`(집행 비용 항목, 선택 입력)를 함께 받음 |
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
- **입력 근거 등급 (`input_basis`)**: 모든 입력 변수는 아래 중 하나를 가진다.

| `input_basis` | 해당 변수 | 판정에 쓸 수 있는 범위 |
|---|---|---|
| `STRUCTURED_SELF` | `biz_type`, `ksic_code`, `annual_revenue`, `employee_count`, `opening_date`, `region_*` | `PASS` 와 `FAIL` 모두 가능. 단 결과 화면에 "자가 입력 기준" 표기. 공고가 증빙 기준(예: 사업자등록증상 값, 4대보험 가입자 수)을 명시하면 `NEEDS_CHECK` 로 한 단계 낮춰 증빙 확인 안내를 붙임 |
| `SELF_DECLARED_FLAG` | `flags` 전체 | `PASS` 가능. **`FAIL` 불가**. 제외 요건(체납, 참여제한, 휴폐업)에 해당한다고 입력한 경우에도 `INELIGIBLE` 이 아니라 `NEEDS_CHECK`("제외 요건 해당 가능, 공고문 해당 조항과 증빙 확인 필요")로 출력. 해당하지 않는다고 입력한 경우에도 증빙 확인이 필요한 요건이면 `PASS` 가 아니라 `NEEDS_CHECK` |
| `DOCUMENT_ONLY` | 사업자등록 상태 세부, 대표자 개인 이력, 협약 이력 | 서비스는 값을 받아도 판정하지 않고 `NEEDS_CHECK` + 필요 서류 목록 표시 |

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
| 충족(적격) | `ELIGIBLE` | 해당 공고의 **필수 규칙 집합(2.5 최소 충족 조건)** 이 모두 원문 기준으로 평가되어 전부 통과. 규칙이 0건이거나 하나라도 슬롯 공란·미검증이면 부여 불가 | 통과한 규칙별 `source_quote`, `source_url`, `verified_at` |
| 불충족(부적격) | `INELIGIBLE` | `STRUCTURED_SELF` 입력으로 평가되는 규칙 그룹 하나가 원문 기준으로 명백히 실패하고, 그 그룹이 단독으로 자격을 막는 구조(2.5 그룹 로직)일 때 | 실패 규칙, 입력값, 원문 기준값, 출처 |
| 추가 확인 필요 | `NEEDS_CHECK` | 규칙 0건, 필수 규칙 집합 미충족, 입력 누락, 공고별 상이, 변경공고 미대조, 원문 해석 필요, 슬롯 공란, `SELF_DECLARED_FLAG`/`DOCUMENT_ONLY` 관련 | 확인해야 할 항목 목록, 원문 링크, `[공고문 원문 확인 필수]` |
| 보조 표시 | `has_partial_fail` | `NEEDS_CHECK` 이면서 일부 규칙이 `FAIL`(2.5 우선순위 4) | "일부 요건 불충족 가능" 문구와 해당 규칙을 함께 표시 |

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
    if rule.input_basis == 'STRUCTURED_SELF' and rule.needs_document: return NEEDS_CHECK if ok else FAIL
    return PASS if ok else FAIL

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
    # 3순위: 확정 실패(실패한 그룹 안의 어떤 규칙에도 예외·단서가 없음)
    if any(not any(r.has_exception_quote for r in g.rules) for g in failed):
        return INELIGIBLE(failed)
    # 4순위: 실패했으나 원문에 예외·단서가 있음
    if failed:
        return NEEDS_CHECK(has_partial_fail=True)
    # 5순위: 미확정 항목 존재
    if any(r == NEEDS_CHECK for _, r in gs):
        return NEEDS_CHECK
    return ELIGIBLE
```

- 우선순위는 위에서 아래다. `INELIGIBLE` 은 다른 그룹에 `NEEDS_CHECK` 가 남아 있어도 확정 실패 그룹이 있으면 출력하고, 미확정 항목은 부가 목록으로 함께 보여준다.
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
    rules = dup_rules.where(program_id_a in (A, B), counterpart_matches(rule, other_of(rule, A, B)))   # 양방향
    complete = A.duplicate_review_complete and B.duplicate_review_complete
    # 각 사업의 중복 제한 항목을 검수자가 전부 옮겼다고 표시하지 않았으면 '없음'을 말할 수 없다
    if not rules:
        return NOT_RESTRICTED_BY_RECORDED_RULE if complete else NEEDS_CHECK('중복 제한 항목 검수 미완료, 양쪽 공고의 중복 지원 제한 항목 확인')
    return judge_rules(rules, user, complete)       # 표시는 '원문 기준 제한 규정 없음(검수일 기준)' 계열 문구

def judge_rules(rules, user, review_complete):
    out = []
    for r in rules:
        if r.exception_check_required or r.scope == 'CONDITIONAL' or r.requires_user_facts_missing(user):
            out.append(NEEDS_CHECK(r))               # 예외·단서 있음, 조건부, 또는 수혜 시점·비용 항목 등 필요 입력 없음
        elif r.scope == 'FULL_BAN':
            out.append(RESTRICTED(r))
        elif r.scope == 'SAME_ITEM_BAN':
            # 사용자가 비용 항목을 입력했고 대상 항목과 겹칠 때만 제한. 입력했는데 겹치지 않으면 이 규칙은 영향 없음
            if overlap(user.received_cost_items, r.item_selector):  out.append(RESTRICTED_PARTIAL(r))
            else:                                                    out.append(NO_EFFECT(r))
        elif r.scope == 'REDUCTION':
            out.append(RESTRICTED_PARTIAL(r))        # 감액·차감. '전면 불가'로 표시하지 않음
        else:
            out.append(NEEDS_CHECK(r))               # 범위가 원문에서 특정되지 않음
    hits = [o for o in out if o != NO_EFFECT]
    if hits: return worst_of(hits)                   # 우선순위: RESTRICTED > RESTRICTED_PARTIAL > NEEDS_CHECK
    return NOT_RESTRICTED_BY_RECORDED_RULE if review_complete else NEEDS_CHECK
```

- 판독 상태 집합: `RESTRICTED`, `RESTRICTED_PARTIAL`(일부 항목·감액만 제한), `NEEDS_CHECK`, `NOT_RESTRICTED_BY_RECORDED_RULE`. 3.2 출력 컬럼의 판독 상태는 이 집합을 쓴다.
- `NOT_RESTRICTED_BY_RECORDED_RULE` 은 양쪽 사업의 `duplicate_review_complete = true` 일 때만 출력한다. 화면 문구는 "검수일 {verified_at} 기준 원문에서 이 조합의 제한 규정을 확인하지 못함"이며 "중복 수혜 가능"이라고 쓰지 않는다.
- 양방향 대조: A 공고에 B 제한이 없어도 B 공고에 A 제한이 있을 수 있으므로 두 방향 모두 조회한다.
- **사업 묶음(범주) 매핑 기준**: "유사 사업", "동일 목적", "정책자금 잔액 한도" 는 사업명·기관만으로 판단하지 않는다. 기관 단위 규칙(예: "타 기관 유사 사업 수혜 시 제한")은 `counterpart_selector` 에 원문이 지정한 대상 기관·사업 분류·지원 내용 조건을 그대로 저장하고, 검수자가 `program_category_map(program_id, selector_id)` 에 **개별 사업과 selector의 매핑을 명시 등록한 경우에만** 일치로 본다.
  - 매핑 등록 근거는 원문 문구와 매핑 사유 한 줄이며, 서비스가 사업 설명의 유사성으로 자동 매핑하지 않는다.
  - 매핑이 없으면 `NEEDS_CHECK`(사유: "범주 매핑 미등록").
- **추가 입력 요구**: `NEEDS_CHECK` 사유가 사용자 입력 부족(`receipt_date`, `received_cost_items`, 수혜 금액 등)이면 사업 쌍 카드에 해당 입력란을 바로 띄우고, 입력 후 재판독한다. 입력해도 원문 해석이 필요하면 `NEEDS_CHECK` 를 유지한다.

### 3.4 데이터 스키마 (중복 제한 규칙)

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `rule_id` | uuid | Y | |
| `program_id_a` | fk | Y | 규칙이 기재된 공고 |
| `counterpart_type` | enum(`PROGRAM`,`AGENCY_CATEGORY`,`COST_ITEM`,`FUND_TYPE`) | Y | |
| `program_id_b` | fk | N | `PROGRAM` 일 때 |
| `counterpart_selector` | json | N | 기관·분류 조건 |
| `restriction_type` | enum | Y | 3.1 코드 |
| `scope` | enum | Y | 3.2 |
| `scope_quote` | text | Y | 원문 발췌 |
| `exception_quote` | text | N | 원문 예외 문구 |
| `exception_check_required` | bool | Y | 예외 문구 존재 또는 해석 필요 시 true. true 이면 `RESTRICTED` 로 출력하지 않고 `NEEDS_CHECK` |
| `item_selector` | json | N | `SAME_ITEM_BAN` 에서 원문이 지정한 비용 항목 |
| `requires_user_facts` | array(enum: `receipt_date`,`received_cost_items`,`received_amount`) | N | 판독에 필요한 추가 입력 |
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
| `sanction_quote` | text | Y | 원문 제재 문구 |
| `sanction_types` | array(enum: `REFUND`,`SURCHARGE`,`ADDITIONAL_CHARGE`,`PARTICIPATION_BAN`,`AGREEMENT_TERMINATION`,`ACCELERATION`) | Y | 원문에 있는 항목만 |
| `sanction_condition_quote` | text | Y | 제재가 적용되는 조건 원문 |
| `sanction_discretion` | enum(`MANDATORY`,`DISCRETIONARY`,`UNSPECIFIED`) | Y | 원문이 "하여야 한다/할 수 있다" 중 무엇인지. 판단이 어려우면 `UNSPECIFIED` |
| `sanction_scope_quote` | text | N | 대상 범위(전액·일부 등) 원문. 서비스가 계산하지 않음 |
| `sanction_calc_basis_quote` | text | N | 계산 근거 원문(비율·이율은 값 파싱 없이 원문 보존) |
| `report_or_approval_required` | enum(`REPORT`,`APPROVAL`,`NONE`,`UNSPECIFIED`) | Y | |
| `contact_path` | json | N | 기관 확인 경로(창구명, 공식 URL) |
| `legal_basis_doc` / `legal_basis_locator` | string | N | 법령명, 조항 `[슬롯]` |
| `source_url`, `source_doc_name`, `source_locator`, `verified_at`, `verified_by`, `amendment_reconciled` | — | Y | 3.4와 동일 |

### 4.5 결과 화면 고정 규칙

- 제재 수치가 슬롯 공란이면 "반환 범위·비율은 공고문/협약서 원문 확인 필수"로 표시한다.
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
| 판정 실행 위치 | 공개 규칙 데이터(검수 완료본)를 내려받아 브라우저에서 평가한다. 입력값이 서버로 전송되지 않는다 |
| 분석 도구·광고 | 입력값, 결과 상태, 사업명 조합을 이벤트 파라미터로 보내지 않는다. 전송 허용 이벤트는 화면 조회(`screen_view`)와 버튼 클릭 종류까지만 `[개인정보 보호법 기준 검토 필요]` |
| 광고 스크립트 | 결과 데이터가 있는 영역(DOM)에서 분리된 `<aside>` 에만 삽입한다. 광고 맞춤 설정에 입력값을 사용하지 않는다 |
| 저장·재방문 기능 | MVP 제외. 넣을 경우 별도 동의 화면, 보관 기간, 삭제 요청 경로를 먼저 정의한다 |

**탭 URL과 상태 유지의 충돌 해소**: 결과 탭(S6-a/b/c)은 경로(`/result/matches`, `/result/duplicates`, `/result/risks`)를 분리하되 입력값은 URL에 싣지 않는다. 탭을 오갈 때 `sessionStorage` 에서 상태를 읽어 재평가한다. 새로고침은 같은 브라우저 탭에서는 유지되고, 새 탭·링크 공유로 진입하면 `sessionStorage` 가 비어 있으므로 S1로 돌려보내며 "입력값은 저장되지 않아 공유할 수 없습니다"를 표시한다. PV 집계는 경로 변경 이벤트 기준이다.

- PV 증대를 위한 인위적 페이지 분할, 강제 다단계 클릭은 하지 않는다.

### 5.4 결과 재확인·정렬·필터·기준일

| 항목 | 설계 |
|---|---|
| 판정 근거 연결 | 각 사업 행에서 "판정 근거 보기"를 열면 (입력값 → 규칙 → 원문 발췌 → 원문 문서 위치·URL) 순서로 한 화면에 표시. 입력값 수정 링크는 해당 입력 화면으로 이동 |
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
| `doc_type` | enum(`NOTICE`,`ATTACHMENT`,`AMENDMENT`,`GUIDELINE`,`LAW`) | |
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
| `role` | enum(`BASE_NOTICE`,`ATTACHMENT`,`AMENDMENT`,`GUIDELINE`) | 한 공고에 연결되는 여러 문서의 역할 |
| `effective_order` | int | 변경공고 적용 순서 |
| `valid_from`, `valid_to` | date | 문서 효력 구간(원문 기준) |

#### `program_category_map`

| 필드 | 타입 | 설명 |
|---|---|---|
| `program_id` | fk | |
| `selector_id` | fk → duplicate_rule.counterpart_selector | |
| `mapping_basis_quote` | text | 매핑 근거 원문 |
| `mapped_by`, `mapped_at` | string, datetime | |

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
| `input_basis` | enum(`STRUCTURED_SELF`,`SELF_DECLARED_FLAG`,`DOCUMENT_ONLY`) | 2.2 |
| `has_exception_quote` / `exception_quote` | bool / text | 원문 예외·단서 |
| `needs_document` | bool | 원문이 증빙 서류 기준을 명시 |
| `source_doc_id` | fk → source_document | 이 규칙의 근거 문서(본문, 첨부, 변경공고 중 어느 것인지) |
| `rule_version` / `supersedes_rule_id` | int / fk | 규칙 수정 이력. 수정 시 기존 행을 덮어쓰지 않고 새 버전을 만들고 이전 버전 연결 |
| `source_quote`, `source_url`, `source_doc_name`, `source_locator`, `verified_at`, `verified_by` | — | R-06 |

#### `duplicate_rule`, `post_management_duty`

3.4, 4.4 스키마 사용.

#### `review_log`

| 필드 | 타입 | 설명 |
|---|---|---|
| `log_id` | uuid | |
| `target_table`, `target_id` | string | |
| `target_version` | int | 승인 대상이 된 `rule_version` 또는 `ruleset_version`. 승인은 특정 버전에만 유효 |
| `action` | enum(`CREATE`,`UPDATE`,`APPROVE`,`REJECT`,`EXPIRE`,`AGENCY_INQUIRY`,`CORRECTION`) | |
| `actor` / `author` / `approver` | string | `APPROVE` 는 `author != approver` 일 때만 유효 |
| `agency_inquiry_note` | text | 주관기관 문의일·답변 요지(R-08) |
| `diff` | json | |
| `acted_at` | datetime | |

### 7.2 수집 → 검수 → 게시 → 만료 워크플로우

| 단계 | 작업 | 담당 | 산출 | 통과 조건 |
|---|---|---|---|---|
| 1 수집 | S3 Open API·사이트 목록 주기 수집, S2 원문·첨부 다운로드 | 수집 배치 | `source_document`, `program(DRAFT)` | `content_hash` 신규 또는 변경 |
| 2 규칙 초안 | 원문에서 자격·중복·사후관리 문구 추출 후 규칙 레코드 초안 작성. 자동 추출은 초안일 뿐이다 | 데이터 담당 | 규칙(`UNVERIFIED`) | 각 규칙에 `source_quote` 존재 |
| 3 원문 대조 검수 | 검수자가 첨부 공고문·변경공고·법령 원문과 규칙을 1건씩 대조. 변경공고 유무 확인 | 검수자 (작성자와 다른 사람) | `VERIFIED`, `amendment_reconciled=true`, 해당 시 `eligibility_complete` / `duplicate_review_complete` / `duty_review_complete` 표시 | 모든 필수 필드 충족, 작성자≠승인자(`review_log.APPROVE`, 승인 대상 버전 명시) |
| 4 게시 | `status=PUBLISHED` | 운영자 | 서비스 노출 | 3단계 통과 |
| 5 변경 감지 | 게시된 공고의 `content_hash` 변경 또는 변경공고 등록 시 `has_unreconciled_amendment=true` 설정, 해당 사업 판정을 즉시 `NEEDS_CHECK` 로 강등 | 배치 | 알림 | 자동 |
| 6 재검수 | 3단계 반복 후 `amendment_reconciled=true` | 검수자 | | |
| 7 만료 | 원문의 접수 종료·예산 소진 공지 확인 시 `EXPIRED` | 운영자 | 목록 하단 이동·만료 표시 | 원문 확인 |
| 8 법령 개정 | law.go.kr 개정 감지 시 해당 `legal_basis` 규칙 전체 재검수 | 검수자 | | |

### 7.3 운영 기준과 검수 인력

| 항목 | 값 |
|---|---|
| 검수 역할 | 작성자(원문→규칙 입력), 승인자(작성자와 다른 사람, 원문 재대조), 운영자(게시·만료·정정). MVP 최소 인원은 3역할을 서로 다른 2인 이상이 수행(작성자≠승인자) |
| 검수 처리량 | `{슬롯: 사업 1건당 검수 소요 시간 측정 후 확정}`. 측정 전에는 초기 게시 규모(1.1-1)를 확정하지 않는다 |
| 검수 우선순위 | ① 접수 중이거나 곧 접수 예정인 공고 ② 이용자 입력이 많은 업종 대상 공고 ③ 그 외 |
| 신규 공고 수집 주기 | `{슬롯: 운영 중 결정}` |
| 변경 감지 후 재검수 목표 시간 | `{슬롯}` |
| 법령 개정 확인 주기 | `{슬롯}` |
| 검수 지연 중 노출 | 변경 감지 시 해당 사업은 즉시 `NEEDS_CHECK`(2.5 1순위)로 강등되고 "원문 변경 확인 중" 표시. 재검수 완료 전까지 `ELIGIBLE`/`INELIGIBLE`/`RESTRICTED` 를 출력하지 않는다 |
| 변경 감지 실패 대응 | 게시된 사업의 `link_checked_at` 이 `{슬롯: 일수}` 를 넘기면 "원문 확인 후 {일수} 경과" 표시. 정기 링크·해시 점검 배치가 실패하면 운영자에게 알리고, 실패 지속 시 해당 사업을 `NEEDS_CHECK` 로 강등 |
| 서비스 노출 검증 기준일 표시 위치 | 모든 결과 화면 상단 + S7 |
| 출시 가능 판단 | 7.3 슬롯(검수 처리량, 수집 주기, 재검수 목표 시간)이 모두 채워지고 1.1-1 초기 게시 규모가 확정되기 전에는 공개 출시하지 않는다 |

### 7.4 품질 지표

- 게시된 규칙 중 `source_quote` 공란 비율 = 0 (게시 차단).
- 게시된 사업 중 `amendment_reconciled=false` 비율 = 0 (또는 `NEEDS_CHECK` 강제).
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
| 규칙 배포 | 검수 승인된 규칙을 `ruleset_version` 이 붙은 정적 JSON으로 생성해 GitHub에 커밋하고 Vercel이 배포. 브라우저가 이 JSON으로 판정(5.3) | 규칙 JSON 크기·캐시 무효화 |
| 접근 통제 | 검수 도구(작성·승인 화면)는 로그인 보호. 공개 사이트와 분리된 경로 | 인증 방식 |
| 비밀값 | API 키·토큰은 저장소에 커밋하지 않고 Vercel 환경변수·GitHub Secrets에 보관 | |

### 7.6 오류 신고와 정정 절차

| 단계 | 처리 |
|---|---|
| 접수 | 사용자가 "원문과 다릅니다" 신고(사업명, 행, 내용, 연락 수단은 선택 입력) |
| 즉시 조치 | 해당 규칙 `UNVERIFIED` 전환, 해당 사업 판정은 `NEEDS_CHECK` 로 강등 |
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
| 7 | 브라우저 측 판정(5.3)에 필요한 규칙 JSON 공개 범위와 크기. 검수 근거 원문 발췌의 공개 허용 여부 | 이용 조건·저작권 확인 |
| 8 | Vercel 함수·Cron 제한과 수집 배치 실행 위치(7.5) | Vercel 문서 최신본 |
| 9 | 검수 처리량 측정, 초기 게시 규모(1.1-1) 확정 | 파일럿 검수 |
