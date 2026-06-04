# Portfolio Optimization using MPT & SIM: Vietnam Financial & Real Estate Equities

## 1. Overview
Nghiên cứu này giải quyết bài toán tối ưu hóa danh mục đầu tư từ các tài sản thuộc hai lĩnh vực có độ tương quan cao là Tài chính và Bất động sản tại thị trường Việt Nam giai đoạn 2018-2025. Dự án kết hợp toàn diện các phương pháp từ Tài chính Doanh nghiệp (FA), Thống kê Toán, Kinh tế lượng (KTL), và Quản trị Rủi ro Định lượng (FRM)[cite: 3].

## 2. Data & Methodology
*   **Data Collection:** Sử dụng dữ liệu lịch sử của 8 cổ phiếu blue-chip (VCB, CTG, BID, ACB, VIC, VRE, KBC, NVL) và chỉ số VN-Index từ 01/01/2018 đến 01/01/2025[cite: 3].
*   **Fundamental Analysis (FA):** Phân tích và sàng lọc rủi ro nội tại của doanh nghiệp thông qua các chỉ số ROEA, ROAA và D/E[cite: 3].
*   **Econometrics & Statistics:** Kiểm định tính dừng bằng Augmented Dickey-Fuller (ADF) và kiểm định phân phối chuẩn Jarque-Bera[cite: 3]. Xây dựng Mô hình Chỉ số Đơn (SIM) bằng phương pháp OLS để ước lượng rủi ro hệ thống (Beta)[cite: 3]. Áp dụng kiểm định Breusch-Pagan và Durbin-Watson để chẩn đoán khuyết tật mô hình[cite: 3]. Hiệu chỉnh hiện tượng phương sai sai số thay đổi bằng Sai số chuẩn mạnh (Robust Standard Errors - vcovHC)[cite: 3].
*   **Portfolio Optimization:** Giải bài toán Quy hoạch Toàn phương (Quadratic Programming) để tìm Danh mục Phương sai Tối thiểu Toàn cục (GMVP) và Danh mục Tiếp tuyến (Tangency Portfolio) nhằm tối đa hóa tỷ lệ Sharpe[cite: 3].
*   **Quantitative Risk Management:** Đo lường rủi ro đuôi (tail risk) của danh mục bằng phương pháp Historical Value at Risk (VaR) và Expected Shortfall (CVaR) ở mức tin cậy 95% và 99%[cite: 3].

## 3. Key Findings & Results
*   **Tangency Portfolio (Max Sharpe):** Mô hình phân bổ trọng số tập trung vào ACB (78.24%), KBC (20.43%) và VCB (1.33%)[cite: 3]. Kết quả định lượng này hoàn toàn đồng nhất với phân tích cơ bản (FA) khi ưu tiên các ngân hàng có hiệu quả cốt lõi (ROAA) cao nhất và loại bỏ các mã rủi ro có đòn bẩy gia tăng[cite: 3].
*   **Global Minimum Variance Portfolio (GMVP):** Tối ưu hóa rủi ro bằng cách kết hợp 5 cổ phiếu (ACB, VCB, VIC, NVL, KBC) để bù trừ rủi ro liên ngành[cite: 3].
*   **Tail Risk Analysis:** Danh mục Tiếp tuyến có mức rủi ro đuôi rất lớn với CVaR 99% là -32.32%, phản ánh rủi ro hệ thống của thị trường[cite: 3]. Trong khi đó, danh mục GMVP kiểm soát rủi ro tốt hơn với CVaR 99% ở mức -28.3%[cite: 3].

## 4. Technologies & Tools
*   **Language:** R (RStudio)[cite: 3].
*   **Libraries:** `quadprog` (giải bài toán tối ưu hóa), `tseries` (kiểm định ADF, Jarque-Bera)[cite: 3].
