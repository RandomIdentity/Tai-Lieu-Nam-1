# Struct 
Bài 1: Tính diện tích hình chữ nhật
- Định nghĩa 1 struct CauHoi, thông tin gồm: câu hỏi, 4 đáp án 1-2-3-4 và đáp án đúng
- Viết chương trình cho phép thí sinh làm bài thi trắc nghiệm và hiển thị kết quả thi tương ứng


Bài 2: Danh sách tuyển thủ
- Đọc từ file "inputBai2.txt" thông tin cá nhân của các tuyển thủ Liên Minh Huyền Thoại.
- File có định dạng:
    - Dòng đầu tiên là số n - số lượng tuyển thủ.
    - Tiếp theo, có n cụm thông tin, mỗi cụm bao gồm: Tên tuyển thủ, tuổi, vị trí thi đấu, đội tuyển, quốc gia.
- Xây dựng struct để lưu trữ thông tin này thành một mảng, sau đó in ra màn hình và ghi vào file "outputBai2.txt".

Bài 3: 
- Sử dụng struct từ bài tập 2 để lưu trữ thông tin tuyển thủ.
- Viết chương trình cho phép người dùng nhập thông tin cho nhiều tuyển thủ và lưu trữ vào một mảng struct.
- In danh sách tuyển thủ ra màn hình và ghi vào file "outputBai3.txt" theo định dạng bảng.

# Mang hai chieu
Bài 4: 
- Định nghĩa struct SinhVien:
    - maSV (chuỗi): Mã sinh viên.
    - hoTen (chuỗi): Họ và tên sinh viên.
    - diemThi (mảng 2 chiều số thực): Ma trận 2 chiều lưu trữ điểm thi của 3 môn học.
- Đọc dữ liệu từ file:
    - Tạo một file văn bản chứa thông tin của sinh viên (mã sinh viên, họ tên và điểm thi).
    - Viết chương trình đọc dữ liệu từ file và lưu trữ vào một mảng các struct SinhVien.
- Tính điểm trung bình:
    - Viết hàm tính điểm trung bình của từng sinh viên.
    - In ra danh sách sinh viên và điểm trung bình của họ.
- Ghi dữ liệu vào file:
    - Viết chương trình ghi danh sách sinh viên và điểm trung bình của họ vào một file văn bản mới.