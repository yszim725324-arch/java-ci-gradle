# 실제 검증 결과

검증일2026-12-07 (Asia/Seoul). Temurin25.0.5.1, Gradle9.9.2.

| Level | 로컬 결과 | 실제 CI 성공 | 의도적 실패 |
|---|---|---|---|
| 1 | javac/java/javap, Wrapper, compile/run/build PASS | [성공](https://github.com/yszim725324-arch/java-ci-gradle/actions/runs/47713805339) | [타입오류 검출](https://github.com/yszim725324-arch/java-ci-gradle/actions/runs/47713805414) |
| 2 | JUnit5개 PASS, 나눗셈0 예외 확인 | [성공](https://github.com/yszim725324-arch/java-ci-gradle/actions/runs/47713888837) | [add를a-b로변조, 테스트FAIL](https://github.com/yszim725324-arch/java-ci-gradle/actions/runs/47713892340) |
| 3 | Commons Lang실행Calculator/5, 의존성조회, Checkstyle main/test PASS | [성공](https://github.com/yszim725324-arch/java-ci-gradle/actions/runs/47713974653) | [미사용import 위반](https://github.com/yszim725324-arch/java-ci-gradle/actions/runs/47713978313) |
| 4 | JUnit5 PASS, Calculator LINE/BRANCH100%, 기준각80%통과 | [성공](https://github.com/yszim725324-arch/java-ci-gradle/actions/runs/47714050527) | [JUnit4 PASS하지만branch50%여서gateFAIL](https://github.com/yszim725324-arch/java-ci-gradle/actions/runs/47714054839) |
| 5 | JAR내용검사, installDist실행, distZip생성 PASS | [성공](https://github.com/yszim725324-arch/java-ci-gradle/actions/runs/47714086751) | 앞선실패 모두수정, 검증기준유지 |

## 실패 수정
각 실패는 실제로 커밋하고 푸시했으며 다음수정커밋에서 동일검사를통과했습니다.
복구성공: [L1](https://github.com/yszim725324-arch/java-ci-gradle/actions/runs/47713807608), [L2](https://github.com/yszim725324-arch/java-ci-gradle/actions/runs/47713895405), [L3](https://github.com/yszim725324-arch/java-ci-gradle/actions/runs/47713981754), [L4](https://github.com/yszim725324-arch/java-ci-gradle/actions/runs/47714057895).
예외테스트는 최종5개에 모두포함되며 커버리지기준을낮추지않았습니다.
quality-reports artifact에JUnit/Checkstyle/JaCoCo HTML/XML보고서가저장됩니다(보관7일).

## Release 실제 검증
- [태그기반Release workflow 성공](https://github.com/yszim725324-arch/java-ci-gradle/actions/runs/47714136365): build성공후needs:build release실행.
- [v1.0.0 Release](https://github.com/yszim725324-arch/java-ci-gradle/releases/tag/v1.0.0).
- 첨부파일java-ci-lab-1.0.0.zip(641320바이트)을공개Release에서다시다운로드해SHA256을대조했습니다.
- SHA256: `53554e01a0ea22e1287fb7a9b05cd467d03cddb22594473ba232a824ee0a6918`.
- 압축해제후Temurin25에서bin/java-ci-lab.bat실행 → `Calculator`와`5`, exit0.
- 배포파일에실행스크립트·프로젝트JAR·commons-lang3가포함됨. JDK는별도설치필요.

## PDF와의 차이
원격저장소명만사용자지정java-ci-gradle, 내부프로젝트명java-ci-lab은PDF유지.
Wrapper배포파일체크섬고정과소스UTF-8명시를추가했습니다. 기능·품질기준·버전은자료대로유지했습니다.
