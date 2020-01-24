## 최신 POE 데이터를 직접 교체하는법

**PoeTradeSearchData/**<br>
 --- csv/<br>
 --- --- en/<br>
 --- --- ---  BaseItemTypes.csv<br>
 --- --- ---  MonsterVarieties.csv<br>
 --- --- ---  Prophecies.csv<br>
 --- --- ---  Words.csv<br>
 --- ---  ko/<br>
 --- --- ---  BaseItemTypes.csv<br>
 --- --- ---  MonsterVarieties.csv<br>
 --- --- ---  Prophecies.csv<br>
 --- --- ---  Words.csv<br>

위와 같이 PoeTradeSearchData 폴더에 최신 POE 데이터 CSV 파일을 넣고 준비한다.<br>
준비가 끝나면 cmd 창을열고 아래 처럼 인수를 넣고 PoeTradeSearch 를 실행한다.

`PoeTradeSearch.exe -CreateDatabase`

최신 데이터가 필요할때는 이런식으로 최신 데이터를 다시 만들어주면 된다.<br>
(최신 데이터 교체 후 [Parser.txt > version] 체크를 위해 POE 버전을 적어놓으면 된다)<br>
(참고로 [Parser.txt > version] 은 "0.1.2.3" 과 같은 형식으로 써야하며 숫자만 지원한다)<br>
<br>

## 최신 POE 데이터 CSV 파일을 얻는법 (작성중...)
CSV 추출: [VisualGGPK.exe](https://github.com/MuxaJIbI4/libggpk)