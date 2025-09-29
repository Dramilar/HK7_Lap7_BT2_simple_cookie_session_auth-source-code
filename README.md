## 🧪 Test với Postman

### 1. Đăng ký
```http
POST http://localhost:3000/auth/register
Content-Type: application/json

{
  "username": "admin",
  "password": "12345"
}
```
Kết quả: User mới được lưu trong DB.  
![Register](public/results/register.png)  

---

### 2. Đăng nhập
```http
POST http://localhost:3000/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "12345"
}
```
Kết quả: `"Login successful!"` và cookie `connect.sid` được tạo.  
![Login](public/results/login.png) 
![Sessions](public/results/session.png) 


---

### 3. Truy cập Profile
```http
GET http://localhost:3000/auth/profile
```
- Nếu đã đăng nhập (session hợp lệ) → Trả về thông tin user.  
- Nếu chưa đăng nhập/hết hạn → `401 Unauthorized`.  
![Profile](public/results/profile.png)  

---

### 4. Đăng xuất
```http
GET http://localhost:3000/auth/logout
```
Kết quả: `"Logout successful!"`, session bị xóa khỏi DB, cookie hết hiệu lực.  
![Logout](public/results/logout.png)  


### 5. Truy cập Profile
```http
GET http://localhost:3000/auth/profile
```
- Nếu đã đăng nhập (session hợp lệ) → Trả về thông tin user.  
- Nếu chưa đăng nhập/hết hạn → `401 Unauthorized`.  
![Profile](public/results/profile-fail.png)  