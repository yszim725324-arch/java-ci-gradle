# Java CI/CD Gradle 실습

Java_CICD_Gradle.pdf 기준 Level 1. 저장소명은 java-ci-gradle이며 PDF 프로젝트명 java-ci-lab을 유지합니다.
Java25, Gradle9.9.2 Wrapper, JUnit6.0.2, Commons Lang3 3.18.0, Checkstyle14.3.0, JaCoCo0.8.14.

## 실행
JDK25를 설치하고 JAVA_HOME을 해당 JDK로 설정한 후 프로젝트 루트에서 실행합니다.
```powershell
.\gradlew.bat --version
.\gradlew.bat clean build
.\gradlew.bat run
.\gradlew.bat installDist
.\build\install\java-ci-lab\bin\java-ci-lab.bat
```
Linux/macOS는 `./gradlew` 사용. build/reports/tests/test/index.html, build/reports/checkstyle,
build/reports/jacoco/test/html/index.html에 보고서가 생성됩니다.

## 단계와 실패 실습
1. PDF21~27: manual/Main.java의 javac/java/javap, Wrapper, 타입 오류 검출.
2. 28~37: Calculator 사칙연산, JUnit5개, 0나눗셈 예외. add를 a-b로 바꾸면 기능 테스트 실패.
3. 38~48: Commons Lang 및 PDF의6개 Checkstyle 규칙. 미사용 import에서 빌드 실패.
4. 49~57: Calculator LINE/BRANCH 각각80% 강제. 예외 테스트 임시 생략 시 나머지4개 PASS, branch50%여서 빌드 실패. 테스트 복구 후 통과.
5. 58~67: JAR/Distribution 검증. v1.0.0 tag → 검증·ZIP artifact → needs build → GitHub Release.

실패와 수정은 실제 별도 커밋/CI 기록으로 남깁니다. 최종 테스트는5개 모두 유지합니다.
CI가 검증된 ZIP을 Release job에 전달하므로 게시 단계에서 다시 빌드하지 않습니다.
Wrapper는 SHA256을 고정합니다. 강의자료 원본은 재배포하지 않습니다.
실행 링크와 증거는 완료 후 VALIDATION.md에 기록합니다.
