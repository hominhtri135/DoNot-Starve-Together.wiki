[Hướng dẫn tạo Server Dedicated bằng Script đơn giản và chi tiết](https://github.com/hominhtri135/DoNot-Starve-Together/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-t%E1%BA%A1o-Server-Dedicated-b%E1%BA%B1ng-Script)

***

# Hướng dẫn sử dụng BOT Discord Thông Báo DST
⚠Hãy đảm bảo rằng bạn đã Sub [MOD Thông Báo Discord](https://steamcommunity.com/sharedfiles/filedetails/?id=2537774396) và kích hoạt MOD trong Game⚠

Link tải file [bot_discord_dst_v3.4.zip](https://github.com/hominhtri135/DoNot-Starve-Together/releases/download/v3.4/bot_discord_dst_v3.4.zip)

1. [Tạo BOT Discord](#1-tạo-bot-discord)
2. [Cài đặt Node.js và BOT](#2-cài-đặt-nodejs-và-bot)
3. [Chỉnh sửa file `.\src\settings.js`](#3-chỉnh-sửa-file-srcsettingsjs-bằng-notepad)
4. [Chạy BOT](#4-chạy-bot)
5. [Cách sử dụng và Lưu Ý](#5-cách-sử-dụng-và-lưu-Ý)
6. 📂[Cách tải file Github](#cách-tải-file-github)

## 1. Tạo BOT Discord
- Truy cập [vào đây](https://discord.com/developers/applications) để tạo BOT
- Chọn `New Application` -> Điền Tên BOT -> `Create`
- Vào phần `Bot` -> `Add Bot` -> `Yes, do it!`
- Lưu lại token của BOT, **Bật tính năng** `MESSAGE CONTENT INTENT`![image](https://user-images.githubusercontent.com/57210639/198075058-0c5a95e2-9f4b-48e1-9431-ef5d2170a900.png)
- Vào phần `OAuth2` -> `URL Generator` -> Trong phần `SCOPES` chọn `bot` -> phần `BOT PERMISSIONS` chọn `Manage Messages` -> `Copy`![image](https://user-images.githubusercontent.com/57210639/198072667-86cd8c46-9edd-4e80-982a-a0e8d0fa5441.png)
- Truy cập vào link vừa Copy để thêm BOT vào Discord![image](https://user-images.githubusercontent.com/57210639/128592696-1b5e814e-b0f9-41d5-82d2-5d4624fc63ed.png)



## 2. Cài đặt Node.js và BOT
- Truy cập [Nodejs.org](https://nodejs.org/en/) hoặc tải trực tiếp phiên bản [v14.17.5](https://nodejs.org/dist/v14.17.5/node-v14.17.5-x64.msi)
  ![image](https://user-images.githubusercontent.com/57210639/129483862-ed6be962-367e-4c4d-a1c4-97bc8aaabfaa.png)
- Cài đặt và Next theo mặc định
- Tạo 1 thư mục bất kì, ở đây mình lấy tên là `BOT Discord`
- Trên thanh địa chỉ của thư mục `BOT Discord`, gõ `cmd` và **Enter** hộp thoại cmd sẽ xuất hiện![image](https://user-images.githubusercontent.com/57210639/128591687-66ba0f58-0ee5-4fdc-af0c-2e6d47035102.png)![image](https://user-images.githubusercontent.com/57210639/128591731-5629d2f2-8eaf-4a38-ac23-58349e934ce0.png)
- Nhập và chạy lần lượt các lệnh sau: 
  ```
  npm i node.js
  ```
  ```
  npm i discord.js@12.5.3
  ```
  ```
  npm i axios
  ```
  ```
  npm i moment
  ```
- Tải file `bot_discord_dst.zip` ở đầu trang và giải nén vào thư mục `BOT Discord`
- Sau khi cài đặt xong và giải nén file `bot_discord_dst.zip` sẽ được các mục sau: ![image](https://user-images.githubusercontent.com/57210639/149911348-eb6a3594-5713-4d79-88b8-398197bc1ca7.png)
## 3. Chỉnh sửa file `.\src\settings.js` bằng [NotePad++](https://github.com/notepad-plus-plus/notepad-plus-plus/releases/download/v8.1.3/npp.8.1.3.Installer.exe)
![image](https://user-images.githubusercontent.com/57210639/149912798-9d962a90-44bd-4cfa-b779-5988a2265318.png)
1. Thay đổi đường dẫn của thư mục game trên máy của bạn, tạo Server trực tiếp bằng game hoặc Dedicated thì thay đổi đường dẫn tương ứng:
   
   Lưu ý: Dấu ngăn cách thư phục phải là dấu `/`
   ```
   "pathGame": "C:/Program Files (x86)/Steam/steamapps/common/Don't Starve Together Dedicated Server",
   ```
2. Thay đổi `id_user_discord` bằng ID Discord của bạn ([cách lấy User ID Discord](https://techswift.org/2020/04/22/how-to-find-your-user-id-on-discord/))
   ```
   "admin": [
            "id_user_discord_1", //admin 1
            "id_user_discord_2", //admin 2
            "id_user_discord_3", //admin 3
            //...
   ],
   ```
4. Thay đổi token BOT đã lấy ở [Bước 1](#1-tạo-bot-discord)
   ```
   "token": "thay TOKEN BOT DISCORD tại đây",
   ```
## 4. Chạy BOT
   - Nhập `cmd` vào thanh địa chỉ của thư mục `BOT Discord`
   - Chạy lệnh sau để run BOT
     ```
     node bot.js
     ```
## 5. Cách sử dụng và Lưu Ý
1. Cách sử dụng:
   - Dùng lệnh `!link` vào kênh chat trong Discord để liên kết BOT
   - Dùng lệnh `!unlink` để huỷ liên kết kênh chat với BOT
   - Dùng lệnh `!help` để xem các lệnh mà BOT hỗ trợ
   - Nhắn tin trực tiếp vào kênh đã dùng lệnh `!link` để chat vào trong game
2. Lưu ý:
   - Phải bật BOT trước khi host game
   - Phải dùng lệnh `!link` vào kênh chat discord khi BOT mới được khởi động 
   - Chỉ Admin mới có thể sự dụng được các lệnh của BOT, ngoại trừ chức năng chat in game hoạt động với tất cả mọi người
   - Nếu BOT đang hoạt động và đã dùng lệnh `!link` mà BOT không chat gì. Vui lòng kiểm tra lại đường dẫn của game đã đúng chưa!
3. Các lệnh BOT hỗ trợ khi dùng lệnh `!help`

![help_1](https://user-images.githubusercontent.com/57210639/179349124-e44cb664-834d-4f15-b5e2-3e4d63cb9c6e.png)
![help_2](https://user-images.githubusercontent.com/57210639/179349126-32f615c9-c02c-46d5-8b6d-d10dedfa129a.png)

## 📂Cách tải file Github
   Chuột phải vào Raw -> Lưu trang web thành -> Chọn nơi lưu -> Save 
   ![image](https://user-images.githubusercontent.com/57210639/129554651-c22eb8d1-eee6-4746-9977-8c8b86f19077.png)
