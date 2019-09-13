명령 프롭프트 (cmd) 창을 엽니다.

아래 처럼 치고 엔터

C:\Windows\Microsoft.NET\Framework64\v2.0.50727\ldr64 query

그럼 이런 값이 나오는데
Current status is: 0x0000000?  >>  ? 값은 0 또는 1 이다.

끝에 (?) 가 0 이면 아래 처럼 치고 엔터

C:\Windows\Microsoft.NET\Framework64\v2.0.50727\ldr64 set64 

끝에 (?) 가 1 이면 아래 처럼 치고 엔터

C:\Windows\Microsoft.NET\Framework64\v2.0.50727\ldr64 SetWow