Phần 1 - Phân tích: Tại sao không cần ghi rõ số phiên bản (version)?
Trong Spring Boot, khi thêm các thư viện thuộc hệ sinh thái (như các Starter), chúng ta không cần ghi rõ số phiên bản vì cơ chế Quản lý phụ thuộc tập trung (Dependency Management):

Spring Boot Parent/BOM: Spring Boot cung cấp một danh sách các thư viện đã được kiểm tra và xác nhận là tương thích hoàn toàn với nhau, gọi là Bill of Materials (BOM).

Đảm bảo tính tương thích: Việc không ghi version giúp tránh tình trạng "xung đột phiên bản" (Jar Hell). Khi bạn nâng cấp phiên bản Spring Boot của dự án, các thư viện đi kèm sẽ tự động được nâng cấp lên phiên bản phù hợp nhất.

Cấu hình tối giản: Giúp file build.gradle gọn gàng hơn, lập trình viên chỉ cần quan tâm mình cần "tính năng" gì (Starter nào) thay vì phải đi tìm số phiên bản cụ thể trên Maven Central.

Phần 2 - Thực thi: Chỉnh sửa file build.gradle
dependencies {
// 1. Validation: Cần thiết để kiểm tra dữ liệu thuốc ở cả thời điểm compile và runtime
implementation 'org.springframework.boot:spring-boot-starter-validation'

    // 2. Lombok: Cần cấu hình đặc biệt để trình biên dịch xử lý các Annotation
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'

    // Nếu bạn cần dùng Lombok trong các bài kiểm tra (Test), hãy thêm dòng dưới đây:
    testCompileOnly 'org.projectlombok:lombok'
    testAnnotationProcessor 'org.projectlombok:lombok'
}