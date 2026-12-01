# PLAN.md v0.3 리뷰

- 검토 대상: [`docs/PLAN.md`](https://github.com/ByeonSun/LetSubsidy./blob/main/docs/PLAN.md)
- 검토 기준: GitHub `main` 브랜치, blob SHA `6cac2cbeb271ff3423ad7a4fac1383539f96ff9f`
- 문서 버전: v0.3
- 리뷰 버전: v0.3
- 버전 관리: 이전 리뷰 `PLAN_REVIEW.md`, `PLAN_REVIEW_v0.2.md`는 보존하고 이번 결과를 별도 파일로 추가

## 총평

v0.3은 이전 리뷰의 주요 지적을 상당히 반영했습니다. 증빙 필요 규칙의 자가 입력 처리, 예외·단서의 개별 규칙 판정, 중복 제한의 미확정 결과 보존, 제재 문구 미확인 상태, 기관 문의 기록, 승인 분리, 규칙 배포 캐시와 판정 테스트 케이스가 구체화됐습니다.

이번 버전에서 우선 정리할 부분은 데이터 관계 정의와 공개 필드의 일관성, 제재 미확인 상태의 게시 기준입니다. 아래는 수정 권장 사항이며, GitHub 원본 및 로컬 `PLAN.md`는 수정하지 않았습니다.

## 수정 우선순위 높음

### 1. 7.1 — `program_category_map.selector_id`의 FK 대상

`program_category_map.selector_id`는 `duplicate_rule.counterpart_selector`를 FK 대상으로 지정하지만, 3.4에서 `counterpart_selector`는 JSON 필드입니다. JSON 값을 일반적인 FK 대상처럼 참조할 수 없어 스키마 관계가 성립하지 않습니다.

범주 선택자(selector)를 별도 테이블과 식별자로 관리하거나, FK가 실제로 참조할 수 있는 키 구조를 정의해야 합니다. selector의 수정 버전과 `rule_version_evaluated`를 연결하는 기준도 함께 확정하는 편이 좋습니다.

### 2. 5.4·7.5 — 원문 발췌 공개 여부에 따른 화면 요구 충돌

5.4는 “판정 근거 보기”에서 원문 발췌를 보여준다고 되어 있습니다. 반면 7.5는 `quote_public = false`인 규칙은 발췌를 공개 JSON에 싣지 않고 원문 위치와 링크만 보여준다고 합니다.

두 규칙이 충돌하므로 화면 설계에 공개 여부별 동작을 명시해야 합니다. 예를 들어 공개 허용된 발췌는 표시하고, 그렇지 않은 경우는 판정 요약·문서 위치·원문 링크를 보여주는 식으로 정의할 수 있습니다. 또한 `quote_public`이 false일 때 R-01의 원문 발췌 저장 요건과 R-06의 결과 출처 표시를 어떻게 만족하는지 정리가 필요합니다.

### 3. 4.5·7.4 — `NOT_CHECKED` 제재 상태의 게시 가능 여부 충돌

4.5는 `NOT_CHECKED` 상태를 “사업을 게시하기 전에 해소해야 한다”고 규정합니다. 그러나 7.4는 게시된 사업에 `sanction_status = NOT_CHECKED`가 남아 있는 비율의 허용 상한을 파일럿 후 정한다고 되어 있어, 게시를 허용할 여지를 둡니다.

게시 전 차단이 원칙인지, 예외 게시를 허용할지 하나로 통일해야 합니다. 예외를 허용한다면 어떤 화면에 어떤 상태로 노출하고 어떤 판정 기능을 제한할지 정의해야 합니다.

## 추가로 보강할 부분

### 4. 2.2·7.1 — `input_basis` 대상 변수 매핑

2.2는 모든 입력 변수에 `input_basis`가 있다고 설명하지만, 표에서 `STRUCTURED_SELF`, `SELF_DECLARED_FLAG`, `DOCUMENT_ONLY`에 매핑된 변수는 일부에 그칩니다. 예를 들어 `biz_registration_status`, `enterprise_size_basis`, `diagnosis_date`, `received_programs` 및 중복 판독용 입력은 어느 분류에 속하는지 분명하지 않습니다.

모든 입력 변수와 판정 필드의 `input_basis`를 명시하고, `DOCUMENT_ONLY`로 분류된 값이 실제 UI 입력을 받는지 아니면 서류 확인 안내만 하는지도 맞춰야 합니다.

### 5. 3.3·3.4 — 중복 판독에 필요한 `received_amount` 입력 정의

3.3은 `requires_user_facts`에 `received_amount`를 허용하고, 추가 입력 설명에서도 수혜 금액을 언급합니다. 하지만 2.1의 `received_programs` 입력에는 `receipt_date`, `received_cost_items`만 정의되어 있고 수혜 금액의 타입·단위·선택 여부가 없습니다.

금액이 필요한 규칙의 경우 입력 위치, 단위, 기간 기준, 미입력 시 `NEEDS_CHECK` 처리와 개인정보 취급을 정의해야 합니다. 필요하지 않은 MVP 범위라면 `received_amount`를 지원 필드에서 빼는 편이 낫습니다.

### 6. 4.4·7.1 — `INQUIRY_REPLY` 문서 연결 역할

`source_document.doc_type`에는 `INQUIRY_REPLY`가 추가됐지만 `program_document_link.role` enum에는 해당 역할이 없습니다. 기관 답변을 특정 사업·규칙과 문서 관계로 연결하려면 이 링크를 어떤 역할로 저장할지 정의가 필요합니다. 별도의 `agency_inquiry.reply_doc_id`를 정본으로 쓸 경우, `program_document_link`에도 연결할지 여부를 명확히 하면 좋습니다.

### 7. 7.5·7.6 — 긴급 강등의 실제 전파 보장

`demoted_program_ids`를 `manifest.json`으로 배포해 강등을 전파하는 설계는 구체적이지만, CDN·브라우저 캐시로 인해 사용자가 이전 manifest를 계속 볼 수 있는 시간은 아직 `{슬롯}`입니다. 동시에 7.6은 오류 접수 즉시 강등한다고 표현합니다.

“즉시”를 보장할 수 있는 최대 전파 시간과, 그 시간 동안 구버전 판정을 막는 조치를 출시 전 기준으로 확정해야 합니다. 단순히 manifest를 매번 확인하는 것만으로는 캐시 설정에 따라 전파 지연을 배제하기 어렵습니다.

## 검토에서 확인된 개선 사항

- 2.2·2.5에서 증빙 필요 규칙은 자가 입력이 기준과 달라도 `FAIL`로 확정하지 않도록 수정했습니다.
- 2.5에서 예외·단서를 실패한 개별 규칙에 연결하고, 다른 규칙의 예외가 실패를 가리지 않도록 했습니다.
- 3.3에서 확인된 제한과 미확정 항목을 함께 보존하는 테스트 케이스를 추가했습니다.
- 3.3·7.1에서 범주 매핑의 미평가와 명시적 `NO_MATCH`를 분리했습니다.
- 4.4·4.5에서 “제재 문구 없음”과 “제재 없음”을 구별하고, 제재 미확인 상태를 모델링했습니다.
- 부록 A의 테스트 케이스는 핵심 경계 조건을 다루고 있습니다. 구현 시 이 테스트들을 실제 자동화 테스트로 옮기면 계획과 동작 간 차이를 줄일 수 있습니다.

## 권장 처리 순서

1. `program_category_map`과 selector 간 식별자·FK 구조 수정
2. `quote_public`에 따른 근거 화면 동작과 R-01/R-06 요구 정합화
3. `NOT_CHECKED` 제재 상태의 게시 차단 기준 통일
4. 입력 변수별 `input_basis` 및 `received_amount` 범위 확정
5. 기관 답변 문서 관계와 긴급 강등 전파 시간을 구체화
