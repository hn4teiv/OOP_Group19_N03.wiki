Cài đặt

## Yêu cầu hệ thống:
Java Development Kit (JDK): phiên bản 8 trở lên.
JavaFX: Tích hợp vào dự án.
IDE khuyến nghị: IntelliJ IDEA, Eclipse hoặc NetBeans.
## Hướng dẫn cài đặt:
1. Clone dự án từ Git:
bash
Sao chép mã
git clone <repository-url>
cd <project-directory>
2. Cấu hình môi trường JavaFX:
* Thêm JavaFX SDK vào đường dẫn dự án.
* Cấu hình các VM Options như sau:
css
Sao chép mã
--module-path <path-to-javafx-sdk> --add-modules javafx.controls,javafx.fxml
3. Chạy ứng dụng:
* Từ IDE, chạy file Main.java để khởi động ứng dụng JavaFX.