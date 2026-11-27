# AWS 3-Tier 문서 관리 시스템 보안 검증

SK쉴더스 Cloud Security Lab에서 진행한 공공기관 문서 관리 실습의 공개 공유본이다. 로그인한 사용자가 배정된 사업에 XML 문서를 제출하고 자신이 제출한 문서를 조회하는 흐름을 구현했다. 기준일은 2026년 11월 27일이다.

## 진단 환경

```mermaid
flowchart TD
    D["진단 환경"] --> W["WEB · Apache"]
    W -->|"8081 경로"| A["WAS · 기본 앱"]
    W -->|"8082 경로"| B["WAS · 보안 적용 앱"]
    A --> DB["DB · MySQL"]
    B --> DB
```

8081과 8082는 WEB의 비교용 진입 포트다. 두 요청은 WAS의 Tomcat 8080에서 서로 다른 애플리케이션으로 전달된다.

| 구분 | 확인한 내용 | 근거와 범위 |
| --- | --- | --- |
| WEB | 두 포트에서 저장한 업로드 화면은 요청 경로 접두사에 해당하는 다섯 줄이 다르다. | 저장한 HTML 원문 대조 |
| 8081 | 담당자가 기존 앱의 XML 업로드 구현을 교체했다고 보고했다. | 교체 후 로드된 클래스와 전체 정보 노출 흐름은 미확인 |
| 8082 | 보관한 소스에는 외부 XML 접근 차단과 사업별 업로드 권한 검사가 있다. | 소스 검토. 새 서브넷에서의 재배포 검증은 별도 |
| 문서 목록 | 제출자 계정에서 표시된 문서가 다른 계정의 목록에서는 보이지 않았다고 보고됐다. | 제출자 화면과 사용자 실행 보고. 특정 문서에 대한 관찰 |

## 보안 검증

WEB에서 보낸 파일은 WAS에서 파싱한다. 8082 업로드 서블릿은 아래와 같이 XML 파서를 설정한다. 공개본에는 해당 부분만 발췌했다.

```java
factory.setFeature(XMLConstants.FEATURE_SECURE_PROCESSING, true);
factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
factory.setAttribute(XMLConstants.ACCESS_EXTERNAL_DTD, "");
factory.setAttribute(XMLConstants.ACCESS_EXTERNAL_SCHEMA, "");
factory.setXIncludeAware(false);
```

업로드와 내부 사업 조회는 각각 세션과 사업 접근 권한을 확인한다. 시연에서는 동일 계정으로 정상 XML 제출과 DOCTYPE 정책의 응답을 기록하고, 다른 계정의 문서 목록은 별도로 대조한다. 기존 실행 기록과 시연 당일 재검증 결과는 구분한다.

- [정상 XML 예시](report-normal.xml)
- [외부 주소 없이 DOCTYPE 정책을 확인하는 입력](doctype-policy.xml)
- [로그인 비밀번호 해시 처리 소스](PasswordHasher.java)
- [서브넷 이관 점검 항목](MIGRATION.md)
