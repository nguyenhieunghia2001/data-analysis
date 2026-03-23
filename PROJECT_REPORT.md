> **Lưu ý**: Đây là báo cáo **tổng hợp (summary)** và được **tự sinh (auto-generated)** từ các artifacts trong `outputs/` và `figures/`.
> - Không khuyến nghị sửa tay file này; hãy chạy `python scripts/run_pipeline.py` hoặc `python scripts/generate_project_report.py` để cập nhật.
> - Báo cáo luận văn chi tiết: `report/PROJECT_REPORT_FULL.md`.

## Bank Customer Churn — Statistical Analysis Report (Báo cáo phân tích thống kê)

### 1) Abstract (Tóm tắt)
Báo cáo này phân tích churn (khách hàng rời bỏ) dựa trên dataset `Churn_Modelling.csv` và xây dựng mô hình Logistic Regression (hồi quy logistic) để dự đoán churn, đồng thời diễn giải các yếu tố ảnh hưởng bằng Odds Ratio (tỷ số odds).
Dữ liệu gồm 1,470 quan sát, tỷ lệ churn 16.12%.
Mô hình đạt ROC AUC=0.803 và Recall=0.638 trên test set.

### 2) Problem Statement (Phát biểu bài toán)
- **Bài toán**: dự đoán `Exited` (1 = churn, 0 = không churn).
- **Mục tiêu**: (i) dự báo churn, (ii) giải thích biến nào làm tăng/giảm churn để đề xuất can thiệp.

### 3) Dataset (Dữ liệu)
- **Nguồn**: `data/Churn_Modelling.csv`
- **Target (biến mục tiêu)**: `Attrition`
- **ID columns (loại bỏ khỏi mô hình)**: EmployeeNumber, EmployeeCount, Over18, StandardHours, Department
- **Categorical features (biến phân loại)**: BusinessTravel, EducationField, Gender, JobRole, MaritalStatus, OverTime
- **Numeric features (biến số)**: Age, DailyRate, DistanceFromHome, Education, EnvironmentSatisfaction, HourlyRate, JobInvolvement, JobLevel, JobSatisfaction, MonthlyIncome, MonthlyRate, NumCompaniesWorked, PercentSalaryHike, PerformanceRating, RelationshipSatisfaction, StockOptionLevel, TotalWorkingYears, TrainingTimesLastYear, WorkLifeBalance, YearsAtCompany, YearsInCurrentRole, YearsSinceLastPromotion, YearsWithCurrManager
- **Kích thước**: 1,470 dòng, 35 cột
- **Tỷ lệ churn (class imbalance - mất cân bằng lớp)**: 16.12%
- **Missing values (thiếu dữ liệu)**: 0 ô
- **Artifacts**: `outputs/eda_summary.json`

### 4) EDA (Exploratory Data Analysis - phân tích khám phá)
Các artefact EDA:
- `outputs/churn_rate_by_Gender.csv`, `outputs/churn_rate_by_Geography.csv`
- Biểu đồ trong `figures/` (churn rate theo nhóm + phân phối biến số theo churn)

![Churn rate by Gender](figures/churn_rate_by_Gender.png)

![Distribution of Age by churn](figures/dist_Age_by_churn.png)


### 5) Preprocessing & Experimental Design (Tiền xử lý & thiết kế thí nghiệm)
- **Train/Test split**: stratified 80/20 → train=1,176, test=294 (chia có phân tầng theo churn).
- **Categorical**: OneHotEncoder (mã hoá one-hot) trong sklearn pipeline.
- **Numeric**: StandardScaler (chuẩn hoá) để ổn định huấn luyện logistic có regularization.
- **Imbalance handling**: `class_weight='balanced'` (cân bằng trọng số lớp) trong Logistic Regression.
- **Decision threshold**: mặc định 0.5 (có thể tối ưu theo recall/precision tuỳ nghiệp vụ).
- **Random seed**: `random_state=42` để tái lập.

### 6) Model (Mô hình)
Mô hình chính: Logistic Regression (hồi quy logistic) trong sklearn pipeline.
- **Thiết lập**: solver=`liblinear`, penalty=`l2`, C=1.0, max_iter=2000.
- **Artifacts**: `outputs/logistic_pipeline.joblib`, `outputs/logistic_metrics.json`
- Ghi chú: `outputs/logistic_pipeline.joblib` là binary artifact (file nhị phân) và thường được `.gitignore` để repo gọn; có thể tái tạo bằng `python scripts/run_pipeline.py`.

### 7) Evaluation (Đánh giá)
Kết quả trên test set:
- **ROC AUC**: 0.803
- **Accuracy**: 0.752
- **Precision**: 0.349
- **Recall**: 0.638
- **F1**: 0.451
- **Confusion Matrix**: TN=191, FP=56, FN=17, TP=30

Diễn giải (interpretation - diễn giải):
- Recall cao giúp bắt được nhiều khách có khả năng churn (giảm FN), nhưng Precision thấp đồng nghĩa có nhiều cảnh báo nhầm (FP).
- Có thể tối ưu threshold hoặc dùng cost-sensitive tuning (tối ưu theo chi phí) tuỳ nghiệp vụ giữ chân.

![ROC Curve](figures/roc_curve.png)

![Confusion Matrix](figures/confusion_matrix.png)


### 8) Statistical Inference (Suy luận thống kê) bằng Odds Ratio
- `outputs/odds_ratio_table.csv`: OR + 95% CI + p-value
- `outputs/logit_summary.txt`: thống kê mô hình Logit (statsmodels)
- `outputs/odds_ratio_analysis.txt`: báo cáo diễn giải OR (data-driven)

![Forest plot Odds Ratio](figures/forest_plot_odds_ratio.png)

Ghi chú quan trọng về baseline (nhóm tham chiếu):
- Với statsmodels, categorical được dummy hoá bằng `get_dummies(..., drop_first=True)` nên mỗi biến dummy (ví dụ `Geography_Germany`) được hiểu **so với nhóm baseline** (nhóm bị drop, thường là category đầu tiên theo thứ tự).

Tiêu chí đọc nhanh ý nghĩa thống kê:
- **Có ý nghĩa** khi p-value < 0.05 và 95% CI **không** chứa 1.
- **Hiệu ứng**: OR>1 (tăng odds churn), OR<1 (giảm odds churn).

Top biến theo p-value (nhỏ nhất):

| feature | odds_ratio | ci_lower | ci_upper | p_value |
|---|---:|---:|---:|---:|
| OverTime_Yes | 7.2785 | 4.9777 | 10.6429 | 1.33e-24 |
| EnvironmentSatisfaction | 0.6476 | 0.5506 | 0.7618 | 1.56e-07 |
| NumCompaniesWorked | 1.2174 | 1.1284 | 1.3134 | 3.81e-07 |
| JobSatisfaction | 0.6614 | 0.5638 | 0.7759 | 3.84e-07 |
| BusinessTravel_Travel_Frequently | 6.7167 | 2.9945 | 15.0656 | 3.82e-06 |
| JobInvolvement | 0.5892 | 0.4635 | 0.7488 | 1.53e-05 |
| DistanceFromHome | 1.0465 | 1.0246 | 1.0688 | 2.44e-05 |
| YearsSinceLastPromotion | 1.1915 | 1.0969 | 1.2943 | 3.31e-05 |
| JobRole_Sales Representative | 7.1923 | 2.4411 | 21.1910 | 3.45e-04 |
| MaritalStatus_Single | 3.1158 | 1.5833 | 6.1315 | 1.00e-03 |

Diễn giải ngắn (interpretation - diễn giải):
- **Age**: OR>1 → tuổi tăng làm odds churn tăng (theo 1 năm).
- **IsActiveMember**: OR<1 → khách active giảm odds churn mạnh.
- **Geography_Germany**: OR>1 → nhóm Germany có odds churn cao hơn baseline của Geography.
- **Gender_Male**: OR<1 → nhóm Male có odds churn thấp hơn baseline của Gender.

### 9) Discussion & Limitations (Thảo luận & hạn chế)
- **Effect size scaling (tỉ lệ hoá hiệu ứng)**: OR của biến liên tục là theo 1 đơn vị; với `Balance`/`EstimatedSalary`, cần rescale (ví dụ theo 10k/100k) để diễn giải thực tiễn.
- **Causality (nhân quả)**: OR/Logit chỉ phản ánh liên hệ thống kê, không khẳng định nhân quả (có thể có confounding - biến nhiễu).
- **Model assumptions (giả định)**: tuyến tính trên log-odds; có thể bị ảnh hưởng bởi outliers và tương tác biến (interaction).
- **Threshold**: dùng 0.5 là mặc định; trong churn thường ưu tiên recall (giảm FN) tuỳ chi phí.

### 10) Conclusion & Recommendations (Kết luận & khuyến nghị)
Kết luận (data-driven - dựa trên dữ liệu):
- Mô hình Logistic đạt ROC AUC=0.803, Recall=0.638 trên test set.
Khuyến nghị hành động (actionable - có thể hành động):
- Tập trung tăng **IsActiveMember** (tăng tương tác/giao dịch) vì đây thường là yếu tố bảo vệ mạnh.
- Thiết kế chương trình giữ chân theo **Age** (nhóm tuổi cao) nếu EDA/OR cho thấy rủi ro cao.
- Phân tích riêng theo **Geography** (ví dụ Germany) để tìm nguyên nhân churn đặc thù vùng.

### 11) Reproducibility (Tái lập)
Chạy end-to-end pipeline:

```bash
python scripts/run_pipeline.py
```

Artifacts chính tạo ra:
- `outputs/eda_summary.json`, `outputs/logistic_metrics.json`, `outputs/logistic_pipeline.joblib`
- `outputs/odds_ratio_table.csv`, `outputs/logit_summary.txt`, `outputs/odds_ratio_analysis.txt`
- `PROJECT_REPORT.md`, và toàn bộ hình trong `figures/`

Sinh lại report nhanh (không train lại):

```bash
python scripts/generate_project_report.py
```
