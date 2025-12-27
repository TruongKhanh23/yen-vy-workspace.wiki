Chạy Command Prompt (Run as Administrator):
`icacls "C:\path\to\important.txt" /deny Users:(W,M,D)`

Gỡ chặn khi cần
`icacls "C:\path\to\important.txt" /remove:d Users`

✅ Cách đúng để bảo vệ .gitignore mà Git vẫn hoạt động
🔥 CÁCH KHUYẾN NGHỊ (Best Practice)

❌ Không dùng Deny cho .gitignore

Thay vào đó:

✔️ Chỉ dùng Read-only attribute

`attrib +R .gitignore`

`attrib +R "C:\path\to\file.ext"`


✅ Kết quả:

Người dùng không sửa được bằng editor thường

Git vẫn đọc bình thường

.gitignore hoạt động đúng

📌 Muốn sửa lại:

`attrib -R .gitignore`
attrib -R "C:\path\to\file.ext"