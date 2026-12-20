# NonCommercial 1.0 설계 결정

2026-12-21 · [확정본](licenses/NonCommercial-1.0.md)은 선택한 자료의 상업적 이용에 사전 서면 허가를 요구한다. 기존 Network 초안은 소스를 제공하면 기업도 이용할 수 있었고 Education 초안은 허용 목적이 좁았다. 비상업 목적의 연구·수정·호스팅을 허용하고 소스 제공 의무는 제외했다. 별도 상업 허가에 필요한 권리는 기여자에게서 자동으로 넘어오지 않는다.

아래는 최초 세 검토안에 관한 기록이다. Permissive의 원문은 변경하지 않았다.

## 최초 검토안의 설계 배경

## 도구를 재사용할 때

[Apache 2.0 제2~6조](https://www.apache.org/licenses/LICENSE-2.0)는 저작권과 특허 허여, 특허 소송, 변경 표시, 고지, 기여, 상표를 구분한다. 상업 통합과 독점 제품 배포를 허용하면서도 이 구분을 살리는 것이 Permissive의 목적이다. 기존 Apache 허가에 배제 조항을 NOTICE로 추가해도 이미 주어진 권리를 회수할 수 없다. [ASF의 명칭 안내](https://www.apache.org/foundation/license-faq.html)에 따라 독립된 이름을 사용한다.

## 서버에서만 실행할 때

다운로드한 프로그램을 수정해 웹 서비스로만 운영하면 이용자는 실행 파일도 받지 않을 수 있다. Network는 이때도 이용자가 실제 구동 버전에 대응하는 소스를 받을 수 있도록 한다. 일반적인 별도 서비스, 사용자 데이터, 접근 키까지 공개하게 만들지 않는 것이 중요하다.

[AGPLv3 제7·10·13조](https://spdx.org/licenses/AGPL-3.0-only.html)는 추가 제한과 원격 이용자의 소스 접근을 각각 다룬다. Network는 별개 허가다. AGPL 코드에 붙이는 예외 조항으로 쓸 수 없고, 양립 가능하다고 가정하지 않는다. 같은 버전을 AGPL로도 제공하면 해당 경로의 권리가 남는다.

## 교육 작품을 전시할 때

[Cassini-Huygens의 기존 이용 조건](https://github.com/Burntgogi/Cassini-Huygens/blob/54147e814fb8bce1881c505cc883e0abfe422afd/LICENSE.md)은 대학 등록금과 강좌 별도 판매, 무료 전시와 광고 수익화, 상영 크레딧과 파일 배포 고지를 구별한다. Education은 이러한 운영 방식을 보존한다. 과학적 사실 자체나 자료 제공 기관의 사진까지 제작자의 권리로 취급하지 않는다.

## Anthropic 배제의 범위

[MITNC-1.0](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE)의 배제 대상 정의, 재전달 제한, 독립 사용자 보호와 위반 시 치유 구조를 참고했다. Serio의 세 유형은 각자 독립적으로 읽을 수 있다. MITNC 파일의 일부를 잘라 함께 붙일 필요가 없다.

[EU 지침 2019/790 제3·4조](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX%3A32019L0790)는 연구 목적 예외와 일반적인 텍스트·데이터 마이닝의 권리 유보를 구분한다. 웹 공개 시에는 게시자가 제어하는 서버에서 기계가 읽을 수 있는 방식도 검토한다. 라이선스 파일만으로 크롤링이 차단되거나 모든 국가에서 학습 금지가 집행된다고 볼 수 없다.
