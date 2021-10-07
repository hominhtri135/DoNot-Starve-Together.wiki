[Hướng dẫn sử dụng BOT Discord Thông Báo DST](https://github.com/hominhtri135/DoNot-Starve-Together/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%AD-d%E1%BB%A5ng-BOT-Discord-Th%C3%B4ng-B%C3%A1o-DST)

***
# **🚨Chú ý🚨**
Từ bản update nhân vật Wanda cho đến nay, chức năng Download mod bằng cách ghi vào file `dedicated_server_mods_setup.lua` hoạt động không ổn định, thường xuyên bị thiếu Mod. Lỗi có thể đến từ bản cập nhật hoặc liên quan đến đường truyền mạng với tình trạng đứt cáp hiện nay, nếu ai đang bị lỗi trên thì làm như sau:
- Cách khắc phục hiện tại là sử dụng chức năng Copy mod (chọn 8 -> 2 trong script)
  > Chức năng này sẽ copy Mod từ game `Don't Starve Together` sang `Dedi Server`

  > (Nếu ai sử dụng SteamCMD thì cần đổi đường dẫn cài Mod sang nơi cài đặt của game `Don't Starve Together` bằng cách chọn 8 -> 3 trong Script trước sau đó chọn 8 -> 3 để đổi chế độ Mod sang Copy)
- Các lưu ý khi sử dụng cách này:
  1. Hãy đảm bảo rằng đã đăng ký hết Mod có trong World đang chạy, nếu không sẽ bị thiếu Mod
  2. Khi Mod có update mới, cần phải vào game để update Mod, sau khi update Mod xong cần tắt Server và chạy lại Script

- Ai biết cách fix lỗi Download thiếu Mod bằng cách ghi vào file `dedicated_server_mods_setup.lua` thì chia sẽ với mình nha, Discord [Minh Trí](https://discordapp.com/users/372270057495199754)
***

# Hướng dẫn tạo Server Dedicated bằng Script | Windows

Với Script này sẽ hỗ trợ bạn tự động cài đặt không lo bị thiếu Mod, chạy Server chỉ bằng vài cú Click chuột, hỗ trợ chạy lại Server khi bị Crash, hỗ trợ SteamCMD và các chức năng khác, các bước thực hiện bạn đọc hướng dẫn bên dưới nhé!

Nếu Script có lỗi, liên hệ Discord [Minh Trí](https://discordapp.com/users/372270057495199754)
***
**Mục Lục:**

I. [Cài đặt Don't Starve Together Dedicated Server](#i-cài-đặt-dont-starve-together-dedicated-server-steam-tool)

II. [Tải Script và các bước thiết lập](#ii-tải-script-và-các-bước-thiết-lập)

III. [Chạy Server Dedicated](#iii-chạy-server-dedicated)

IV. [Các chức năng của Script](#iv-các-chức-năng-của-script)

V. 💡 [Q&A](#v--qa)

VI. [SteamCMD](#vi-steamcmd)

## I. Cài đặt Don't Starve Together Dedicated Server (Steam Tool)
- Vào `Thư Viện` trong Steam
- Kích hoạt bộ lọc `Công Cụ`

  ![1  thư viện](https://user-images.githubusercontent.com/57210639/132952897-fd9231a9-e97b-42d1-99f4-7ea74a72743b.png)
- Tìm kiếm `Don't Starve Together Dedicated Server` và Cài Đặt
  ![2  thư viện](https://user-images.githubusercontent.com/57210639/132952972-43e61c51-196f-4671-8de6-84586cf5cca8.png)

## II. Tải Script và các bước thiết lập
- Tải Script hỗ trợ tạo Server Dedicated mới nhất: **[TẠI ĐÂY](https://drive.google.com/u/0/uc?id=1ymtvmW4cipfQBNSORK3_1iX6UUY-4sCg&export=download)**

  ![image](https://user-images.githubusercontent.com/57210639/132953344-ef75dd0a-8660-413e-9a8a-13f2a6888a05.png)
- Đặt Script ngoài màn hình chính (Desktop) đễ tiện sử dụng
- Mở Script lên và thực hiện thực hiện theo các bước
### 1. Chọn thư mục `steamapps` nơi cài đặt `Don't Starve Together Dedicated Server`

![11](https://user-images.githubusercontent.com/57210639/132953557-f6bdf21f-f1ae-4c61-8801-308d0af5cc5e.png)

💁🏻‍♂️ Nếu bạn không biết mình đã cài đặt `Don't Starve Together Dedicated Server` ở đâu thì làm như sau:
- Truy cập vào Thư Viện Steam như ở [Bước 1](#i-cài-đặt-dont-starve-together-dedicated-server-steam-tool)
- Chọn vào biểu tượng Bánh Răng → Quản lý → Mở thư mục trên máy
  ![3](https://user-images.githubusercontent.com/57210639/132953651-56e05dfc-08d0-4336-800e-ce284cb8be98.png)
- Tại đây sẽ xác định được đường dẫn thư mục `steamapps`

  ![4](https://user-images.githubusercontent.com/57210639/132953655-9e9b1597-f3ff-4e56-973c-b54a0644ebd9.png)
   
### 2. Chọn thư mục chứa World đã tạo

![12](https://user-images.githubusercontent.com/57210639/132953788-53b7cc27-09f3-4a79-9fbf-3043e067d155.png)
   
💁🏻‍♂️ Nếu bạn không biết đường dẫn thư mục chứa World của mình ở đâu thì làm như sau:
- Trong Game, tại mục tạo World → chọn vào icon 📂
  ![5](https://user-images.githubusercontent.com/57210639/132954223-5d22be01-8dc7-49ce-a2fe-b329240e1b39.png)
- Tại đây sẽ xác định được đường dẫn thư mục chứa World bạn cần

  ![6](https://user-images.githubusercontent.com/57210639/132954252-c9b4ff41-61b5-46d4-ae2b-c95ee39749cd.png)
    
### 3. Nhập `token` Server
   
![13](https://user-images.githubusercontent.com/57210639/132954347-a5abde3d-fc53-4fb8-87be-3cace9c89f2c.png)
  
💁🏻‍♂️ Cách lấy mã `token`
- Truy cập liên kết: [Klei Account](https://accounts.klei.com/account/game/servers?game=DontStarveTogether)
- Đăng nhập bằng tài khoản Steam
- Nếu như lần đầu bạn đăng nhập, hãy điền thông tin theo yêu cầu vào form và xác nhận
- Phía trên cùng chọn vào `Trò Chơi` → `Máy Chủ Don't Starve Together`

  ![8](https://user-images.githubusercontent.com/57210639/132954782-a1d6cf1c-eee1-4756-b02d-d78411354dd1.png)
- Tại `Tên cụm`, bạn có thể đặt tên tuỳ ý và chọn `Thêm mới máy chủ`
  ![9](https://user-images.githubusercontent.com/57210639/132954834-d797db32-731e-4878-87ab-9e96f24f3ede.png)
- Copy `token` và dán vào Script
  ![10](https://user-images.githubusercontent.com/57210639/132954856-f9c06116-c65f-483a-9315-190538ca32ae.png)

### 4. Lựa chọn phiên bản mà bạn muốn Server chạy

Chọn `Yes` để dùng phiên bản 64bit hoặc chọn `No` để dùng phiên bản 32bit
   
![14](https://user-images.githubusercontent.com/57210639/132955090-d0a4a6c7-e58b-4481-8312-a5e5c7fd4917.png)

### 5. Giao diện chính của Script, hoàn thành xong các bước thiết lập!
   
![image](https://user-images.githubusercontent.com/57210639/134899703-7e426557-b1c5-4f99-9895-126c98302d60.png)

## III. Chạy Server Dedicated
Sau khi hoàn thành xong các bước thiết lập, về sau khi mở Script sẽ hiển thị giao diện chính

![image](https://user-images.githubusercontent.com/57210639/134899703-7e426557-b1c5-4f99-9895-126c98302d60.png)

### - Cách chạy Server
- Tại giao diện chính, nhập `1` và Enter để chạy Server
- Sẽ có 4 cửa sổ hiện lên (nếu World có Cave) bao gồm: 2 cửa sổ host chính Master và Cave và kèm theo 2 cửa sổ `Lock` tương ứng
  ![16](https://user-images.githubusercontent.com/57210639/132955436-d11feee0-8faf-4ccb-9137-f4fff5572d10.png)
  Đến đây là đã host Server Dedicated thành công, vào game và tìm tên World của mình và chiến thôi!
  ![17](https://user-images.githubusercontent.com/57210639/132955440-78a41eaf-17a0-47d4-a918-b0d7f25a7d2c.png)
### - Cách tắt Server
Script có hỗ trợ chạy lại World khi bị xung đột và tắt đột ngột (Crash)

Vì vậy hãy tắt các cửa sổ `Lock` trước và đến các cửa sổ còn lại
## IV. Các chức năng của Script
### - Hỗ trợ chạy lại World khi bị Crash  
### - Hỗ trợ [SteamCMD](#vi-steamcmd)
### - Các thiết lập về World
1. Chạy Server
2. Thay đổi mật khẩu
3. Thay đổi số người chơi
4. Bật/Tắt chế độ PvP
5. Quản trị World

   1️⃣ Admin: thêm/xoá Admin, có chức năng quản lý Server và dùng lệnh Console

   2️⃣ WhiteList: thêm/xoá WhiteList, có chức năng thêm slot ưu tiên cho những người có trong WhiteList
   - Khi bạn mở Server và đến lúc bạn muốn chơi nhưng lại Full Slot, WhiteList sẽ giúp bạn giải quyết vấn đề này
   - Nếu như bạn mở World với **8 slot** và đặt WhiteList_slots là **2 slot** thì số người chơi tối đa có thể truy cập vào Server lúc này là 6 người và dành ra **2 slot** cho những người có trong danh sách WhiteList vào Server

   3️⃣ Blacklist: thêm/xoá BlackList, có chức năng cấm những người chơi có trong BlackList vào Server

   4️⃣ Thay đổi số lần Rollback: Mặc định Rollback tối đa được 5 lần, tuỳ chỉnh số lần Rollback mà bạn muốn
### - Các Thiết lập về Script
6. Thay đổi World
7. Thay đổi Token
8. Cài đặt Script

   1️⃣ Chuyển đổi chế độ 32bit/64bit

   2️⃣ Chuyển đổi chế độ cài đặt Mod
   - Download (mặc định): đọc các Mod đang bật trong World của bạn và ghi vào file `dedicated_server_mods_setup.lua` của `Don't Starve Together Dedicated Server`, khi chạy Server sẽ tự động Download Mod.
   - Copy: đọc các Mod đang bật trong World của bạn và Copy Mod từ `Don't Starve Together` sang `Don't Starve Together Dedicated Server`
     > - Sử dụng chế độ Copy khi chế độ Download không hoạt động đúng
     > - Nếu ai sử dụng SteamCMD thì cần đổi đường dẫn cài Mod sang nơi cài đặt của game `Don't Starve Together` bằng cách chọn 8 -> 3 trong Script trước sau đó chọn 8 -> 3 để đổi chế độ Mod sang Copy
   - Các lưu ý khi sử dụng chế độ Copy Mod:
     1. Hãy đảm bảo rằng đã đăng ký hết Mod có trong World đang chạy, nếu không sẽ bị thiếu Mod
     2. Khi Mod có update mới, cần phải vào game để update Mod, sau khi update Mod xong cần tắt Server và chạy lại Script

   3️⃣ Thay đổi thư mục Copy Mod
   - Sử dụng khi nơi cài đặt `Don't Starve Together` khác với `Don't Starve Together Dedicated Server`
   - Trường hợp cụ thể: cài `Don't Starve Together Dedicated Server` bằng SteamCMD nhưng muốn sử dụng chức năng Copy Mod

   4️⃣ Thay đổi thư mục `steamapps`

   9️⃣ Khôi phục lại Script về trạng thái ban đầu
9. Tham gia Discord để được hỗ trợ
## V. 💡 Q&A
1. Làm thế nào để Thêm/Bớt MOD ?
   - Trong Game, tại mục tạo World
   - Thêm/Bớt MOD tuỳ ý
   - Chạy World → Huỷ -> Quay lại -> Lưu thay đổi
     ![18](https://user-images.githubusercontent.com/57210639/132956783-0291cba7-9fe9-4c29-a603-19cba228822e.png)
     ![19](https://user-images.githubusercontent.com/57210639/132956787-ea94520b-3193-493e-b97d-6c652b10ee47.png)
   - Như vậy là đã Thêm/Bớt MOD thành công, mở Script và chạy Server thôi!
2. Không thể tìm thấy Server ?
   - Hãy vào Steam và kiểm tra cập nhật Don't Starve Togerther Dedicated Server
3. Treo máy 1 giời gian, Server tự động tắt ?

   Khi máy tính của bạn không hoạt động trong 1 thời gian thì sẽ tự động chuyển vào chế độ ngủ, cách khắc phục như sau:
   - Nhấn tổ hợp phím: Windows + R
   - Nhập `powercfg.cpl` vào hộp thoại Run
   - Cửa sổ **🔋Power Options** hiện ra, phía bên trải cửa sổ chọn **🌘 Change when the computer sleeps**
   - Tại mục **🌘 Put the computer to sleep** chỉnh tất cả thành **Nerver** → **Save changes** là xong
4. Làm thế nào để host nhiều World trên 1 máy ?
   - Hãy đảm bảo rằng `server_port` tại các World là khác nhau
     - Mở file `server.ini` trong thư mục Master và Cave của các World
     - Tại phần [NETWORK] 
     - Sửa số cổng tại `server_port = ` sao cho không trùng nhau là được 
     - Ví dụ: Cluster_1 thì mình sửa ở Master là 10889, Caves là 10890. Cluster_2: Master là 10891, Caves là 10892
   - Mở Script và chạy trước 1 World 
   - Mở lại Script
   - Chọn `6` để đổi World và chạy tiếp World còn lại

## VI. SteamCMD
Hướng dẫn cài đặt `Don't Starve Together Dedicated Server` bằng SteamCMD

Ngoài cách cài đặt Server bằng [Steam Tool](#i-cài-đặt-dont-starve-together-dedicated-server-steam-tool) thì có thể tải Server bằng SteamCMD

### Ưu điểm:
- Không cần đăng nhập vào tài khoản Steam
- Mỗi lần chạy sẽ tự động kiểm tra phiên bản mới nhất của `Don't Starve Together Dedicated Server`

### Các bước cài đặt:
1. Tải [SteamCMD](https://steamcdn-a.akamaihd.net/client/installer/steamcmd.zip) ta được file `steamcmd.zip`
2. Giải nén đến "steamcmd\" (Extract to "steamcmd\") ta được file `steamcmd.exe` (bạn có thể di chuyển thư mục steamcmd này đến ổ đĩa có dung lượng còn trống cao, vì đây là nơi cài đặt `Don't Starve Together Dedicated Server`)

   ![image](https://user-images.githubusercontent.com/57210639/135702254-f0a05bc7-0706-4d2c-bb9a-c3851446ddd7.png)
   ![image](https://user-images.githubusercontent.com/57210639/135702127-ba09cedc-b281-4dda-b046-699e1a0fee2b.png)

3. Chạy file `steamcmd.exe` để tải SteamCMD

   ![image](https://user-images.githubusercontent.com/57210639/135703058-c0232e7d-8a2c-46c6-8cac-2ce5922350bb.png)

4. Sau khi tải xong SteamCMD, tắt cửa sổ Console SteamCMD

   ![135702099-82a1fa23-6894-446e-b7bc-8486eb503bfa](https://user-images.githubusercontent.com/57210639/135702745-27829f7e-8bd4-4d51-b32d-31bee3038ab9.png)

5. Tạo thư mục `steamapps` trong thư mục steamcmd, nếu có rồi thì bỏ qua bước này

   ![135702321-c5b8ef6b-7da6-4958-a25a-094e5bd010fa](https://user-images.githubusercontent.com/57210639/135702799-db293861-87eb-46d2-a7cd-7cc46b5fd9da.png)

6. Mở Script lên và chọn vào thư mục `steamapps` vừa tạo, sẽ có thông báo bạn đang sử dụng SteamCMD và đợi tải `Don't Starve Together Dedicated Server`

   ![steamapps](https://user-images.githubusercontent.com/57210639/135702570-4f6f868a-05aa-411c-8159-48ec9685b081.png)
   ![2](https://user-images.githubusercontent.com/57210639/135702575-67c8cf82-c773-4101-8b1d-96549efb88c7.png)
   ![3](https://user-images.githubusercontent.com/57210639/135702582-8e3ef599-7a11-43e6-b2dd-47c5bdc5a4ee.png)

7. Sau khi tải xong `Don't Starve Together Dedicated Server` màn hình Console SteamCMD sẽ tự tắt, mở lại Script và chọn lại vào thư mục `steamapps`
8. Các bước còn lại tương tự như phần [II. Tải Script và các bước thiết lập](#ii-tải-script-và-các-bước-thiết-lập)