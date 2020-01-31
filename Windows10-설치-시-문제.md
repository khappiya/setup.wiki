#### 블루스크린(BSOD) 등 문제 발생 시

BIOS 업데이트 확인\
RAM, HDD 확인 

#### GPT 파티션 에러 발생 시

참고: https://extrememanual.net/11061

> Shift+F10

`diskpart`\
`list disk`\
`select disk 0`\
`clean`\
`convert gpt`\
`exit`\
`chkdsk D: /f`