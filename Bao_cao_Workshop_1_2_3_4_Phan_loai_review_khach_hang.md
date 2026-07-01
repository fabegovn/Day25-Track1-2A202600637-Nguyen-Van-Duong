# BÁO CÁO WORKSHOP 1, 2, 3, 4

## Đề tài: Hệ thống AI phân loại đánh giá (Review) của khách hàng

------------------------------------------------------------------------

# WORKSHOP 1 -- Ưu tiên tính năng bằng phương pháp RICE

## 1. Các tính năng cốt lõi

  -----------------------------------------------------------------------------------------
  STT   Tính năng         Reach (người   Impact   Confidence            Effort    Điểm RICE
                             dùng/quý)                          (Person-month) 
  ----- ------------ ----------------- -------- ------------ ----------------- ------------
  1     Phân loại               50.000        3         100%                 2   **75.000**
        cảm xúc                                                                
        (Tích                                                                  
        cực/Trung                                                              
        lập/Tiêu                                                               
        cực)                                                                   

  2     Phát hiện               30.000        2          80%                 3   **16.000**
        đánh giá giả                                                           
        mạo                                                                    
        (Spam/Fake                                                             
        Review)                                                                

  3     Phân loại               40.000        2          80%                 4   **16.000**
        chủ đề đánh                                                            
        giá (Sản                                                               
        phẩm, Giao                                                             
        hàng, Giá                                                              
        cả, Dịch                                                               
        vụ...)                                                                 

  4     Cảnh báo                10.000        2          80%                 2    **8.000**
        đánh giá                                                               
        tiêu cực cần                                                           
        xử lý                                                                  

  5     Dashboard               20.000        1          50%                 5    **2.000**
        tổng hợp                                                               
        đánh giá                                                               
  -----------------------------------------------------------------------------------------

### Công thức tính RICE

> **RICE Score = (Reach × Impact × Confidence) / Effort**

## 2. Ma trận Value -- Effort (2×2)

  -----------------------------------------------------------------------
                          **Nỗ lực thấp**         **Nỗ lực cao**
  ----------------------- ----------------------- -----------------------
  **Giá trị cao**         ✅ Quick Win: Phân loại 🚀 Strategic Bet: Phân
                          cảm xúc khách hàng      loại chủ đề đánh giá

  **Giá trị thấp**        Cảnh báo đánh giá tiêu  ❌ Non-starter:
                          cực                     Dashboard tổng hợp đánh
                                                  giá
  -----------------------------------------------------------------------

### Kết luận

-   **Quick Win:** Phân loại cảm xúc khách hàng.
-   **Strategic Bet:** Phân loại chủ đề đánh giá.
-   **Non-starter:** Dashboard tổng hợp đánh giá.

------------------------------------------------------------------------

# WORKSHOP 2 -- Roadmap Now / Next / Later

  -----------------------------------------------------------------------
  **NOW (Hiện tại)**     **NEXT (Tiếp theo)**   **LATER (Tương lai)**
  ---------------------- ---------------------- -------------------------
  Doanh nghiệp không thể Doanh nghiệp chưa biết Xây dựng trợ lý AI có khả
  nhanh chóng xác định   khách hàng đang phản   năng dự đoán xu hướng hài
  đánh giá của khách     hồi nhiều nhất về khía lòng của khách hàng và tự
  hàng là tích cực,      cạnh nào (chất lượng   động đề xuất hành động
  trung lập hay tiêu     sản phẩm, giao hàng,   cải thiện.
  cực, dẫn đến phản hồi  giá cả, dịch vụ...).   
  chậm.                                         

  Doanh nghiệp mất nhiều Doanh nghiệp gặp khó   
  thời gian để lọc các   khăn trong việc phát   
  đánh giá giả mạo hoặc  hiện sớm các đánh giá  
  spam, làm giảm độ tin  tiêu cực cần ưu tiên   
  cậy của dữ liệu.       xử lý.                 

  Doanh nghiệp cần một   Doanh nghiệp cần các   
  hệ thống phân loại     phân tích chuyên sâu   
  đánh giá chính xác làm để hỗ trợ ra quyết     
  nền tảng cho các phân  định kinh doanh.       
  tích nâng cao trong                           
  tương lai.                                    
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# WORKSHOP 3 -- OKRs cho giai đoạn NOW

## Objective

**Xây dựng một hệ thống giúp doanh nghiệp hiểu và xử lý phản hồi của
khách hàng nhanh chóng, chính xác, từ đó nâng cao trải nghiệm khách hàng
và tăng niềm tin vào dữ liệu đánh giá.**

### Key Results

-   **KR1 (Leading):** 80% đánh giá mới được hệ thống tự động phân loại
    và được người dùng xem trong vòng 24 giờ.
-   **KR2 (Lagging):** Tăng 20% số doanh nghiệp đăng ký gói trả phí nhờ
    tính năng phân loại và lọc đánh giá.
-   **KR3 (Quality):** Đạt **NPS ≥ 50** từ các doanh nghiệp sử dụng hệ
    thống trong quý.

------------------------------------------------------------------------

# WORKSHOP 4 -- Dependency Map

## 1. Các phụ thuộc quan trọng

  ------------------------------------------------------------------------
  Dependency        Kịch bản xấu nhất          Plan B       Chi phí
  ----------------- -------------------------- ------------ --------------
  Nguồn dữ liệu     Không còn quyền truy cập   Dùng dữ liệu 5 triệu VNĐ,
  đánh giá          dữ liệu.                   công khai    5--7 ngày
                                               hoặc cho     
                                               phép tải lên 
                                               tệp CSV.     

  Dịch vụ AI xử lý  Dịch vụ AI bị gián đoạn    Chuyển sang  10 triệu VNĐ,
  ngôn ngữ          hoặc giới hạn yêu cầu.     mô hình AI   5--7 ngày
                                               mã nguồn mở  
                                               hoặc nhà     
                                               cung cấp     
                                               khác.        

  Quy định bảo mật  Không được phép gửi dữ     Ẩn danh dữ   8 triệu VNĐ,
  dữ liệu           liệu khách hàng ra ngoài.  liệu hoặc    3--5 ngày
                                               triển khai   
                                               AI nội bộ.   
  ------------------------------------------------------------------------

## 2. Critical Path

``` text
Thu thập dữ liệu
        ↓
Làm sạch và chuẩn hóa dữ liệu
        ↓
Phân loại cảm xúc
        ↓
Lọc đánh giá giả mạo
        ↓
Hiển thị kết quả
        ↓
Thu thập phản hồi và cải tiến
```

### Đường găng

**Thu thập dữ liệu → Làm sạch dữ liệu → Phân loại cảm xúc → Lọc đánh giá
giả mạo → Hiển thị kết quả → Thu thập phản hồi và cải tiến**

------------------------------------------------------------------------

# Tổng kết

-   Ưu tiên phát triển: **Phân loại cảm xúc khách hàng**.
-   Lộ trình: **Now → Next → Later** để mở rộng từ các chức năng cốt lõi
    đến AI hỗ trợ ra quyết định.
-   OKRs tập trung vào hành vi người dùng, kết quả kinh doanh và chất
    lượng trải nghiệm.
-   Đã xác định các phụ thuộc quan trọng, phương án dự phòng và đường
    găng để giảm thiểu rủi ro triển khai.
