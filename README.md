# 전표 이미지 처리 — Java 21 / OpenCV

문서 외곽·회전·원근 보정, 표 수평·수직선 검출, 반복 인쇄를 제외한 빈 행 제거, 보이는 전표별 종이 분리를 수행합니다. 픽셀 처리는 Java OpenCV만 사용하며 OCR·GPU·외부 이미지 API를 사용하지 않습니다.

[Green House](https://github.com/sjw-space/green-house) 판매 전표 사진 등록에서 쓰는 이미지 보정 코어의 개발·검증 저장소입니다. **최신 코드는 green-house `backend/modules/slip-image-core`에서 관리합니다.** 이 저장소는 알고리즘 실험, 배치 비교 데모, 검증·성능 기록용으로 유지합니다.

<!-- TODO: 보정 전후 비교 예시 이미지 -->

## 참고할 문서

| 목적 | 문서 |
|---|---|
| 어떻게 동작하는지, 옵션·결과·한계, 검증·성능 | [동작·검증·성능](docs/PROCESSING.md) |
| Green House 최초 이식 기록 | [설치 가이드](docs/MONOREPO_INTEGRATION.md), [연동 가이드](docs/MIGRATION_GREEN_HOUSE.md) |

검증·성능 기록은 Windows에서 측정한 결과입니다.

## 최초 이식 기록

Green House에는 `scripts/install-green-house-module.sh`로 코어 소스·테스트와 Gradle·Docker 설정을 복사해 Gradle 하위 모듈로 이식했습니다. 이후 코어 변경은 green-house에서 직접 수정·검증하며, 이 저장소의 이식 스크립트를 다시 실행하지 않습니다. 당시 절차는 [설치 가이드](docs/MONOREPO_INTEGRATION.md)와 [연동 가이드](docs/MIGRATION_GREEN_HOUSE.md)에 남겨 둡니다.

## 저장소 구성

```text
slip-image-core/   공개 API·제한 실행기·OpenCV 구현·코어 테스트 (최신본은 green-house)
slip-image-demo/   개발 검증용 Spring Boot 서버·배치·갤러리
scripts/          최초 이식 도구
docs/             동작·검증·성능, 최초 이식 기록
```

코어는 Spring에 의존하지 않는 일반 JAR입니다. `kr.co.slip.api`가 호출 계약이며 `kr.co.slip.opencv.SlipProcessors.bounded()`를 싱글톤으로 등록합니다. worker·대기열 제한과 native 자원 해제는 코어에 들어 있고, 결과 PNG 저장·응답은 호스트가 담당합니다.

## 이 저장소에서 테스트·데모 실행

JDK 21이 필요합니다. Ubuntu에서는 다음을 실행합니다. Windows 빌드는 `mvnw.cmd`를 사용합니다.

```bash
bash mvnw test package

# 실제 사진은 Git에 포함되지 않으므로 별도로 준비
java -Xmx1200m -jar slip-image-demo/target/slip-image-processor-1.0.0.jar \
  --batch /path/to/photos /path/to/results \
  --workers=1 --queue-capacity=1 --output-mode=REVIEW

# 개발용 HTTP 서버: 기본 127.0.0.1:8080
java -Xmx1200m -jar slip-image-demo/target/slip-image-processor-1.0.0.jar
```

배치 결과는 출력 폴더의 `index.html`에서 비교하고, `summary.json`에서 파일별 결과를 확인합니다. 파일별 수동 회전은 `rotation-overrides.example.json` 형식의 JSON을 배치 출력 경로 다음 인수로 전달합니다.

개발용 HTTP 호출 예시:

```bash
curl -f http://127.0.0.1:8080/api/slips/process \
  -F 'file=@/path/to/photo.jpg' \
  -F 'maxDimension=2200' -F 'rotationDegrees=-1' \
  -F 'outputMode=REVIEW' -o result.zip
```

빈 행을 실제 제거한 결과는 `table-XX-compacted.png`, 전표별 분리 결과는 `paper-XX.png`입니다. `01-corrected.png`는 전체 보정 사진입니다. 자동 정방향·빈 행 판정·종이 분리는 휴리스틱이므로 중요한 전표는 원본과 REVIEW 결과를 비교합니다.


## 작업 규칙

- 작업은 `feature/*`, `fix/*`, `docs/*`, `chore/*` 브랜치에서 하고 `main`으로 PR을 올린다.
- 커밋 메시지와 PR 제목은 `type: 한국어 요약` 형식이다. type은 `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`를 쓴다.
- 모든 PR은 merge commit으로 머지한다(squash·rebase는 저장소 설정에서 꺼져 있다). 머지 커밋 제목은 `PR 제목 (#번호)`, 본문은 PR 본문으로 자동 입력되며, PR 본문은 `.github/pull_request_template.md` 항목을 채운다. 머지 커밋 본문에는 `## 검증` 이전까지만 남긴다. CLI에서는 GMS `scripts/merge-pr.sh <저장소> <번호>`로 머지하고, 웹에서 머지하면 본문 입력칸에서 `## 검증` 이하를 지운다.
