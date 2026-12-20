# Serio Public License 1.1 적용 방법

먼저 적용할 유형을 선택해 주세요. 상업 이용을 허용하는 [Permissive](licenses/Permissive-1.1.md)는 `LicenseRef-Serio-Permissive-1.1`, 사전 서면 허가가 필요한 [NonCommercial](licenses/NonCommercial-1.1.md)은 `LicenseRef-Serio-NonCommercial-1.1`입니다. 두 유형은 서로 대체되는 조건이므로 같은 자료에 모두 적용하면 이용자가 더 넓은 허가를 선택할 수 있습니다.

아래 예시는 NonCommercial 기준입니다. Permissive를 선택하시면 경로와 식별자의 `NonCommercial`을 `Permissive`로 바꾸고 사전 허가 안내를 제외해 주세요.

```markdown
[![License: SE-PL-P-1.1](https://img.shields.io/badge/License-SE--PL--P--1.1-blue.svg)](licenses/Permissive-1.1.md)
```

## 1. 적용 대상과 권리 확인

선택한 조건을 적용할 버전과 경로만 명확히 지정해 주세요.

- 이전 배포분에 부여한 권리와 별도 허가는 그대로 유지됩니다. MITNC나 Permissive로 배포하는 다른 프로젝트의 조건도 바뀌지 않습니다.
- 같은 자료에 상업적 이용을 허용하는 대체 라이선스를 함께 제공하면 수령인은 그 조건을 선택할 수 있습니다.
- 기여 계약, 고용 관계, 선행 코드, 데이터·폰트 등 제3자 자료의 권리를 먼저 확인해 주세요. 외부 기여자가 NonCommercial로만 기여했다면 해당 부분의 상업적 재허가 권한은 모든 관련 권리자 또는 적법한 대리인에게 별도로 받아야 합니다.
- [AGPL 제7·10조](https://spdx.org/licenses/AGPL-3.0-only.html)가 적용되는 코드에는 상업적 제한을 덧붙이지 마세요.

## 2. 필수 파일 포함

아래 파일을 상대 경로 그대로 저장소와 배포본(바이너리·ZIP·패키지 포함)에 함께 넣어 주세요.

- [licenses/NonCommercial-1.1.md](licenses/NonCommercial-1.1.md) (영문 전문)
- [NOTICE.md](NOTICE.md) (문안 출처 고지)
- [notices/](notices/) (원문 고지 파일)

프로젝트의 고지 문서와 합칠 때는 라이선스 문안의 출처 고지([COPYING.md](COPYING.md) 기준)와 실제 프로젝트의 허가 범위를 구별해 주세요. 호스팅 서비스나 전시·영상에서는 크레딧이나 서비스 안내에 원저작자 표시, 원본 링크, 라이선스 및 고지 링크를 제공합니다.

한 파일로 배포하려면 적용 범위, 선택한 영문 전문, 출처 고지와 원문 고지 두 개를 순서대로 넣어 주세요. 원문 고지는 프로젝트의 대체 라이선스가 아니라는 점을 명시하고 패키지 설정의 경로도 실제 파일명에 맞춰 주세요.

## 3. 패키지 메타데이터와 배지

사용자 정의 SPDX 식별자는 `LicenseRef-Serio-NonCommercial-1.1`입니다(공식 SPDX 약칭이 아닙니다). 메타데이터에는 실제 상대 경로를 적고, 배포 패키지(예: npm `files`, Cargo `include`)에 `licenses/NonCommercial-1.1.md`, `NOTICE.md`, `notices/`가 모두 포함되도록 설정해 주세요.

- **`package.json` (npm):**
  ```json
  "license": "SEE LICENSE IN licenses/NonCommercial-1.1.md"
  ```
- **`Cargo.toml` (Rust):**
  ```toml
  license-file = "licenses/NonCommercial-1.1.md"
  ```
  *(기존 `license = "..."` 항목은 제거해 주세요. Cargo에서는 두 항목을 함께 쓸 수 없습니다.)*
- **`pyproject.toml` (Python, PEP 639):**
  ```toml
  license = "LicenseRef-Serio-NonCommercial-1.1"
  license-files = ["licenses/NonCommercial-1.1.md", "NOTICE.md", "notices/*"]
  ```

### README 배지 스니펫

```markdown
[![License: SE-PL-1.1](https://img.shields.io/badge/License-SE--PL--1.1-red.svg)](licenses/NonCommercial-1.1.md)
```

*저장소 일부 경로에만 적용한다면 배지가 해당 적용 대상 라이선스를 가리킨다는 점을 함께 적어 주세요.*

## 4. 적용 범위와 허가 연락처 표시 예시

아래는 가상 프로젝트 예시입니다. 실제 권리자, 적용 경로, 제3자 예외와 허가 연락처로 바꾸어 README나 배포 안내에 적어 주세요.

> Example Atlas 2.0 · Copyright 2026 Example Atlas authors
>
> The original material in `src/` and `guide/` is offered under [Serio Public License — NonCommercial 1.1](licenses/NonCommercial-1.1.md). Prior written permission for commercial use is required from all relevant rights holders or their authorized representatives. Contact `licensing@example.org`.
>
> Materials in `vendor/` and `data/` retain their separate terms. See `THIRD_PARTY_NOTICES.md`.

[개요로 돌아가기](README.md) · [서면 허가 요청 예시](PERMISSION.ko.md) · [상황별 판단](CASES.ko.md) · [문안 이용 조건](COPYING.md)
