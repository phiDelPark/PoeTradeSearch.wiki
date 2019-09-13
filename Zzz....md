“This application could not be started. 
Do you want to view information about this issue?”

이런 에러가 뜰때?

명령 프롬프트 (cmd) 창을 엽니다. (관리자 모드로 실행 필수)

아래 처럼 치고 엔터

C:\Windows\Microsoft.NET\Framework64\v2.0.50727\ldr64 query

그럼 아래와 같은 값이 나오는데...

Current status is: 0x0000000[?]    >>>    [?] 값은 0 또는 1 이다.

-------------------------------------------------------------

끝에 [?] 가 0 이면 아래 처럼 치고 엔터

C:\Windows\Microsoft.NET\Framework64\v2.0.50727\ldr64 set64 

끝에 [?] 가 1 이면 아래 처럼 치고 엔터

C:\Windows\Microsoft.NET\Framework64\v2.0.50727\ldr64 SetWow

-------------------------------------------------------------

출처: [Have I lost My Mind! “This application could not be started...”](https://digitalbamboo.wordpress.com/2015/07/21/have-i-lost-my-mind-this-application-could-not-be-started-do-you-want-to-view-information-about-this-issue/)