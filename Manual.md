### 환경:
* 한글 POE ``전체 창`` 또는 ``창 모드``

### 사용:
* 인게임 아이템 위에서 Ctrl+C 하면 검색창이 뜹니다.
* (이 프로그램의 [다운로드 및 실행 방법](https://github.com/phiDelPark/PoeTradeSearch/wiki/How-to-run-a-program))

### 종료:
* 트레이 아이콘을 우클릭 하시면 됩니다.

### 시세:
* 시세를 좌클릭하면 재검색하며 우클릭하면 자세히 봅니다.
* 간략시세 정보 (총수.  최소값 ~ 최대값 = 많은[수] 1 ~ 2위)

### 단축키:
* 단축키나 창고휠 이동 기능을 사용하려면 ``관리자 모드``로 실행하세요.
* ``관리자 모드``는 실행 파일에서 우클릭 ``관리자로 실행 하기``를 선택합니다.
* (단축키 정보는 데이터 폴더 설정 파일 Config.txt 를 참고하세요 )

### 창고휠:
* 창고휠 기능을 사용하시려면 설정 파일 Config.txt 를 엽니다.
* ``"ctrl_wheel":false``를 ``"ctrl_wheel":true``로 바꿔줍니다.
* ``관리자 모드``로 실행 후 인게임 창고를 열고 ``ctrl + wheel``로 사용합니다.

### 그외 옵션들:
        "league":"Standard",        // 리그 선택 ["Metamorph", "Hardcore Metamorph", "Standard", "Hardcore"]
        "server":"ko",              // 기본 검색 서버 ["ko", "en"]
        "server_timeout":5,         // 서버 접속 대기 시간 (초) 인터넷이 느리면 더 올려 시간 초과를 방지
        "server_redirect":false,    // 일부 환경에서 서버 데이터를 못받아와 거래소 접속이 안되는 경우 사용
        "search_by_type":false,     // 기본 검색시 이름이 아닌 유형으로 검색 (매직 레어 장비 한정) [true, false]
        "search_before_day":7,      // 검색시 해당일 전 날로 검색 [0, 1, 3, 7, 14] 값 중에서 선택
        "search_price_min":0,       // 시세 검색 최소 값 (단위는 카오스 오브입니다, 0 은 모두 검색)
        "search_price_count":20,    // 시세 검색 목록 수 (20의 배수이고 최대 80, 수가 많을수록 느려짐)
        "auto_check_unique":true,   // 유니크 아이템은 기본적으로 옵션 모두 선택 [true, false]
        "auto_select_pseudo":true,  // 유사 옵션으로 검색이 가능하면 유사로 자동 선택 [true, false]
        "auto_select_corrupt":"",   // 기본 검색시 선택한 타락 옵션으로 검색 ["all", "no", "yes"]
        "check_updates":true,       // 시작시 최신 버전 체크 [true, false]
        "ctrl_wheel":false          // 창고 Ctrl+Wheel 이동 (전체 위치에서 가능), 기본 지원되어 꺼둠 [true, false]