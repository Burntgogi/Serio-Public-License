# 적용하기 전에

이 검토안은 세 유형 중 하나를 프로젝트가 명시적으로 채택해야 적용된다. 시험 검토 중에는 별도 브랜치에서 비교하고 정식 배포본의 조건을 그대로 둔다.

## 1. 적용할 파일 정하기

저장소 소유자, 커밋 작성자, 저작권자가 일치하지 않을 수 있다. 기여 계약과 고용 관계, 외부에서 가져온 코드, 번역, 폰트, 모델, 데이터의 이용 조건을 대조한다. 권한이 불분명한 부분은 기존 허가와 고지를 유지한다. 새 조건으로 재배포할 수 없는 결합물은 분리하거나 권리자의 동의를 받는다.

## 2. 하나의 영문 전문 선택하기

| 전문 파일 | 프로젝트 내 사용자 정의 식별자 |
|---|---|
| [Permissive-1.0.md](licenses/Permissive-1.0.md) | `LicenseRef-Serio-Permissive-1.0` |
| [Network-1.0.md](licenses/Network-1.0.md) | `LicenseRef-Serio-Network-1.0` |
| [Education-1.0.md](licenses/Education-1.0.md) | `LicenseRef-Serio-Education-1.0` |

선택한 파일 전체와 [문안 출처 고지](NOTICE.md), notices 디렉터리를 배포물에 포함한다. 이 고지는 문안의 출처에 관한 것으로, 프로젝트를 다른 조건으로도 사용할 수 있다는 뜻이 아니다. 위 식별자는 공식 SPDX 목록에 등록된 약칭이 아니다. 도구가 사용자 정의 식별자를 지원하는지 확인하고, 문서에 해당 전문과 식별자의 대응을 남긴다. 여러 조건을 병기하면서 수령인이 기존 허가를 선택할 수 있도록 하면 배제 조건의 적용 범위가 달라진다.

## 3. 범위 고지 작성하기

다음은 가상 프로젝트의 예시다. 실제 배포 시에는 해당 프로젝트의 권리자, 경로, 버전, 전문이 고정된 커밋 주소를 기록한다.

> Example Atlas 2.0 · Copyright 2026 Example Atlas contributors<br>
> The original code in src/ and documentation in guide/ are offered under Serio Public License 1.0, Permissive, as reproduced in LICENSE.md.<br>
> The datasets in data/ and components in vendor/ retain the separate terms identified in THIRD_PARTY_NOTICES.md. Existing grants for earlier versions remain in force.

README, 패키지 설명, 파일 머리말, 기여 지침과 배포 ZIP이 같은 조건을 가리키는지 확인한다. 기존 릴리스와 태그는 그대로 둔다.

## 4. 배포 경로에서 점검하기

- **Permissive** — 바이너리만 받는 이용자도 전문, 귀속 고지와 변경 내역을 찾을 수 있는지 확인한다.
- **Network** — 서비스 이용자가 추가 가입이나 결제 없이 소스 제공 링크를 열어 현재 서비스와 같은 버전의 빌드·실행 자료를 내려받을 수 있는지 확인한다. 인증 정보와 이용자 데이터는 제외한다.
- **Education** — 내려받는 파일에는 전문을 포함하고, 전시 화면에는 제작자와 원본, 변경 사항, 외부 자료 고지로 연결되는 크레딧을 제공한다.
- **모든 유형** — 별도 상업 계약이 필요하면 해당 권한을 가진 모든 당사자를 확인한다. 외부 서비스의 입력 보관과 학습 설정도 별도로 검토한다.
