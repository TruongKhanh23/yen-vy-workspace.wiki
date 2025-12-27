Chạy Command Prompt (Run as Administrator):
`icacls "C:\path\to\important.txt" /deny Users:(W,M,D)`

Gỡ chặn khi cần
`icacls "C:\path\to\important.txt" /remove:d Users`