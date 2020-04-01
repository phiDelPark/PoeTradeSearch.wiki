![PoeTradeSearch](https://user-images.githubusercontent.com/19373494/72129641-60409400-33ba-11ea-8632-86c8f4cfdc70.jpg)

### 프로그램 빨강 박스 설명:
 1. 현재 리그 (리그 변경은 아래 옵션 파일 참고)
 2. 아이템 이름 (클릭시 ``한/영 전환`` 혹은 아이템 유형으로 검색)
 3. 선택 가능한 옵션 유형
 4. 저항의 경우 체크시 총 저항 옵션으로 변경 (다중 선택시 합산)
 5. 체크된 옵션을 적용해 같이 검색 (설정 파일에 설정된 일부 옵션은 자동 선택됨)
 6. 레벨, 퀄리티, 소켓등 그외 옵션 검색 (값=[최소][최대], 레벨=템레벨,잼레벨,맵티어)
 7. 현재 시세 표시 (총수.  최소값 ~ 최대값 = 많은[수] 1 ~ 2위, 좌클릭 재검색, 우클릭 자세히)<br>
 -. 무기의 경우 이름 아래 ``DPS`` 가 출력됩니다.<br>
 -. 이름을 영문으로 하면 ``영국 서버`` 한글로 하면 ``한국 서버``에서 검색합니다.<br>

### 환경:
* 한글/영문 POE ``창 모드``

### 사용:
* 인게임 아이템 위에서 Ctrl+C 하면 검색창이 뜹니다.
* (이 프로그램의 다운로드 및 실행 방법 [더 자세히 보기↗](https://github.com/phiDelPark/PoeTradeSearch/wiki/How-to-run-a-program))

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
        "league":"Standard",       // 리그 선택 ["Metamorph", "Hardcore Metamorph"]
        "server":"ko",             // 기본 검색 서버 (이름도 설정에 따름) ["ko", "en", "auto"]
        "search_by_type":false,    // 기본 검색시 이름이 아닌 유형으로 검색 [true, false]
        "search_before_day":7,     // 해당일 전 날로 검색 [0, 1, 3, 7, 14] 값 중에서 선택
        "search_price_min":0,      // 검색 최소 값 (단위는 카오스 오브입니다, 0 은 모두 검색)
        "search_price_count":20,   // 검색 목록 수 (20의 배수이고 최대 80, 수가 많을수록 느려짐)
        "auto_price_search":false, // 시세 자동 검색 (주의, 현재 정책이 바뀌어 당분간 사용중지 요망)
        "auto_check_unique":true,  // 유니크 아이템은 기본적으로 옵션 모두 선택 [true, false]
        "auto_check_totalres":true,// 저항 옵션의 경우 총 합산 검색 자동 체크 [true, false]
        "auto_select_pseudo":true, // 유사 옵션이 가능하면 유사로 자동 선택 [true, false]
        "auto_select_corrupt":"",  // 검색시 선택한 타락 옵션으로 검색 ["all", "no", "yes"]
        "auto_select_bytype":"",   // 아이템 유형 검색 (예: "Weapons,Armours,Rings,Amulets,Belts")
        "check_updates":true,      // 시작시 최신 버전 체크 [true, false]
        "ctrl_wheel":false         // 창고 Ctrl+Wheel 이동 (전체 위치에서 가능) [true, false]