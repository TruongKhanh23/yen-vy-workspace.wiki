Chạy Command Prompt (Run as Administrator):
icacls "C:\path\to\important.txt" /deny Users:(D)

Gỡ chặn khi cần
icacls "C:\path\to\important.txt" /remove:d Users