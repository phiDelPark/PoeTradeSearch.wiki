## 최신 POE 데이터를 직접 교체하는법

**PoeTradeSearchData/**<br>
 --- csv/<br>
 --- --- en/<br>
 --- --- ---  BaseItemTypes.csv<br>
 --- --- ---  Prophecies.csv<br>
 --- --- ---  Words.csv<br>
 --- ---  ko/<br>
 --- --- ---  BaseItemTypes.csv<br>
 --- --- ---  Prophecies.csv<br>
 --- --- ---  Words.csv<br>

위와 같이 PoeTradeSearchData 폴더에 POE 데이터 CSV 파일을 넣고 준비한다.<br>
준비가 끝나면 cmd 창을열고 아래 처럼 인수를 넣고 PoeTradeSearch 를 실행한다.

`PoeTradeSearch.exe -CreateDatabase`

최신 데이터가 필요할때는 이런식으로 최신 데이터를 다시 만들어주면 된다.<br>
(최신 데이터 교체 후 버전 체크를 위해 [Config.txt > data_version] 에 POE 버전을 써주자)

## 최신 POE 데이터 CSV 파일을 얻는법 (작성중...)