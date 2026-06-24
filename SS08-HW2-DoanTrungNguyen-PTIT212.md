## **1\. Nội dung Prompt gỡ lỗi tối ưu**

Bạn là Senior Java Developer, Database Specialist và Java Debugger chuyên nghiệp.

Nhiệm vụ:  
Phân tích lỗi từ Stack Trace thực tế, tìm Root Cause, giải thích chi tiết nguyên nhân gây lỗi và đề xuất cách sửa theo chuẩn Production.

# **\=========================**

# **BỐI CẢNH HỆ THỐNG**

Ứng dụng SecureBank đang lưu giao dịch vào cơ sở dữ liệu quan hệ.

Bảng transactions có khóa ngoại:

transactions.user\_id  
REFERENCES users.id

Trong quá trình insert dữ liệu, hệ thống bị sập và ném ngoại lệ.

# **\=========================**

# **MÃ NGUỒN GÂY LỖI**

* import java.sql.Connection;  
* import java.sql.PreparedStatement;  
*   
* public class TransactionRepository {  
*   
*     private Connection connection;  
*   
*     public void saveTransaction(String transactionId,  
*                                 Long userId,  
*                                 double amount) throws Exception {  
*   
*         // Lỗi logic:  
*         // Không kiểm tra userId có tồn tại hay không  
*   
*         String sql \=  
*             "INSERT INTO transactions (id, user\_id, amount) VALUES (?, ?, ?)";  
*   
*         PreparedStatement ps \=  
*             connection.prepareStatement(sql);  
*   
*         ps.setString(1, transactionId);  
*         ps.setLong(2, userId);  
*         ps.setDouble(3, amount);  
*   
*         ps.executeUpdate();  
*     }  
* }


  # **\=========================**

  # **STACK TRACE THỰC TẾ**

* org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:  
*   
* Referential integrity constraint violation:  
*   
* "CONSTRAINT\_FOREIGN\_KEY\_USER:  
* PUBLIC.TRANSACTIONS  
* FOREIGN KEY(USER\_ID)  
* REFERENCES PUBLIC.USERS(ID) (99)"  
*   
* SQL statement:  
*   
* INSERT INTO transactions  
* (id, user\_id, amount)  
* VALUES (?, ?, ?)  
*   
* \[23506-214\]  
*   
* at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)  
*   
* at TransactionRepository.saveTransaction(TransactionRepository.java:13)  
*   
* at Main.main(Main.java:10)


  # **\=========================**

  # **YÊU CẦU PHÂN TÍCH**

1. Giải thích từng phần của Stack Trace.  
2. Xác định chính xác Root Cause.  
3. Chỉ ra dòng code gây lỗi.  
4. Mô tả vì sao cơ sở dữ liệu từ chối câu lệnh INSERT.  
5. Mô phỏng luồng thực thi dẫn tới lỗi.  
6. Đánh giá rủi ro nếu giữ nguyên thiết kế hiện tại.

   # **\=========================**

   # **YÊU CẦU SỬA LỖI**

Tối ưu lại hàm saveTransaction:

Trước khi INSERT:

* Kiểm tra userId có tồn tại trong bảng users hay không.  
* Sử dụng PreparedStatement.  
* Nếu userId không tồn tại:  
  throw new UserNotFoundException(...)

Không được để Database tự ném Foreign Key Violation.

# **\=========================**

# **YÊU CẦU SINH CODE**

Sinh đầy đủ:

1. UserNotFoundException.java  
2. TransactionRepository.java đã sửa

Yêu cầu:

* Java 17  
* Clean Code  
* Production-ready  
* Try-with-resources  
* Logging đầy đủ  
* Có method:  
  private boolean userExists(Long userId)  
* Chống SQL Injection  
* Đóng tài nguyên đúng cách

  # **\=========================**

  # **ĐỊNH DẠNG ĐẦU RA**

Phần 1:  
Root Cause Analysis

Phần 2:  
Dry-run mô phỏng lỗi

Phần 3:  
Thiết kế giải pháp

Phần 4:  
Mã nguồn hoàn chỉnh

---

# **2\. Minh chứng chạy thực tế (mẫu phản hồi AI kỳ vọng)**

## **Phần 1: Root Cause Analysis**

### **Phân tích Stack Trace**

* org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException


Ý nghĩa:

* H2 Database từ chối thao tác INSERT.  
* Vi phạm ràng buộc toàn vẹn dữ liệu (Integrity Constraint).  
  ---

* FOREIGN KEY(USER\_ID)  
* REFERENCES USERS(ID)


Ý nghĩa:

* Cột `transactions.user_id` phải tham chiếu tới một bản ghi tồn tại trong bảng `users`.  
  ---

* (99)


Ý nghĩa:

* Hệ thống đang cố gắng insert:  
* user\_id \= 99


Nhưng:

* SELECT \* FROM users WHERE id \= 99


không trả về bản ghi nào.

---

### **Dòng gây lỗi**

* ps.executeUpdate();


Khi thực thi INSERT, Database kiểm tra Foreign Key và phát hiện user không tồn tại.

---

### **Root Cause**

Lỗi không nằm ở SQL syntax.

Lỗi nằm ở business logic:

* Không kiểm tra userId tồn tại trước khi insert transaction.  
    
  ---

  ## **Phần 2: Dry-run**

Giả sử:

### **Bảng Users**

| id |
| ----- |
| 1 |
| 2 |
| 3 |

---

Ứng dụng gọi:

* saveTransaction(  
*     "TX1001",  
*     99L,  
*     5000  
* );


Luồng xử lý:

* saveTransaction()  
*   
* ↓  
* userId \= 99  
*   
* ↓  
* Không kiểm tra tồn tại  
*   
* ↓  
* INSERT INTO transactions  
*   
* ↓  
* Database kiểm tra FK  
*   
* ↓  
* users.id \= 99 không tồn tại  
*   
* ↓  
* JdbcSQLIntegrityConstraintViolationException  
*   
* ↓  
* Ứng dụng sập  
    
  ---

  ## **Phần 3: Thiết kế giải pháp**

  ### **Bước 1**

Kiểm tra tồn tại:

* SELECT 1  
* FROM users  
* WHERE id \= ?  
    
  ---

  ### **Bước 2**

Nếu không tồn tại:

* throw new UserNotFoundException(...)  
    
  ---

  ### **Bước 3**

Nếu tồn tại:

* INSERT transaction  
    
  ---

  ## **Phần 4: Mã nguồn hoàn chỉnh**

  ### **UserNotFoundException.java**

* package com.securebank.exception;  
*   
* public class UserNotFoundException extends Exception {  
*   
*     public UserNotFoundException(String message) {  
*         super(message);  
*     }  
* }  
    
  ---

  ### **TransactionRepository.java**

* package com.securebank.repository;  
*   
* import com.securebank.exception.UserNotFoundException;  
* import org.slf4j.Logger;  
* import org.slf4j.LoggerFactory;  
*   
* import java.sql.Connection;  
* import java.sql.PreparedStatement;  
* import java.sql.ResultSet;  
*   
* public class TransactionRepository {  
*   
*     private static final Logger log \=  
*             LoggerFactory.getLogger(TransactionRepository.class);  
*   
*     private final Connection connection;  
*   
*     public TransactionRepository(Connection connection) {  
*         this.connection \= connection;  
*     }  
*   
*     public void saveTransaction(  
*             String transactionId,  
*             Long userId,  
*             double amount  
*     ) throws Exception {  
*   
*         if (\!userExists(userId)) {  
*   
*             log.warn(  
*                     "Transaction rejected. User {} not found",  
*                     userId  
*             );  
*   
*             throw new UserNotFoundException(  
*                     "User not found with id \= " \+ userId  
*             );  
*         }  
*   
*         String sql \=  
*                 "INSERT INTO transactions " \+  
*                 "(id, user\_id, amount) " \+  
*                 "VALUES (?, ?, ?)";  
*   
*         try (PreparedStatement ps \=  
*                      connection.prepareStatement(sql)) {  
*   
*             ps.setString(1, transactionId);  
*             ps.setLong(2, userId);  
*             ps.setDouble(3, amount);  
*   
*             ps.executeUpdate();  
*   
*             log.info(  
*                     "Transaction {} saved successfully",  
*                     transactionId  
*             );  
*         }  
*     }  
*   
*     private boolean userExists(Long userId) throws Exception {  
*   
*         String sql \=  
*                 "SELECT 1 FROM users WHERE id \= ?";  
*   
*         try (PreparedStatement ps \=  
*                      connection.prepareStatement(sql)) {  
*   
*             ps.setLong(1, userId);  
*   
*             try (ResultSet rs \= ps.executeQuery()) {  
*                 return rs.next();  
*             }  
*         }  
*     }  
* }


  ### **Kết quả sau khi sửa**

* saveTransaction("TX1001", 99L, 5000\)  
*   
* ↓  
*   
* userExists(99)  
*   
* ↓  
*   
* false  
*   
* ↓  
*   
* throw UserNotFoundException  
*   
* ↓  
*   
* User not found with id \= 99


Không còn xảy ra:

* JdbcSQLIntegrityConstraintViolationException


và hệ thống xử lý lỗi theo đúng nghiệp vụ thay vì để CSDL làm sập tiến trình.

* 

