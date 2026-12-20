# NonCommercial 1.0 적용 방법

## 1. 상업적 이용을 직접 승인할 자료만 고른다

적용할 버전과 경로를 명시한다. 이전 배포분에 부여한 권리는 유지된다. MITNC 또는 Permissive로 배포하는 다른 프로젝트의 설정은 바꾸지 않는다. 같은 코드에 자유로운 상업 이용을 허용하는 대체 조건을 함께 제시하면 이용자는 그 조건을 선택할 수 있다.

기여 계약, 고용 관계, 선행 코드, 데이터와 폰트의 출처를 확인한다. 외부 기여자가 NonCommercial로만 기여했다면 그 부분을 상업적으로 재허가할 권한은 별도로 받아야 한다. [AGPL 제7·10조](https://spdx.org/licenses/AGPL-3.0-only.html)가 적용되는 코드에 상업 제한을 덧붙이지 않는다.

## 2. 영문 전문과 고지를 함께 넣는다

- [영문 전문](licenses/NonCommercial-1.0.md)을 같은 경로로 복사한다. [문안 출처](NOTICE.md)와 [원문 고지 파일](notices/)도 함께 보존한다. 프로젝트 고지와 합칠 때는 문안 출처와 실제 프로젝트의 허가 범위를 구별한다.
- 사용자 정의 식별자를 지원하는 도구에서는 `LicenseRef-Serio-NonCommercial-1.0`을 쓴다. 공식 SPDX 목록의 약칭이 아니다.
- README, 기여 지침, 배포 ZIP과 서비스 크레딧에서 적용 범위, 원본, 변경 표시와 허가 연락처를 확인한다.

## 3. 적용 범위를 알린다

가상의 프로젝트 예시다. 실제 권리자와 허가 연락처로 바꾸고, 제3자 자료는 개별 조건을 표시한다.

> Example Atlas 2.0 · Copyright 2026 Example Atlas authors
>
> The original material in src/ and guide/ is offered under [Serio Public License — NonCommercial 1.0](licenses/NonCommercial-1.0.md). Prior written permission for commercial use is required from the relevant rights holders. Contact licensing@example.org.
>
> Materials in vendor/ and data/ retain their separate terms. See THIRD_PARTY_NOTICES.md.

[서면 허가 요청 예시](PERMISSION.ko.md) · [상황별 판단](CASES.ko.md)
