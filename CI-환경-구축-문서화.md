# 1. CI 파일
- Github Actions를 활용환 CI 환경 구성
```
name: Java CI with Gradle

on: [push, pull_request]


permissions:
  contents: read

jobs:
  build:

    runs-on: ubuntu-latest

    steps:
      - name : Checkout Service Code
        uses: actions/checkout@v3

      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'corretto'

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      - name: Test with Gradle
        run: ./gradlew test
```

# 2. 환경 구성 순서
## 1. ci.yml을 생성하여 Workflow 설정 파일을 만들고 ".github/workflows" 디렉토리를 만들어 저장
<img width="1688" alt="image" src="https://github.com/YBE-Team-Cook/Community/assets/114489245/8993c983-4f86-487f-85f1-c90412eda037">

## 2. Workflow 작성
#### 1. Workflow 이름 작성 : Java CI with Gradle
#### 2. Event 작성 : 모든 브랜치에서 push,pull_request 실행 시 발생
<img width="521" alt="image" src="https://github.com/YBE-Team-Cook/Community/assets/114489245/90f0db25-d3ca-4fd6-9be8-3b98b94ff781">

#### 3. jobs/step 작성
1) job을 수행하기 위한 OS 설정
<img width="412" alt="image" src="https://github.com/YBE-Team-Cook/Community/assets/114489245/978aa542-8cb3-4203-a4b0-32b6379d1cb8">

2) Checkout 진행 : Repository로부터 CI 수행 서버로 코드를 내려받는 Action
<img width="397" alt="image" src="https://github.com/YBE-Team-Cook/Community/assets/114489245/3df2c8f3-1645-45f4-a7a1-50144937feb9">

3) Set up JDK : jdk를 다운 받고 캐싱해주는 Action. JDK 17, coretto로 설정
<img width="415" alt="image" src="https://github.com/YBE-Team-Cook/Community/assets/114489245/4464e97f-91e9-4c4d-9d2a-df98fb367b01">

4) Grant execute permission for gradlew : gradlew를 실행할 수 있는 권한을 추가(리눅스의 명령어)
<img width="406" alt="image" src="https://github.com/YBE-Team-Cook/Community/assets/114489245/78b77dfb-4f96-4e7a-9a58-b77debd80eee">

5) Test with Gradle : Jacoco를 활용한 테스트 및 Gradle 실행
<img width="411" alt="image" src="https://github.com/YBE-Team-Cook/Community/assets/114489245/f3f91425-aa5c-4ebd-a7a6-4851e1348f5f">


# 3. JaCoCo 설정

## 1. build.gradle 설정 코드
```
plugins {
    id 'jacoco'
}

jacocoTestReport{
    reports {
        html.required = true
        xml.required = false
        csv.required = false
        html.outputLocation = layout.buildDirectory.dir("jacocoHtml")
    }
    finalizedBy jacocoTestCoverageVerification
}

jacocoTestCoverageVerification {
    violationRules {
        rule{
            element = 'BUNDLE'

            limit {
                counter = 'INSTRUCTION'
                value = "COVEREDRATIO"
                minimum = 0.8
            }
        }
    }
}
```

## 2. 코드 커버리지 설정
- element: BUNDLE (전체 프로젝트 단위)
- counter: INSTRUCTION (바이트 코드 기준)
- minimum: 0.8<br>
  프로젝트 전체 코드의 바이트 코드를 기준으로 테스트 코드가 최소 0.8 이상의 비율로 테스팅 되어야 통과 되도록 설정


# 4. CI 환경 구성 결과

## 1. 성공 케이스

## 2. 실패 케이스
- Jacoco Testcoverage 미충족
<img width="1322" alt="image" src="https://github.com/YBE-Team-Cook/Community/assets/114489245/11e4b7cb-a26c-467f-8e16-884f25741326">
