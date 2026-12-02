# 정부지원금·정책자금 요건·중복·환수 확인 도구 — MVP 기획서

- 문서 버전: v0.6 (MVP 범위 축소판). v0.5 전체판은 `PLAN_v0.5.md` 에 보관한다. 2차 범위로 미룬 항목은 부록 B에 모았다.
- 작성 기준일: 2026-12-02
- 관할: 대한민국
- 표기: `{슬롯}` 은 공식 원문이나 측정으로 채울 값, `[확인 필요]` 는 출시 전에 원문·법무 확인이 필요한 항목이다. 금액·비율·기한은 원문으로 확인하기 전에는 이 문서에 적지 않는다.

## 1. 목적과 범위

### 1.1 무엇을 만드는가

공고 원문을 근거로, 사업자가 **(a) 신청 요건 (b) 다른 사업과의 중복 제한 (c) 받은 뒤의 환수·제재 사유** 를 한 화면에서 확인하게 하는 웹 도구다. 서비스는 "받을 수 있는 지원금을 찾아 준다"고 약속하지 않는다. 소개 문구는 "공고 원문 기준 요건 확인", "중복 제한·환수 사유 확인" 으로 쓴다.

### 1.2 MVP 범위

| 구분 | MVP | 제외(2차) |
|---|---|---|
| 사업 유형 | 보조금·지원금(`SUBSIDY`), 정책자금 융자(`LOAN`) | 바우처, 세제, 보증 |
| 기관 | 중소벤처기업진흥공단, 소상공인시장진흥공단, K-Startup에 공고가 게시된 사업 | 지자체 단독 사업(포털에 가장 많음, 2차에서 포함 여부 결정) |
| 규모 | 파일럿 **사업 5~10건**을 사람이 원문 대조해 등록 | 전체 공고 수집·자동 등록 |
| 판정 | 입력만으로 평가되는 규칙만 `PASS`/`FAIL`, 나머지는 원문 링크가 붙은 `추가 확인 필요` 또는 확인 목록 | 이력 조회, 인증 기반 개인 정보 조회 |
| 중복 | 사업 쌍(`A`,`B`)을 명시한 제한만 판독 | 범주형·"유사 사업" 규칙의 자동 매핑 |
| 환수 | 사업별 의무·제재 카드, 보조금법 근거 표시 | 금액·기간 계산 |
| 수익 | 디스플레이 배너(입력 화면 제외) | 정책자금 컨설팅·대출 비교 제휴, 세무·노무 제휴 |

### 1.3 비목표

선정 가능성 예측, 수령액 산정, 신청서 대필·대행, 세무·노무·법률 자문, 인증으로 실제 이력을 조회하는 기능.

### 1.4 기존 서비스 대비 위치

정부24 혜택알리미는 로그인·동의로 개인 정보를 조회해 맞춤 안내를 하고, 소상공인정책자금 사이트에는 `정책자금길잡이(시범운영)` 가 있다(로그인이 필요해 기능은 확인하지 못함). 이 서비스는 **인증 없이**, 공고 원문 위치와 함께 **중복 제한·환수 사유**를 보여 주는 데 집중한다. 길잡이의 기능을 확인한 뒤 차별점을 다시 적는다 `[확인 필요]`.

## 2. 핵심 원칙

| ID | 원칙 |
|---|---|
| P-1 | **원문 근거 없이는 규칙으로 저장하지 않는다.** 모든 규칙은 문서명, 위치, URL, 검수일을 가진다. 원문 발췌는 내부 저장소에 보존한다. |
| P-2 | **모르면 `추가 확인 필요`.** 규칙이 없거나, 해석이 필요하거나, 입력이 없거나, 검수가 끝나지 않았으면 적격·제한 없음으로 말하지 않는다. "제한 없음"은 원문이 그렇게 적었을 때만 쓴다. |
| P-3 | **입력은 자가 입력이다.** 자가 선언(`flags`)은 `FAIL` 로 확정하지 않는다. 증빙이 필요한 요건은 `PASS`/`FAIL` 로 확정하지 않는다. |
| P-4 | 공고 본문과 첨부, 변경공고, 법령이 다르면 둘을 병기하고 `추가 확인 필요`. 포털 게시본과 주관기관 원문이 다르면 주관기관 원문 기준. 협약서는 서비스가 보지 못하므로 "개별 협약서가 우선할 수 있음"을 고정 표시한다. |
| P-5 | 접수 마감·예산 소진은 서비스가 추정하지 않는다. "접수 상태는 주관기관 공고에서 확인"을 고정 표시하고, 운영자가 원문 공지로 확인한 경우에만 `접수 종료 확인됨` 으로 표시한다. |
| P-6 | 사용자 입력은 서버에 저장·전송하지 않는다. 판정은 브라우저에서 한다. |
| P-7 | 법령 근거는 국가법령정보센터 현행 본문에서 확인한 조문만 쓴다. 시행령·융자 지침 조항은 확인 전까지 `{슬롯}`. |

고정 면책 문구(모든 결과 화면 상단): "본 결과는 {검수 기준일} 시점에 저장된 공고 원문을 기준으로 입력값을 대조한 것이며, 신청 자격과 선정 여부를 확정하지 않습니다. 최종 판단은 주관기관의 공고문·지침과 변경공고에 따르며, 자격과 중복 수급 여부는 신청·사후 단계에서 소관 기관이 관련 자료로 확인합니다."

## 3. 사용자 입력

모든 입력은 이 화면에서만 쓰며 서버로 보내지 않는다. 브라우저 `sessionStorage` 에만 둔다.

| 변수 | 형태 | 비고 |
|---|---|---|
| `biz_type` | 선택 | 개인사업자(일반/간이), 법인사업자, 프리랜서(사업자등록 없음) |
| `biz_registration_status` | 선택 | 있음, 없음(예정), 휴업, 폐업 |
| `ksic_code` | 업종 검색 | 한국표준산업분류. "모름" 선택 시 `None` |
| `opening_date` | 날짜 | 등록 상태가 있음·휴업·폐업이면 필수, 아니면 선택. 오늘 이후 불가 |
| `region_sido`, `region_sigungu` | 선택 | 사업장 소재지 |
| `annual_revenue` | 숫자(원) | 라벨은 "직전 사업연도 매출액" 으로 고정한다 |
| `employee_count` | 정수 | 진단일 기준 값으로만 비교한다 |
| `flags` | 항목별 `예`/`아니오`/미응답 | 국세·지방세 체납, 참여제한 이력, 대표자 특성(청년·여성·장애) 등 공고 제외·우대 요건에 나오는 것만. 미응답은 `None`, 미체크를 `아니오` 로 보지 않는다 |
| `received_programs` | 사업 선택 + 비용 항목(선택) | 이미 받았거나 받을 사업. 비용 항목을 비우면 `None`. 수혜 시점·금액은 받지 않는다 |
| `duty_status` | 의무별 `이행 중`/`불확실`/`이행 불가·위반 우려` | 4장 카드 표시용. 선택하지 않으면 `불확실` 과 같게 취급 |

- 모순 입력(예: 프리랜서(사업자등록 없음)인데 등록 상태가 "있음", 개업일이 미래)은 입력 단계에서 경고하고 수정을 요구한다. 무시하고 진행하면 해당 필드를 `conflicted` 로 표시하고, 그 필드를 쓰는 규칙은 `추가 확인 필요` 로 처리한다.
- **입력 정확성 경고(고정)**: "입력값은 사업자등록증, 재무 자료 등 실제 서류와 같아야 합니다. 신청 단계에서 기관이 관련 자료로 확인할 수 있고, 사실과 다른 내용으로 신청해 지원을 받은 경우 지원 취소·환수 등의 사유가 될 수 있습니다." (근거: 보조금법 제30조 ①-3, 제33조 ①-1·3, 제26조의3. 4.2 참고)

## 4. 데이터 모델 (저장소의 JSON 파일)

데이터는 서버 DB가 아니라 저장소의 `data/` 아래 JSON으로 둔다. 변경 이력과 승인은 git 커밋과 PR이 대신한다(8장). 아래는 파일에 들어가는 필드다.

### 4.1 사업 `data/programs/{id}.json`

| 필드 | 설명 |
|---|---|
| `id`, `name`, `agency`, `kind`(`SUBSIDY`/`LOAN`), `notice_date`, `round` | 원문 표기 그대로 |
| `docs[]` | 근거 문서 목록: `doc_id`, `name`, `url`, `type`(`NOTICE`/`ATTACHMENT`/`AMENDMENT`/`GUIDELINE`), `content_hash`, `fetched_at`. 본문이 세부를 "공고문 및 첨부파일 확인" 처럼 위임하면 위임된 문서도 여기에 모두 넣는다 |
| `tracks[]` | 세부 사업(트랙). 공고 1건에 지원 대상·한도·기간이 다른 세부 사업이 있으면 나눈다. 없으면 트랙 1개(`전체`). 필드: `track_id`, `name`, `application_start`, `application_end`(없으면 `null`), `application_period_text`(원문 표기), `mode`(`MATCHABLE`/`CHECKLIST_ONLY`), `status`(`PUBLISHED`/`EXPIRED`) |
| `eligibility_complete` | 검수자가 위임된 문서까지 대조해 자격 요건을 빠짐없이 옮겼다고 확인했는지 |
| `duplicate_review_complete`, `duplicate_review_at`, `duplicate_review_locator` | 중복 제한 항목을 빠짐없이 확인했는지, 검수일, 공고의 해당 위치 |
| `duplicate_notes[]` | 범주형·"유사 사업" 중복 제한처럼 사업 쌍으로 표현할 수 없는 제한의 위치와 원문 링크(MVP에서는 판정하지 않고 보여 주기만 함) |
| `verified_at`, `reviewer`, `approver` | 검수일과 작성·승인자 |

### 4.2 자격 규칙 `rules[]` (사업 파일 안, 트랙에 속하거나 공통)

| 필드 | 설명 |
|---|---|
| `id`, `track_id`(공통이면 `null`), `group`, `group_logic`(`ALL`/`ANY`) | 같은 `group` 은 `group_logic` 으로 결합, 서로 다른 그룹은 AND. 그룹 안의 `group_logic` 은 같아야 한다 |
| `field`, `operator`, `value` | 입력 변수명, 연산자(`EQ`,`NE`,`GTE`,`LTE`,`GT`,`LT`,`IN`,`NOT_IN`,`BETWEEN`,`EXISTS`), 원문 값. 값이 비어 있으면 판정하지 않는다 |
| `basis` | `STRUCTURED_SELF`(구조화 자가 입력), `SELF_DECLARED_FLAG`(`flags`), `DOCUMENT_ONLY`(서류·외부 조회로만 확인, 입력 UI 없음) |
| `needs_document` | 원문이 증빙 서류 기준을 명시했는가 |
| `requires_interpretation` | 정량 판정이 불가능하거나 연산자로 표현할 수 없는 조건("최근 N년간 M회", "정책 목적에 부합하는" 등) |
| `has_exception`, `has_curable` | 규칙 자체에 원문 예외·단서가 있는가 / "신청 전·평가 전 해소 가능" 문구가 있는가 |
| `point` | 판정 시점. `NOT_DATE_BASED`(지역·업종·사업자 유형·매출처럼 날짜와 무관), `DIAGNOSIS_DATE`, `NOTICE_DATE`, `APPLICATION_DEADLINE`(마감일이 `null` 이면 `추가 확인 필요`), `OTHER`(추가 확인 필요). 업력 규칙(`opening_date`)은 `NOT_DATE_BASED` 를 쓸 수 없다. 매출 규칙은 원문이 "직전 사업연도" 기준일 때만 `NOT_DATE_BASED`, 그 밖의 회계연도 기준은 `OTHER` |
| `docs_required[]` | `DOCUMENT_ONLY`·`needs_document` 규칙의 필요 서류·조회처(화면 표시용) |
| `source` | `doc_id`, `locator`(쪽·항), `verified_at` |
| `quote` | 원문 발췌(내부 보존). 공개 여부는 `show_quote`(기본 `false`) |

### 4.3 중복 규칙 `dup_rules[]`

사업 쌍만 표현한다. 필드: `id`, `program_a`, `program_b`, `scope`(`FULL_BAN`/`SAME_ITEM_BAN`/`REDUCTION`/`CONDITIONAL`/`UNSPECIFIED`), `items[]`(`SAME_ITEM_BAN` 일 때 원문이 지정한 비용 항목), `has_exception`, `requires_interpretation`, `condition_text`(적용 조건·기간이 있으면 원문), `source`, `quote`, `show_quote`. 양방향 조회(A 공고의 규칙과 B 공고의 규칙 모두)를 한다.

### 4.4 사후관리 의무 `duties[]`

| 필드 | 설명 |
|---|---|
| `id`, `risk_type` | `RK-1` 정산·증빙, `RK-2` 용도·변경 승인, `RK-3` 고용·매출·성과·업력 유지, `RK-4` 협약 해약·폐업·지위 변동, `RK-5` 신청 단계 거짓·부정, `RK-6` 요건 미충족 수령, `RK-OTHER` |
| `text` | 의무(또는 RK-5·6은 허위 신청·요건 미충족 관련) 원문 문구. 내부 보존 |
| `sanction_status` | `STATED`(이 문서에 제재 문구 있음), `NOT_STATED_IN_DOC`(검수자가 확인했으나 없음), `SEE_OTHER_DOC`(다른 문서 참조), `NOT_CHECKED`(미확인) |
| `sanction_types[]` | `STATED` 일 때: `REFUND`, `REFUND_WITH_INTEREST`, `SURCHARGE`, `ADDITIONAL_CHARGE`, `PARTICIPATION_BAN`, `CASCADE_EXCLUSION`, `SET_OFF`, `FORCED_COLLECTION`, `AGREEMENT_TERMINATION`, `ACCELERATION` 중 원문·법령 근거에 있는 것만 |
| `sanction_text`, `sanction_ref` | `STATED` 일 때 제재 문구, `SEE_OTHER_DOC` 일 때 참조 문구 |
| `count_text`, `period_text` | 배제·제한이 "N회 이상" 같은 횟수 조건이나 기간에 달린 경우 원문 표기. 서비스가 개별 기간을 계산하지 않는다 |
| `report_or_approval` | `REPORT`/`APPROVAL`/`NONE`/`UNSPECIFIED` |
| `contact` | 주관기관 확인 경로(창구명, 공식 URL). 전화번호·담당자는 적지 않는다 |
| `legal_basis[]` | 법령 근거 ID 목록. 법령 근거가 없는 사업(예: 융자)은 비운다 |
| `source` | `doc_id`, `locator`, `verified_at` |

### 4.5 법령 근거 `data/law.json`

`{id, law_name, article, effective_date, promulgation_no, checked_at, url}`. 법령 개정을 확인하면 해당 근거를 쓰는 의무를 `NOT_CHECKED` 로 되돌려 재검수한다. 확인된 조문은 6.1에 있다.

## 5. 판정 로직

### 5.1 규칙 평가

규칙 하나의 결과는 `PASS`, `FAIL`, `NEEDS_CHECK`(`note` 와 `partial_fail` 표시를 가짐) 중 하나다.

```
def eval_rule(rule, user, track):
    if rule.basis == 'DOCUMENT_ONLY':               return NEEDS_CHECK(note='서류 확인')
    if rule.requires_interpretation:                return NEEDS_CHECK(note='해석 필요')
    if rule.operator is None or (rule.value is None and rule.operator != 'EXISTS'):
                                                    return NEEDS_CHECK(note='규칙 값 미등록')
    if rule.field in user.conflicted:               return NEEDS_CHECK(note='입력 모순')
    v = user.get(rule.field)
    if v is None:                                   return NEEDS_CHECK(note='입력 없음')
    ref = resolve_point(rule.point, track)          # NOT_DATE_BASED → 날짜 없음 표식(NO_DATE). 구할 수 없으면 None
    if ref is None:                                 return NEEDS_CHECK(note='기준 시점 불명')
    ok = compare(v, rule.operator, rule.value, ref)
    if rule.basis == 'SELF_DECLARED_FLAG':          return PASS if (ok and not rule.needs_document) else NEEDS_CHECK(note='자가 선언 — 증빙 확인 필요')
    if rule.needs_document:                         return NEEDS_CHECK(note='자가 입력 일치' if ok else '자가 입력값이 공고 기준과 다름')
    if ok:                                          return PASS
    if rule.has_exception or rule.has_curable:      return NEEDS_CHECK(partial_fail=True)   # 예외·단서·해소 가능 문구가 있으면 FAIL 로 확정하지 않는다
    return FAIL

def eval_group(g, user, track):
    rs = [eval_rule(r, user, track) for r in g.rules]
    pf = any(r.partial_fail for r in rs)
    if g.group_logic == 'ALL':
        if any(r.status == FAIL for r in rs):       return Res(FAIL)
        return Res(NEEDS_CHECK, pf) if any(r.status == NEEDS_CHECK for r in rs) else Res(PASS)
    if any(r.status == PASS for r in rs):           return Res(PASS)
    return Res(NEEDS_CHECK, pf) if any(r.status == NEEDS_CHECK for r in rs) else Res(FAIL)

def eval_track(p, t, user):
    if p.id in manifest.taken_down:                               return NEEDS_CHECK(note='원문 변경 확인 중')   # 게시하지 않은 트랙은 data 에 넣지 않는다
    if not p.eligibility_complete or not t.rule_groups:           return NEEDS_CHECK(note='자격 규칙 미등록 또는 미완성')
    if t.mode == 'CHECKLIST_ONLY':                                return CHECKLIST(t.rule_groups, hints=[eval_rule(r, user, t) for ...])
    gs = [(g, eval_group(g, user, t)) for g in t.rule_groups]
    if any(r.status == FAIL for _, r in gs):                      return INELIGIBLE(failed=..., unresolved=...)
    if any(r.status == NEEDS_CHECK for _, r in gs):               return NEEDS_CHECK(partial_fail=any(r.partial_fail for _, r in gs))
    return ELIGIBLE
```

- `t.rule_groups` 는 사업의 규칙 중 `track_id` 가 그 트랙이거나 `null`(공통)인 것을 `group` 으로 묶은 값이다. 규칙 수가 0이면 `ELIGIBLE` 로 새지 않는다.
- 공고 1건의 트랙은 각각 평가해 트랙별 행으로 보여 준다. 한 트랙의 결과가 다른 트랙에 영향을 주지 않는다.
- `INELIGIBLE` 은 다른 그룹에 `NEEDS_CHECK` 가 남아 있어도 확정 실패 그룹이 있으면 출력하고, 미확정 항목은 부가 목록으로 함께 보여 준다.
- 서비스는 예외·단서의 적용 조건을 평가하지 않는다. 예외가 있는 규칙이 실패하면 언제나 `NEEDS_CHECK`(`partial_fail`) 이다.

### 5.2 상태와 표시

| 상태 | 의미 | 표시 |
|---|---|---|
| `ELIGIBLE` | 필수 규칙 집합이 모두 입력으로 평가되어 통과 | "공고 원문 기준 요건 충족(자가 입력 기준)" + 원문 위치·링크 |
| `INELIGIBLE` | 입력으로 평가된 규칙 중 예외·해소 가능 문구가 없는 규칙이 실패 | 실패 규칙, 입력값, 원문 기준값, 원문 위치·링크 |
| `NEEDS_CHECK` | 위의 어느 것도 아님 | "추가 확인 필요" + 확인할 항목 목록. `partial_fail` 이면 "일부 요건 불충족 가능, 예외·단서 확인 필요" |
| `CHECKLIST` | 트랙이 `CHECKLIST_ONLY` | 상태 배지 없이 "확인할 요건" 목록. 요건별 원문 위치·링크, 필요 서류, 입력과 비교 가능한 항목은 힌트(`일치/불일치(참고)`, `자가 선언 — 증빙 확인 필요`, `입력으로 비교할 수 없음`) |

`mode` 는 검수자가 정한다. 자격 규칙 중 `STRUCTURED_SELF` 이고 `needs_document`·`requires_interpretation` 이 모두 `false` 인 규칙이 **하나도 없으면** `CHECKLIST_ONLY`, 하나 이상 있으면 `MATCHABLE` 이다. 그런 규칙의 비율에 임계값을 둘지는 파일럿 후 정한다 `{슬롯}`.

### 5.3 중복 판독

입력: 사용자가 선택한 사업 A와 `received_programs` 의 사업 B. 사업 쌍마다 한 행으로 출력한다.

```
def judge_pair(A, B, user):
    if not ready(A) or not ready(B):        return NEEDS_CHECK('원문/변경공고 대조 미완료')   # 게시 중이고 taken_down 아님
    rules = [r for r in dup_rules if {r.program_a, r.program_b} == {A.id, B.id}]
    confirmed, unresolved = [], []
    for r in rules:
        if r.has_exception or r.requires_interpretation or r.condition_text or r.scope in ('CONDITIONAL', 'UNSPECIFIED'):
            unresolved.append(r)
        elif r.scope == 'FULL_BAN':         confirmed.append((r, 'RESTRICTED'))
        elif r.scope == 'REDUCTION':        confirmed.append((r, 'RESTRICTED_PARTIAL'))
        elif r.scope == 'SAME_ITEM_BAN':
            items = user.received_programs.get(B.id).cost_items
            if items is None:               unresolved.append(r)           # 비용 항목 미입력 → 입력란 표시
            elif overlap(items, r.items):   confirmed.append((r, 'RESTRICTED_PARTIAL'))
    if confirmed: return Result(strongest(confirmed), confirmed, unresolved)   # RESTRICTED > RESTRICTED_PARTIAL
    if unresolved: return Result('NEEDS_CHECK', [], unresolved)
    if A.duplicate_notes or B.duplicate_notes: return Result('NEEDS_CHECK', note='범주형 중복 제한이 있어 원문 확인')
    if A.duplicate_review_complete and B.duplicate_review_complete: return Result('NOT_RESTRICTED_BY_RECORDED_RULE')
    return Result('NEEDS_CHECK', note='중복 제한 항목 검수 미완료')
```

- `confirmed` 와 `unresolved` 는 함께 표시한다. 대표 상태가 `RESTRICTED` 여도 미확정 제한이 있으면 "추가 확인 항목 {n}건" 을 붙인다.
- 쌍 판독과 자격 판정은 서로 영향을 주지 않는다(`taken_down` 은 사업 단위로 둘 다 막는다).
- 상태 코드는 구현용이고 사용자에게는 아래 표시명만 쓴다. 건수 집계·요약·인쇄 화면도 같다.

| 코드 | 표시명 | 보조 문구 | 금지 표현 |
|---|---|---|---|
| `RESTRICTED` | 중복 제한 확인됨 | 원문 위치·링크 | |
| `RESTRICTED_PARTIAL` | 일부 항목 제한 확인됨 | 제한 범위(동일 항목·감액) | "일부 가능" |
| `NEEDS_CHECK` | 추가 확인 필요 | 확인할 항목 | |
| `NOT_RESTRICTED_BY_RECORDED_RULE` | 원문상 제한 규정 미확인 (검수일 {두 사업의 `duplicate_review_at` 중 더 오래된 값}) | "중복 수혜 가능을 뜻하지 않습니다. 양쪽 공고와 변경공고를 직접 확인하세요" | "중복 가능", "문제 없음", "허용", 단독 "가능", 성공 아이콘 |

## 6. 환수·사후관리 카드

### 6.1 법령 근거 (확인 완료 분)

「보조금 관리에 관한 법률」 국가법령정보센터 현행 본문(시행 2026. 6. 2., 법률 제21751호, 확인일 2026-12-01).

| 단계 | 조항 | 요지 |
|---|---|---|
| 교부 결정 취소 | 제30조 | ① 다른 용도 사용 ② 법령·교부 결정·처분 위반 ③ 거짓 신청이나 그 밖의 부정한 방법으로 교부받음 |
| 반환 명령 | 제31조 | 취소한 부분의 보조금과 이로 인해 발생한 이자의 반환 |
| 수행 배제·교부 제한 | 제31조의2 | 사실 확인일부터 5년 이내 범위(대통령령). 사유별 횟수 조건. 배제 사실은 타 중앙관서에 통보되어 같은 배제·제한이 적용됨 |
| 일시 정지·상계 | 제32조 | 반환 명령을 받고 반환하지 않으면 같은 종류의 다른 보조금 교부를 일시 정지하거나 상계 |
| 수령자 환수 | 제33조 | 수령자에게 ① 거짓·부정 수령 ② 다른 용도 사용 ③ **지급받기 위한 요건을 갖추지 못한 경우** 반환 명령 |
| 제재부가금·가산금 | 제33조의2 | 반환액 총액의 일정 배수 이내(대통령령). 미납 시 가산금 |
| 강제징수 | 제33조의3 | 국세 체납처분의 예에 따라 징수 |
| 정의·적용 범위 | 제2조, 제3조 | '보조금'의 정의. 다른 법률에 특별한 규정이 있으면 그것이 우선 |
| 신청 정확성 확인 구조 | 제26조의2·제26조의3 | 보조금통합관리망으로 중복·부정 수급 방지, 국세·4대보험·사업자등록 등 자료 제공 처리 |

- 제재부가금 상한 등 수치는 이 문서에 고정하지 않는다. 개정 추진 보도는 2차 자료이므로 근거로 쓰지 않는다. 시행령은 확인 전이다 `[확인 필요]`.
- **보조금법 구조를 정책자금 융자에 그대로 적용하지 않는다.** '보조금'은 시설자금·운영자금 등으로 교부하는 급부금으로 정의된다(제2조). `LOAN` 사업의 사후관리는 융자 지침·약정서 원문으로만 규칙을 저장하고 보조금법 조항을 인용하지 않는다 `[융자 사후관리 근거 확인 필요]`.

### 6.2 카드 표시

- 사업별로 `duties` 를 카드로 보여 준다. 각 카드: 위험 유형, 의무 문구, 확인 기준 시점(`period_text`), 제재(`sanction_status` 별), 신고·승인 필요 여부, 기관 확인 경로, 원문 위치·링크, 법령 근거(있으면).
- `sanction_status` 별 문구: `STATED` 는 제재 문구와 `sanction_types` 를 보여 준다. `NOT_STATED_IN_DOC` 는 "이 문서에서는 이 의무의 제재 문구를 찾지 못했습니다. 협약서·지침·관련 법령에 별도 규정이 있을 수 있습니다" 를 보여 주고 "제재 없음" 이라고 쓰지 않는다. `SEE_OTHER_DOC` 는 참조 문구와 확인할 문서명을 보여 준다. `NOT_CHECKED` 가 하나라도 있는 사업은 **게시할 수 없다**.
- RK-5·RK-6 은 사용자가 이행 상태를 고르는 의무가 아니라 신청 정확성 위험이므로 항상 카드로 표시하고, 이행 상태 선택과 건수 집계에서 제외한다.
- 이행 상태가 `불확실`·`이행 불가·위반 우려`·미선택인 의무의 카드를 펼쳐 보여 주고, `이행 중` 만 접는다. 건수는 "확인 필요 {n}건 / 이행 중 {m}건 / 전체 {t}건" 으로 표시하고 완료율(%)과 위험 점수는 쓰지 않는다.
- 카드 상단 고정 문구: "이 결과는 위반 판정이 아닙니다."
- 서비스는 실제 부과 금액·기간을 계산하지 않는다. 수치는 원문 표기를 그대로 보여 준다.

## 7. 화면

### 7.1 흐름

| 단계 | 화면 | 내용 |
|---|---|---|
| S0 | 랜딩 | 서비스 설명, 검수 기준일, 면책 문구, 진단 시작. 광고는 하단만 |
| S1 | 입력 1/3 | `biz_type`, `biz_registration_status`, `ksic_code`, `opening_date`, 입력 정확성 경고 |
| S2 | 입력 2/3 | `annual_revenue`, `employee_count`, `region_*` |
| S3 | 입력 3/3 | `flags`, `received_programs` |
| S4 | 판정 | 브라우저에서 규칙 평가. 화면 이동만 하고 광고 없음 |
| S5 | 결과 요약 | 상태별 건수(`ELIGIBLE`/`NEEDS_CHECK`/`INELIGIBLE`), 별도 "확인 목록 {n}건", 중복 제한 경고 건수, 사후관리 대상 사업 선택(기본: 결과 사업 전체와 `received_programs`) |
| S6-a | 요건 목록 | 트랙별 행: 상태 또는 확인 목록, 사유, 원문 위치·링크, 검수일, 주관기관 공고 바로가기 |
| S6-b | 중복 판독 | 5.3의 사업 쌍 행 |
| S6-c | 환수 리스크 | 6장 카드와 `duty_status` 선택 |
| S7 | 출처·정정 | 사용한 출처, 검수일, 정정 내역(정적 페이지) |

입력 화면(S1~S4)에는 광고·제휴를 두지 않는다. 결과 탭은 경로를 나누되(`/result/matches`, `/result/duplicates`, `/result/risks`) 입력값은 URL에 싣지 않는다. 새 탭·링크 공유로 들어와 `sessionStorage` 가 비어 있으면 S1로 돌려보내고 "입력값은 저장되지 않아 공유할 수 없습니다" 를 표시한다.

### 7.2 결과 화면 규칙

- **근거 보기**: 입력값 → 규칙 요약(연산자·값을 정해진 틀로 렌더링) → 원문 문서명·위치·링크 → 검수일. `show_quote = true` 인 규칙만 원문 발췌를 보여 주고, 아니면 "원문 발췌는 공개하지 않습니다. 아래 위치에서 직접 확인하세요" 를 보여 준다. 규칙 요약은 서비스가 쓴 문장이 아니며 원문을 대체하지 않는다고 표기한다.
- **정렬**: 접수 종료가 확인된(`EXPIRED`) 트랙은 별도 구획("접수 종료 확인됨")의 맨 아래. 나머지는 상태(`ELIGIBLE` → `NEEDS_CHECK` → `INELIGIBLE` → `CHECKLIST`) → 접수 종료일이 진단일 이후이거나 같은 날인 트랙을 종료일 오름차순 → 종료일이 `null` 인 트랙(날짜 자리에 원문 표기) → 종료일이 지난 트랙(`만료 가능` 배지) → 사업명.
- 마감일이 없는 사업은 "상시 신청 가능" 처럼 바꿔 쓰지 않고 원문 표기를 그대로 보여 준다.
- **필터**: 상태, 사업 유형, 기관. 검색은 사업명·기관명.
- **기준일**: 결과 상단에 "검수 기준일 {사업의 `verified_at` 중 가장 오래된 값}" 을 표시한다. `{슬롯: N}` 일이 지나면 "검수 후 {n}일 경과, 원문 재확인" 을 덧붙인다.
- **오류 신고**: 각 행에 "원문과 다릅니다" 링크(공개 이슈 트래커 또는 문의 메일 `{슬롯}`). 전송 항목은 사업 ID, 규칙 ID, 사용자가 쓴 내용뿐이며 입력값·진단 결과는 자동 첨부하지 않는다.

### 7.3 광고

- 디스플레이 배너만(S0 하단, S5·S6 하단, S7 하단). 광고 영역은 별도 구획(`<aside>`)에 두고 "광고" 라벨을 붙이며, 결과 행·버튼과 같은 모양으로 만들지 않고 클릭 요소와 최소 간격을 둔다.
- 광고가 판정·정렬·문구에 영향을 주지 않는다. 광고·분석 도구에는 입력값, 결과 상태, 사업명 조합을 이벤트로 보내지 않는다(전송 허용: 화면 조회와 버튼 종류) `[개인정보 보호법 기준 검토 필요]`.
- 정책자금 컨설팅·대출 비교·세무·노무 제휴는 MVP에서 만들지 않는다(부록 B).

## 8. 운영: 등록·검수·변경 감지

### 8.1 등록과 승인 (git 기반 3단계)

1. **작성**: 작성자가 공고 원문(본문, 첨부, 변경공고, 위임 지침)을 읽고 `data/programs/{id}.json` 을 작성한다. 규칙마다 `source` 를 채우고 원문 발췌를 `quote` 에 넣는다. 첨부는 HWPX를 우선 텍스트 추출해 초안으로 쓰되(같은 공고에서 PDF는 한글이 누락되는 경우가 있어 보조로만 사용), 근거는 추출 텍스트가 아니라 원본 문서의 위치다.
2. **리뷰**: 작성자와 다른 사람이 원문을 다시 대조하고 PR을 승인한다. 승인자는 작성자와 같은 계정일 수 없다(저장소 규칙으로 강제). 변경은 PR 단위라서 이전 버전과 `diff` 가 남는다.
3. **머지·배포**: CI가 게시 게이트를 통과하면 머지하고 Vercel이 배포한다.

### 8.2 게시 게이트 (CI 스크립트)

게이트를 모두 통과하지 못하면 머지할 수 없다.

- 모든 규칙·중복 규칙·의무에 `source`(`doc_id`, `locator`, `verified_at`)와 `quote` 가 있다.
- `eligibility_complete = true`, 위임 문서가 모두 `docs[]` 에 있다. `duplicate_review_complete` 를 `true` 로 하려면 `duplicate_review_at`, `duplicate_review_locator` 가 있어야 한다.
- 사업에 `sanction_status = NOT_CHECKED` 인 의무가 없다.
- 그룹 안의 `group_logic` 이 같고, `point` 규칙(업력은 `NOT_DATE_BASED` 불가 등)과 필드 enum이 맞다.
- 5장 판정 로직의 단위 테스트(부록 A)가 모두 통과한다.
- 작성자≠승인자.

### 8.3 변경 감지

- 주 `{슬롯}` 회 스크립트가 게시된 사업의 `docs[].url` 을 받아 `content_hash` 를 비교한다. 링크가 끊기거나 첨부가 교체된 경우도 해시 변경으로 본다.
- 변경이 감지되면 해당 사업의 ID를 `manifest.json` 의 `taken_down` 에 넣고 즉시 재배포한다. 브라우저는 결과를 계산하기 전에 `manifest.json` 을 `no-store` 로 받아, 목록에 있는 사업을 `추가 확인 필요`("원문 변경 확인 중")로 처리한다. 재검수 PR이 머지되면 목록에서 뺀다.
- 변경 범위를 특정할 수 없으면(변경공고가 "수정 내용 한 줄"만 있는 경우) 사업 전체를 다시 검수한다.
- 이미 결과를 본 사용자에게 개별 통지는 하지 못한다(입력값을 저장하지 않으므로). 정정은 S7에 정정일, 사업명, 정정 전·후 요지로 게시한다.
- 최대 전파 시간 = 재배포 소요 시간. 출시 전 스테이징에서 측정해 `{슬롯}` 에 적고, 이 값이 확정되기 전에는 공개 출시하지 않는다. 이미 열려 있는 결과 화면은 다음 탭 전환·재판정 시에 목록을 확인하며, 확인 요청이 실패하면 판정을 표시하지 않고 "규칙 최신 여부를 확인하지 못했습니다" 를 표시한다.
- 법령 개정이 확인되면(`law.json` 의 시행일·법률 번호 변경) 해당 근거를 쓰는 의무를 `NOT_CHECKED` 로 되돌려 재검수한다.

### 8.4 인력 가정

작성자와 승인자는 서로 다른 사람이어야 한다. 1인이면 게시하지 않는다. 사업 1건당 검수 시간은 파일럿에서 역할별로 측정해 `{슬롯}` 에 기록하고, 그 값으로 출시 규모를 정한다.

## 9. 기술 구성과 배포

| 항목 | 결정 |
|---|---|
| 형태 | 정적 웹사이트. 판정 엔진은 브라우저에서 동작하는 순수 함수(5장)이며 서버 API가 없다 |
| 데이터 | `data/` 의 JSON을 빌드 시 `rules.<버전>.json` 하나로 묶고, 짧은 캐시의 `manifest.json`(`version`, `taken_down`) 이 현재 버전을 가리킨다. `rules.<버전>.json` 은 파일명에 버전이 있어 장기 캐시를 허용한다 |
| 호스팅 | GitHub 저장소 → Vercel 자동 배포. API 키·토큰이 필요한 작업(수집 스크립트)은 저장소에 커밋하지 않고 환경변수·GitHub Secrets에 둔다 |
| 변경 감지·추출 | GitHub Actions 스케줄에서 해시 비교와 HWPX 텍스트 추출 (Vercel 서버리스 함수는 쓰지 않는다. GitHub Actions 실행 시간·스케줄 제한은 확인한다 `[확인 필요]`) |
| 공개 데이터 | 규칙 구조·값·`source` 는 공개 JSON에 넣는다. `quote` 는 `show_quote = true` 인 항목만 넣는다. 검수자 이름, 내부 메모는 넣지 않는다 |
| 접근 통제 | 별도 검수 화면은 만들지 않는다. 작성·검수는 저장소 편집과 PR로 한다 |
| 테스트 | 5장 로직의 단위 테스트 + 데이터 검증 스크립트(8.2)를 CI에서 실행 |

저장소 구조 예: `data/programs/*.json`, `data/law.json`, `app/`(화면), `engine/`(판정 함수와 테스트), `scripts/`(검증·변경 감지·추출).

## 10. 구현 순서

| 단계 | 내용 | 완료 기준 |
|---|---|---|
| M0 | **파일럿 사업 3~5건을 4장 형식으로 직접 등록해 본다.** 공고 A(TIPS)처럼 본문이 위임 문서를 가리키는 사업을 최소 1건 포함 | 규칙 수 대비 `STRUCTURED_SELF` 규칙 비율, 사업당 검수 시간, 스키마로 표현되지 않는 조건 목록을 기록한다. 이 값으로 `mode` 임계값·출시 규모를 정한다 |
| M1 | 판정 엔진(5장)과 부록 A 단위 테스트 | 테스트 전부 통과 |
| M2 | 입력·결과 화면(7장) | 파일럿 데이터로 S0~S7 동작 |
| M3 | 검증 스크립트·PR 승인·변경 감지·배포(8장, 9장) | 게시 게이트가 CI에서 동작, `taken_down` 반영 시간 측정 |
| M4 | 공개 전 점검 | 아래 출시 조건 충족 |

**출시 조건**: M0의 측정값 기록, 최대 전파 시간 `{슬롯}` 확정, 검수 인력(작성자≠승인자) 확보, 환수 카드의 법령 근거 확인(6.1), 개인정보·광고 스크립트 검토, 오류 신고 창구 개설. 위가 모두 갖춰지기 전에는 공개하지 않는다.

## 11. 열린 항목

| # | 항목 | 확인 대상 |
|---|---|---|
| 1 | `정책자금길잡이(시범운영)` 의 입력·판정 방식 | 소상공인정책자금 사이트(로그인 필요) |
| 2 | data.go.kr Open API(15157820) 응답 필드, 호출 한도, 이용 약관(자동 수집 도입 시) | 공공데이터포털 |
| 3 | 원문 발췌 공개 허용 기준(기관·문서별 이용 조건, 공공누리 유형) | 각 문서 이용 조건 |
| 4 | 보조금법 시행령(제재부가금 산정, 배제 기간)과 정책자금 융자 사후관리 근거 | 국가법령정보센터, 융자 지침 |
| 5 | 입력값 저장 없는 구조에서의 개인정보 처리방침, 광고 스크립트 데이터 전달 | 법무 |
| 6 | 실제 신청서·사업계획서 서식에서 `docs_required` 를 수집하는 방식 | 주관기관 공고 첨부 |
| 7 | 지자체 단독 사업을 2차에 포함할지 | M0 결과 |
| 8 | `mode` 임계값, 검수 경과 표시 일수, 변경 감지 주기 | M0 결과 |

## 부록 A. 판정 로직 테스트 (CI)

값은 가상 예시다.

| # | 대상 | 상황 | 기대 결과 |
|---|---|---|---|
| T1 | 5.1 | 트랙에 규칙 0건 | `NEEDS_CHECK` (`ELIGIBLE` 금지) |
| T2 | 5.1 | 규칙은 있으나 `eligibility_complete = false` | `NEEDS_CHECK` |
| T3 | 5.1 | `needs_document = true` 규칙, 입력이 기준과 다름 | `NEEDS_CHECK`(`자가 입력값이 공고 기준과 다름`), `INELIGIBLE` 금지 |
| T4 | 5.1 | `needs_document = false` 규칙, 입력이 기준과 다르고 예외·해소 문구 없음 | `INELIGIBLE` |
| T5 | 5.1 | 같은 그룹의 R1 실패(예외 없음), R2에만 예외 있음(`ALL`) | `INELIGIBLE` |
| T6 | 5.1 | 실패한 규칙 자체에 `has_exception` 또는 `has_curable` | `NEEDS_CHECK` + `partial_fail` |
| T7 | 5.1 | 한 그룹 `FAIL`, 다른 그룹 `NEEDS_CHECK` | `INELIGIBLE` + 미확정 목록 |
| T8 | 5.1 | `flags` 로 체납 `예` 입력 | `NEEDS_CHECK`(`자가 선언 — 증빙 확인 필요`), `INELIGIBLE` 금지 |
| T9 | 5.1 | `flags` 미응답 | 해당 규칙 `NEEDS_CHECK`(`입력 없음`), `PASS` 금지 |
| T10 | 5.1 | `point = APPLICATION_DEADLINE` 이고 `application_end = null` | `NEEDS_CHECK`(`기준 시점 불명`) |
| T11 | 5.1 | `point = NOT_DATE_BASED` 지역·업종 규칙 | 날짜 없이 `PASS`/`FAIL` |
| T12 | 5.1 | 입력 모순을 무시하고 진행, 그 필드를 쓰는 규칙 | `NEEDS_CHECK`(`입력 모순`) |
| T13 | 5.1 | 공고 1건에 트랙 3개, 한 트랙만 충족 | 트랙별 행으로 각각 평가, 서로 영향 없음 |
| T14 | 5.2 | `CHECKLIST_ONLY` 트랙 | 상태 배지 없이 확인 목록, 요약에서 별도 집계 |
| T15 | 5.3 | 사업 쌍에 규칙 0건, 양쪽 `duplicate_review_complete = true`, 범주형 `duplicate_notes` 없음 | `NOT_RESTRICTED_BY_RECORDED_RULE`(표시명은 5.3) |
| T16 | 5.3 | 규칙 0건이나 한쪽 `duplicate_review_complete = false` | `NEEDS_CHECK` |
| T17 | 5.3 | 규칙 0건이나 한쪽에 `duplicate_notes` 있음 | `NEEDS_CHECK`(`범주형 중복 제한이 있어 원문 확인`) |
| T18 | 5.3 | `FULL_BAN` 1건 확정, 다른 규칙 1건은 예외 때문에 미확정 | 대표 `RESTRICTED` + 미확정 1건 보존, "추가 확인 항목 1건" |
| T19 | 5.3 | `SAME_ITEM_BAN`, 비용 항목 미입력 | `NEEDS_CHECK` + 입력란 표시 |
| T20 | 5.3 | `SAME_ITEM_BAN`, 비용 항목을 입력했고 겹치지 않음, 다른 규칙 없음, 검수 완료 | `NOT_RESTRICTED_BY_RECORDED_RULE` |
| T21 | 6.2 | 제재 문구를 찾지 못한 의무(`NOT_STATED_IN_DOC`) | 저장·표시 가능, "제재 없음" 표기 금지 |
| T22 | 8.2 | `NOT_CHECKED` 의무가 있는 사업 | CI 게이트 실패(머지 불가) |
| T23 | 8.2 | 작성자와 승인자가 같은 계정 | CI 게이트 실패 |
| T24 | 8.3 | 사업 ID가 `manifest.taken_down` 에 있고 로드한 규칙은 구버전 | 그 사업의 자격 판정·중복 판독이 `추가 확인 필요`(`원문 변경 확인 중`) |
| T25 | 8.3 | `manifest.json` 요청 실패 | 판정 미표시, "규칙 최신 여부를 확인하지 못했습니다" |
| T26 | 7.2 | `EXPIRED` 트랙과 만료되지 않은 `NEEDS_CHECK` 트랙 | `EXPIRED` 는 별도 구획 맨 아래 |
| T27 | 6.1 | `LOAN` 사업의 환수 카드 | 보조금법 조항을 인용하지 않고 해당 약정·지침 원문만 표시 |

## 부록 B. 2차 범위로 미룬 항목 (v0.5 전체판에 설계가 있음)

| 항목 | MVP에서의 대체 |
|---|---|
| 규칙·selector 버전 체인(`rule_version`, `supersedes`, `is_current`) | git 커밋·PR 이력 |
| `demoted_track_ids`·`demoted_program_ids`·`demoted_duty_program_ids` 3종 강등과 폴링 | 사업 단위 `taken_down` 1개, 재배포 |
| 범주형 selector, `program_category_map`, 전 사업 재평가 | 사업 쌍(`PROGRAM`) 규칙만 판독, 나머지는 `duplicate_notes` 로 원문 안내 |
| 기관 문의 테이블·해제 절차·만료 자동 복원 | `requires_interpretation` 은 해제 불가, 항상 `추가 확인 필요` |
| `quote_public` 3종 분기, 판정용 bool 분리, 공개 메타 목록 | 단일 `show_quote`(기본 `false`) |
| 검수 워크플로우 9단계, `review_log`, `correction_notice`, `legal_basis` 테이블, 승인 분리 시스템 강제, `pilot_metrics` | git PR 3단계, S7 정정 페이지, `law.json` |
| `PRIOR_FISCAL_YEAR_END`·`BEFORE_AGREEMENT` 판정 시점, `annual_revenue_year`, `enterprise_size_basis` | `OTHER`(추가 확인 필요), 매출은 "직전 사업연도" 라벨 고정 |
| 수혜 시점·금액 입력, `receipt_date` | 받지 않음 |
| 정책자금 컨설팅 제휴, 기업대출 비교, 세무·노무 제휴, 동의 화면 | 만들지 않음. 소상공인시장진흥공단이 불법 브로커 유형으로 안내한 구조(성공 조건부 계약·수수료 선지급, 허위 서류 작성 대행, 자격 안 되는 기업에 받아 주겠다는 약속, 대출금 비율 수수료 등)와 겹치지 않는지 법무 검토가 끝난 뒤에만 재검토한다 |
| 자동 수집·규칙 자동 추출, 지자체 단독 사업, 바우처·세제·보증 | 수동 등록 |
