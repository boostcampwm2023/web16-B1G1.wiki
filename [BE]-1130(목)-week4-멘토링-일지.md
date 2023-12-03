### ✔️ 아젠다 및 질문

- 새로운 기능 개발, 어떤 것이 좋을지
- 부하테스트는 어떻게 진행하면 될지
- 로그는 어느 정도 단위로 남기는 것이 좋을지 🙏🏻
- cors 관련 배포 버전 설정
    - 현재 credentials true, origin에 www.별글.site, 개발용으로 localhost도 추가
    - 쿠키 httponly true, sameSite none, secure true
- 리팩토링 vs 추가 기능 고안 및 구현

### ✔️ 멘토링 내용

- 지금 한거
    - 회원 기능, 게시글 기능
    - 이미지 업로드
    - 트랜잭션 수정
    - 쿼리 최적화
    - 로깅
        - Interceptor로 구현
    - 배포: HTTPS, CI/CD
    - 검색기능
- 앞으로 할거?
    - 로그 모니터링? 엘라스틱서치?
        - elasticsearch(ELK)로 쌓을수도 있음
        - AWS cloudwatch
        - 로깅은 어느정도 수준까지?
            - ex. 쇼핑몰에서 주문결재처럼 중요한 기능 → 모든 기능 다남김 (쿼리로그까지)
            - 나머지 덜 중요한건 안남
            - 피노로거(pino) → **req, res** 로그가 다 남음
            - 에러 로깅은 꼼꼼히
    - ~~DB 캐싱? redis~~ → 금방함 해도좋음
    - 부하테스트 → ㄱㅊㄱㅊ
        - artillery, k6 쓰심 → 근데 돈 많이듬(클라우드 요금) ㅋ 
        로컬에서 돌리는것도?
            - artillery는 ECS로 서버 24개 올리고 요청 3000개 정도,,
            - 팀원들 PC 각각 돌려서 쏴보거나..
            - k6에서 VO?를 많이 올리는것도 한계가 있다~
        - 목적: 현재 유저가 몇명인데 이만큼을 버틸수 있냐? 이걸 확인
            - 피크 칠 때 동접자 수가 ~명일 때, 병목이 어디서 발생하냐 등
        - DB를 오토스케일링되는 클라우드서비스로 이용하셨는데 오토스케일링에서 최소 스케일을 몇으로 잡을지? 를 결정하는 문제 → 업스케일링 하는데도 시간이 들기 때문에 미리 최소치를 정해놓는 것
    - Worker 모듈 → 아직 사용한 케이스를 보지 못하심
    - production환경에서는 cors origin에 [[localhost](http://localhost/)](http://localhost) 뺌, sameSite는
    - AI CLOVA API.. → 써보면 막 엄청난 것은 없지만 경험해보는것도 나쁘진 않음
    - 1주정도 남은 시점에서 딱 떠오르는 새로 구현할만한 기능이 없다 → 리팩토링 vs 테스트코드 vs 새로운 기능
        - 테스트코드 ㄱㅊ 커버리지를 올린다거나..
    - backoffice용 API (= 어드민용 API) 는 어떤지
        - 통계, 전체 글 보기, 회원 보기, 회원 관리, 게시글 하나씩 확인.. 대시보드
        - react좀 공부하는거? 나쁘지 않음 → 관리자 페이지를 만들어 볼까?
            - react-admin
    - SWC 적용해봐도 좋
        - 해봤는데 Yarn Berry 모노레포에서 적용하기가 만만치않..
    - Logger, Exception Filter, Guard 이런거 빠진거 있으면 꼼꼼히 적용
    - 코드 리팩토링 → 하고싶으면 계속 코드를 읽어볼 것
    - Docker 이미지 최적화
        - 멀티 스테이지 빌드
        - build 후 prod 버전에서 필요없는 거 빼기
            - dist, node_modules(의존성), .env 정도만 들어가게
        - tsconfig.ts에서 “`strictNullChecks`"옵션을 true로 놓고 검토 → null이 발생할 수 있는 곳 검사
            - findOne 같은 것도 원래는 Entity 타입만 써도됐었는데 저 옵션 true로 하면 null | Entity 이런식으로 해야해서. 컴파일단에서 에러잡기 더 수월해짐