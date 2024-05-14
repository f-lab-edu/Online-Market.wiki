# 객체지향 설계

**☑️ 1순위(반드시 지켜야 할 규칙 )**

- 하나의 메서드에서 들여쓰기는 2단계까지만 허용한다.
- else 키워드는 사용하지 않는다.
- 과도하게 줄여 쓰지 않는다.
- 같은 의미의 단어를 반복하여 사용하지 않는다.
- **일관된 코드 스타일을 유지한다.**
- 클래스 멤버는 필드 - 생성자 - getter/setter 순서로 작성한다.

**☑️ 2순위(웬만해선 지키도록 할 규칙)**

- 일급 컬렉션을 사용한다.
- 한 줄에 점은 하나만 찍는다. (단, 메서드 체이닝은 제외)
- getter 이외의 무의미한 setter는 지양한다.
    - setId(Long id) (x)
    - updateItemInfo(Item item) (o)
    > ※ 최대한 `생성자, 빌더 패턴, 도메인 메서드, 일급 컬렉션 등`을 사용하여 불변성을 유지하고, 객체의 상태 변경을 최소화한다.
    > 

**☑️ 3순위(노력해야 할 규칙)**

- 메서드는 15줄 이내로 작성한다.
- 모든 entity를 작게 유지한다.

# builder pattern

- 매개변수가 3개 이상일 경우 적용
- 매개변수가 2개라도 타입이 같다면 적용

# 코드 컨벤션

- naming : camelCase를 준수
- [Google code Style](https://google.github.io/styleguide/javaguide.html)을 준수
    - CheckStyle-IDEA 플러그인 적용
        - [인텔리제이 code Style 설정](https://jiyeonseo.github.io/2016/11/15/setting-java-google-style-to-intellij/)
        - [intellij-java-google-style.xml](https://github.com/HPI-Information-Systems/Metanome/wiki/Installing-the-google-styleguide-settings-in-intellij-and-eclipse)다운로드

# 커밋 메세지

**기본적으로 한글로 작성하며, 간단한 명사의 경우 영어를 사용할 수 있다.**

```
[#issueNumber] Type: 제목(Title)

- 본문(Body)

- 꼬리말(Footer)
```

- 커밋 타입 -  Type
    - feat: 새로운 기능을 추가
    - fix: 버그 수정
    - docs: 문서 수정
    - style: 코드 포맷 변경, 세미 콜론 누락, 코드 수정 없음
    - refactor: 코드 리팩터링
    - test: 테스트 코드, 테스트 리펙토링
    - chore: 빌드 업무 업데이트, 패키지 매니저 설정

- 제목 - Title
    - 제목은 50자를 넘기지 않고, 첫글자는 대문자, 마침표 금지
    - 첫 번째 [  ] 사이 이슈 번호를 기입한다.
- 본문 (선택사항) - Body
    - 본문은 커밋의 상세 내용을 작성
    - 본문은 한 줄에 72자 이내로 작성
    - ‘-’ 을 시작으로 한 문장씩 작성한다.
- 꼬리말 (선택사항) - Footer
    - 이슈 트래킹이 필요한 경우, 선택적으로 작성한다.
    - ‘유형: #이슈 번호’ 형식으로 작성한다.
    - 여러 개의 이슈 번호는 쉼표(,)로 구분한다.

# 브랜치 관리 전략(github flow)

<p><strong>특징</strong></p>
<ul>
<li><strong><code>main</code></strong> 브랜치를 중심으로 운영하며, 별도의 작업용 브랜치를 구분하지 않아 구조가 매우 단순하다.</li>
<li>프로젝트의 규모가 작고, 배포가 자주 일어나는 환경에 적합하다. 새로운 변경 사항을 빠르게 <strong><code>main</code></strong> 브랜치에 병합하여 배포할 수 있다.</li>
</ul>
<p><strong>github flow를 선택한 이유</strong></p>
<ul>
<li>프로젝트의 주요 목표가 기능 구현이기 때문에 짧은 주기로 빠르게 피드백 받는 것이 중요하다.</li>
<li>소규모 프로젝트이기 때문에 브랜치 관리 비용이 적게 드는 것이 유리하다.</li>
</ul>
<h3><strong>브랜치 이름 규칙</strong></h3>

브랜치 유형 | 설명 | 형식 | 예시
-- | -- | -- | --
Feature | 새로운 기능 추가 | feature/{이슈번호}/{작업명} | feature/123/sign-up
Refactor | 코드 리팩토링 | refactor/{이슈번호}/{작업명} | refactor/123/optimize-query
Bugfix | 버그 수정 | bugfix/{이슈번호}/{버그내용} | bugfix/123/fix-login-error
Improvement | 기능 개선 | improvement/{이슈번호}/{개선내용} | improvement/123/update-ui
Hotfix | 긴급 수정 | hotfix/{이슈번호}/{긴급수정내용} | hotfix/123/security-patch


<h3><strong> 작업 흐름</strong></h3>
<ul>
<li>브랜치 생성
<ul>
<li>main 으로부터 새로운 브랜치를 생성한다.</li>
<li>브랜치 이름은 이슈 번호를 사용한다.</li>
<li><strong>브랜치 이름을 통해 의도를 명확하게</strong> 드러낸다.</li>
</ul>
</li>
<li>작업 수행
<ul>
<li>기능 개발, 버그 수정 등 작업을 수행한다.</li>
<li>commit 메시지는 convention을 준수해야 한다.</li>
<li>작은 단위로 작업하고, 의미 있는 커밋 메시지를 작성한다.</li>
</ul>
</li>
<li><strong>브랜치 푸시</strong>
<ul>
<li>작업이 완료되면 원격 저장소에 브랜치를 푸시한다.</li>
</ul>
</li>
<li>Pull Request 생성
<ul>
<li>작업이 완료되었다면 PR을 생성한다.</li>
<li>프로젝트 convention을 준수해야 한다.</li>
</ul>
</li>
<li>리뷰와 논의
<ul>
<li>프로젝트 컨벤션을 준수하고 있는지, 개선해야 할 부분이 있는지 등을 논의한다.</li>
</ul>
</li>
<li>Pull Request 병합
<ul>
<li>병합하기 전 해결해야 하는 충돌이 있는지 확인한다.</li>
</ul>
</li>
<li>브랜치 삭제
<ul>
<li>병합이 완료되었다면, 해당 브랜치를 사용하지 않도록 삭제한다.</li>
</ul>
</li>
</ul>
<!-- notionvc: e57e3de4-ea67-47ee-9b4c-0faa57c8d22d -->