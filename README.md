# Crawl CafeF Financial Data

Thu thập tự động báo cáo tài chính năm của các doanh nghiệp niêm yết trên thị trường chứng khoán Việt Nam từ [CafeF](https://cafef.vn/du-lieu.chn), gộp thành một bộ dữ liệu bảng duy nhất phục vụ phân tích.

Đầu ra: `indicators_all_firms_2010-2024.xlsx` — chỉ tiêu tài chính của toàn bộ mã cổ phiếu, giai đoạn 2010–2024.

![Python](https://img.shields.io/badge/Python-3.9+-blue)
![Selenium](https://img.shields.io/badge/Selenium-4.x-green)

---

## 1. Bối cảnh

Dữ liệu báo cáo tài chính doanh nghiệp Việt Nam không có API công khai miễn phí ở dạng đầy đủ. CafeF công bố dữ liệu này dưới dạng bảng HTML, mỗi trang chỉ hiển thị **4 năm** cho **một mã cổ phiếu** và **một loại báo cáo**. Muốn có dữ liệu 15 năm cho toàn thị trường thì phải duyệt qua hàng chục nghìn trang.

Dự án này tự động hoá việc đó bằng Selenium: mở từng trang theo quy luật URL, đọc bảng chỉ tiêu, lùi dần về quá khứ cho tới khi hết dữ liệu, rồi gộp tất cả vào một file Excel.

---

## 2. Nguồn dữ liệu

Dữ liệu lấy từ chuyên mục Báo cáo tài chính của CafeF. URL có cấu trúc cố định:

```
https://cafef.vn/du-lieu/bao-cao-tai-chinh/{MÃ_CK}/{LOẠI_BC}/{NĂM}/0/0/0/0/ket-qua-hoat-dong-kinh-doanh-.chn
```

| Tham số | Ý nghĩa | Giá trị |
|---|---|---|
| `MÃ_CK` | Mã cổ phiếu | `AAA`, `ACB`, `VNM`, … |
| `LOẠI_BC` | Loại báo cáo | `bsheet` · `incsta` · `cashflow` |
| `NĂM` | Năm mốc của trang | Trang hiển thị năm này và 3 năm liền trước |

Ba loại báo cáo được thu thập:

| Mã | Báo cáo | Nội dung |
|---|---|---|
| `bsheet` | Balance Sheet | Bảng cân đối kế toán |
| `incsta` | Income Statement | Kết quả hoạt động kinh doanh |
| `cashflow` | Cash Flow | Lưu chuyển tiền tệ |

---

## 3. Cách hoạt động

```
Danh sách mã CK
      │
      ▼
 for mỗi mã ──► for mỗi loại báo cáo (BS, IS, CF)
                      │
                      ▼
             Mở URL năm mốc (2025)
                      │
                      ▼
             Đọc bảng chỉ tiêu trên trang (4 năm)
                      │
              ┌───────┴────────┐
              │ Có dữ liệu mới?│
              └───────┬────────┘
               có ────┤──── không ──► dừng loại báo cáo này
                      ▼
             Lùi năm mốc 4 năm ──► lặp lại
                      │
                      ▼
             Gộp kết quả ──► indicators_all_firms_2010-2024.xlsx
```

Bốn quy tắc điều khiển vòng lặp:

1. **Bước nhảy 4 năm.** Mỗi trang CafeF trả về đúng 4 năm, nên năm mốc lùi dần theo bước 4 (2025 → 2021 → 2017 → 2013 → …) thay vì lùi từng năm. Giảm số request xuống 1/4.
2. **Chặn trên tại 2024.** Năm 2025 bị bỏ qua vì báo cáo năm chưa được công bố đầy đủ.
3. **Bỏ qua năm rỗng.** Doanh nghiệp mới niêm yết hoặc CafeF thiếu dữ liệu thì cột năm đó trống — ghi log và bỏ qua, không dừng.
4. **Dừng sớm khi hết dữ liệu.** Nếu cả trang không có năm nào hợp lệ thì dừng loại báo cáo đó cho mã hiện tại, không lùi tiếp về quá khứ vô ích.

Kết quả thực tế rất chênh lệch giữa các mã, phản ánh đúng thời điểm niêm yết và độ đầy đủ của nguồn:

---

## 4. Cài đặt

**Yêu cầu:** Python 3.9+ và trình duyệt **Google Chrome** cài sẵn trên máy.

```bash
git clone https://github.com/Hangbui-stp/Crawl-CafeF-Data.git
cd Crawl-CafeF-Data

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install selenium webdriver-manager pandas openpyxl beautifulsoup4 lxml
```

### Về ChromeDriver

ChromeDriver là cầu nối để Selenium điều khiển Chrome (mở trang, click, đọc bảng).

**Không cần tải thủ công.** Script dùng `webdriver_manager` — thư viện này tự phát hiện phiên bản Chrome trên máy và tải đúng driver tương ứng:

```python
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))
```

Từ Selenium 4.6 trở lên còn có **Selenium Manager** tích hợp sẵn, tự tải và trỏ đường dẫn driver, nên `webdriver.Chrome()` chạy được ngay cả khi không khai báo gì.

Tải driver thủ công từ [trang chính thức](https://developer.chrome.com/docs/chromedriver/downloads).

---

## 5. Chạy lại

```bash
jupyter notebook "Crawl financial data.ipynb"
```

Chạy tuần tự các cell từ trên xuống.

> **Lưu ý thời gian chạy.** Mỗi mã cổ phiếu cần khoảng 12–20 lượt tải trang (3 loại báo cáo × 4–7 mốc năm). Với toàn bộ thị trường (~1.600 mã), tổng thời gian tính bằng **giờ**. Nên chạy thử trên 5–10 mã trước khi chạy toàn bộ.

```python
from selenium.webdriver.chrome.options import Options

options = Options()
options.add_argument("--headless=new")
options.add_argument("--disable-gpu")
driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()), options=options)
```

---

## 6. Cấu trúc repo

```
Crawl-CafeF-Data/
├── Crawl financial data.ipynb          # Notebook crawl chính
├── indicators_all_firms_2010-2024.xlsx # Dữ liệu đầu ra
└── README.md
```

---

## 7. Dữ liệu đầu ra

File `indicators_all_firms_2010-2024.xlsx` chứa các chỉ tiêu tài chính của doanh nghiệp theo từng mã cổ phiếu và từng năm.

| Cột | Kiểu | Mô tả |
|---|---|---|
| `ticker` | text | Mã cổ phiếu |
| `year` | int | Năm tài chính |
| `report_type` | text | Loại báo cáo (`BS`, `IS`, `CF`) |
| `indicator` | text | Tên chỉ tiêu tài chính |
| `value` | numeric | Giá trị của chỉ tiêu |

**Đơn vị tiền tệ:** Triệu VND (theo đơn vị hiển thị trên CafeF).

---

## 8. Hạn chế 

- **Phụ thuộc cấu trúc HTML của CafeF.** Nếu CafeF đổi layout bảng hoặc quy luật URL, script sẽ hỏng và cần cập nhật selector.
- **Không có cơ chế retry.** Trang lỗi mạng tạm thời sẽ bị coi như "không có dữ liệu" và bỏ qua. Nên bổ sung retry với backoff.
- **Dữ liệu chưa được kiểm định.** Chưa có bước đối chiếu tổng tài sản = nợ + vốn chủ sở hữu, hay kiểm tra trùng lặp mã–năm.
- **Chỉ lấy báo cáo năm**, chưa lấy báo cáo quý.
- **Notebook nặng 2.66 MB** do output log được commit kèm. Nên chạy `jupyter nbconvert --ClearOutputPreprocessor.enabled=True --inplace "Crawl financial data.ipynb"` trước khi commit để repo gọn và diff đọc được.

---

## 9. Hướng phát triển

- [ ] Tách logic từ notebook thành module `.py` có thể chạy bằng CLI (`python crawl.py --tickers AAA,VNM --from 2015`)
- [ ] Thêm retry + backoff cho request lỗi
- [ ] Ghi thẳng vào PostgreSQL thay vì Excel, để nối tiếp bước phân tích
- [ ] Bộ test kiểm định dữ liệu: unique theo (mã, năm, chỉ tiêu), cân đối bảng cân đối kế toán
- [ ] Bổ sung báo cáo quý
- [ ] Ghi checkpoint để chạy tiếp khi bị ngắt giữa chừng

---

## 10. Lưu ý sử dụng

Dữ liệu thuộc về CafeF. Repo này chỉ phục vụ mục đích học tập và nghiên cứu cá nhân, không dùng cho mục đích thương mại. Khi chạy lại, nên giữ tốc độ request hợp lý (thêm `time.sleep`) để tránh gây tải cho máy chủ nguồn.

---

**Bùi Thu Hằng** — Data Analyst
