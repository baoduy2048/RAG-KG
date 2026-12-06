# RAG-KG: Hỏi đáp pháp luật Sở hữu trí tuệ Việt Nam

Dự án xây dựng hệ thống hỏi đáp về **Luật Sở hữu trí tuệ Việt Nam** cùng các nghị định, thông tư hướng dẫn. Dự án so sánh hai cách tiếp cận Retrieval-Augmented Generation (RAG):

- **Hệ thống A: RAG dùng vector (baseline).** Văn bản luật được chia thành đoạn nhỏ, nhúng thành vector và lưu vào FAISS. Khi có câu hỏi, hệ thống tìm các đoạn liên quan nhất rồi đưa cho Gemini sinh câu trả lời.
- **Hệ thống B: RAG dùng Knowledge Graph.** Văn bản luật được tách theo cấu trúc pháp lý (Phần, Chương, Mục, Điều, Khoản, Điểm), bóc tách thực thể như phí, lệ phí, trích dẫn điều luật, rồi lưu vào Neo4j dưới dạng đồ thị kèm vector index.

## Mục lục

- [Cấu trúc dự án](#cấu-trúc-dự-án)
- [Dữ liệu](#dữ-liệu)
- [Cài đặt](#cài-đặt)
- [Cấu hình khoá bí mật](#cấu-hình-khoá-bí-mật)
- [Cách chạy](#cách-chạy)
- [Đánh giá](#đánh-giá)
- [Công nghệ](#công-nghệ)

## Cấu trúc dự án

```
RAG-KG/
├── base.ipynb                   # Hệ thống A: PDF → làm sạch → FAISS → Gemini, kèm đánh giá
├── data.ipynb                   # Hệ thống B: nạp tài liệu vào Neo4j (bản đầu)
├── data_fix.ipynb               # Hệ thống B: bản sửa, xử lý HTML trong JSON, lưu text đã trích xuất
├── crawlipo.ipynb               # Crawl trang Sáng chế/GPHI của Cục Sở hữu trí tuệ
│
├── items/                       # Nút của đồ thị Luật SHTT
├── relationships/               # Cạnh giữa các nút
├── nghị định/                   # Văn bản nghị định gốc (PDF, DOC)
├── thông tư/                    # Văn bản thông tư gốc (PDF, TXT)
├── he_thong_A_cleaned.txt       # Văn bản hợp nhất Luật SHTT đã làm sạch, đầu vào của Hệ thống A
├── ipvietnam_crawled_data.json  # Dữ liệu crawl, dạng HTML
├── sang_che.json                # Dữ liệu crawl, dạng văn bản thuần
│
├── question.json                # Bộ câu hỏi và đáp án chuẩn
├── ket_qua_tung_buoc*.csv       # Câu trả lời của hệ thống so với đáp án chuẩn
├── monitoring_results.csv       # Câu trả lời kèm thời điểm chạy
├── chi_tiet_retrieval_sys2.csv  # Đánh giá retrieval: ID mong đợi so với ID tìm thấy
│
├── requirements.txt
└── .env.example                 # Mẫu biến môi trường
```

## Dữ liệu

### Nguồn

| Nguồn | Vị trí |
|---|---|
| Văn bản hợp nhất Luật Sở hữu trí tuệ (Luật 50/2005/QH11, sửa đổi năm 2009, 2019 và 2022) | `he_thong_A_cleaned.txt`, `items/`, `relationships/` |
| Nghị định hướng dẫn | `nghị định/` |
| Thông tư hướng dẫn | `thông tư/` |
| Trang Sáng chế/GPHI của Cục SHTT ([ipvietnam.gov.vn](https://www.ipvietnam.gov.vn/web/guest/sang-che-gphi)) | `ipvietnam_crawled_data.json`, `sang_che.json` |

### Đồ thị Luật SHTT

Thứ bậc các nút:

```
Phần ─▶ Chương ─▶ Mục ─▶ Điều ─▶ Khoản ─▶ Điểm
                    (amend_supplement: ghi chú sửa đổi, bổ sung, gắn được vào mọi cấp)
```

| File | Số nút |
|---|---:|
| `items/part.json` (Phần) | 6 |
| `items/chapter.json` (Chương) | 18 |
| `items/section.json` (Mục) | 29 |
| `items/article.json` (Điều) | 237 |
| `items/clause.json` (Khoản) | 766 |
| `items/point.json` (Điểm) | 513 |
| `items/amend_supplement.json` (Sửa đổi, bổ sung) | 228 |

Mỗi nút có dạng:

```json
{"id": "article_15", "type": "article", "key": 15, "symbol": "Điều 1", "content": "Phạm vi điều chỉnh: ..."}
```

Mỗi cạnh trong `relationships/relationships_<cha>_<con>.json` có dạng:

```json
{"type": "HAS_CLAUSE.", "from": "article_19", "to": "clause_20"}
```

Các loại cạnh gồm `HAS_CHAPTER`, `HAS_SECTION`, `HAS_ARTICLE`, `HAS_CLAUSE`, `HAS_POINT` và `HAS_AMEND_SUPPLEMENT`.

### Bộ câu hỏi đánh giá

`question.json` theo định dạng JSON Lines, mỗi dòng là một cặp câu hỏi và đáp án chuẩn:

```json
{"question": "Nhãn hiệu được bảo hộ khi nào?", "answer": "Căn cứ theo quy định tại Điều 72 ..."}
```

## Cài đặt

Các notebook được viết cho **Google Colab**: dùng đường dẫn `/content/...` và các lệnh `!pip`, `!apt-get`. Nếu chạy trên máy cá nhân:

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Linux/macOS
pip install -r requirements.txt
```

Hệ thống B cần thêm công cụ hệ thống để OCR bản scan và đọc file `.doc` (Ubuntu/Colab):

```bash
sudo apt-get install -y tesseract-ocr tesseract-ocr-vie poppler-utils antiword
```

## Cấu hình khoá bí mật

Notebook **không chứa** khoá API hay mật khẩu. Các giá trị được đọc theo thứ tự sau:

1. File `.env` ở thư mục gốc dự án (qua `python-dotenv`)
2. Biến môi trường của hệ thống
3. **Colab Secrets**: biểu tượng 🔑 ở thanh bên trái Colab. Thêm secret cùng tên và bật *Notebook access*.

| Biến | Dùng cho | Bắt buộc |
|---|---|---|
| `GOOGLE_API_KEY` | Gemini sinh câu trả lời (Hệ thống A) | Có |
| `NEO4J_URI` | Địa chỉ Neo4j, ví dụ `neo4j+s://xxxx.databases.neo4j.io` | Có |
| `NEO4J_USER` | Tên đăng nhập Neo4j, mặc định `neo4j` | Không |
| `NEO4J_PASSWORD` | Mật khẩu Neo4j | Có |

Khi chạy trên máy cá nhân:

```bash
cp .env.example .env   # rồi điền giá trị thật vào .env
```

File `.env` đã có trong `.gitignore`. Không commit file này.

## Cách chạy

### Hệ thống A: RAG với FAISS và Gemini

Mở [base.ipynb](base.ipynb) và chạy lần lượt:

1. **`LegalDataIngestor`**: đọc PDF bằng PyMuPDF, loại bỏ header/footer và số trang, làm sạch văn bản. Kết quả là `he_thong_A_cleaned.txt`.
2. **`LegalVectorStore`**: chia văn bản thành chunk khoảng 1000 ký tự, nhúng bằng `bkai-foundation-models/vietnamese-bi-encoder` và lưu FAISS index vào `faiss_baseline/`.
3. **Cell cấu hình API key**: đọc `GOOGLE_API_KEY`.
4. **`LegalChatSystem`**: tải FAISS, lấy 5 đoạn liên quan nhất và sinh câu trả lời bằng Gemini qua LangChain LCEL.
5. **`LegalEvaluator`**: chạy toàn bộ bộ câu hỏi, đo độ trễ và xuất kết quả ra CSV.

### Hệ thống B: Knowledge Graph với Neo4j

1. Tạo một database Neo4j, ví dụ một instance miễn phí trên [Neo4j AuraDB](https://neo4j.com/cloud/aura/), rồi cấu hình các biến `NEO4J_*`.
2. Mở [data_fix.ipynb](data_fix.ipynb) và chạy cell tạo thư mục. Sau đó tải dữ liệu vào:

   | Thư mục | Loại dữ liệu |
   |---|---|
   | `/content/my_json` | File JSON |
   | `/content/my_docs` | File DOC, DOCX |
   | `/content/my_pdfs` | PDF có lớp văn bản |
   | `/content/my_scans` | PDF dạng ảnh scan, sẽ được OCR bằng Tesseract |

3. Chạy `main()`. Notebook sẽ:
   - tạo index, constraint và vector index 384 chiều với độ đo cosine;
   - tách văn bản luật theo *Điều* (các tài liệu khác được chia chunk 500 ký tự);
   - nhúng bằng `paraphrase-multilingual-MiniLM-L12-v2`;
   - bóc tách phí, lệ phí và trích dẫn điều luật bằng regex;
   - ghi các nút `LegalDocument`, `Article`, `Chunk`, ... vào Neo4j;
   - lưu văn bản đã trích xuất vào `/content/my_extracted_text` để kiểm tra chất lượng OCR.

[data.ipynb](data.ipynb) là phiên bản đầu của notebook này và được giữ lại để tham khảo.

### Thu thập dữ liệu

[crawlipo.ipynb](crawlipo.ipynb) crawl trang Sáng chế/GPHI của Cục SHTT, tách nội dung theo tiêu đề chính và tiêu đề phụ, lưu HTML vào `ipvietnam_crawled_data.json`, sau đó chuyển sang văn bản thuần trong `sang_che.json`.

## Đánh giá

| File | Nội dung |
|---|---|
| `ket_qua_tung_buoc.csv`, `ket_qua_tung_buoc (1).csv` | STT, câu hỏi, câu trả lời của hệ thống, đáp án chuẩn |
| `monitoring_results.csv` | Như trên, thêm thời điểm chạy |
| `chi_tiet_retrieval_sys2.csv` | Đánh giá bước retrieval: ID mong đợi, ID FAISS tìm thấy, có khớp hay không |

## Công nghệ

| Thành phần | Công cụ |
|---|---|
| Framework RAG | LangChain (LCEL, text splitters, community, huggingface, google-genai) |
| Embedding | `bkai-foundation-models/vietnamese-bi-encoder`, `paraphrase-multilingual-MiniLM-L12-v2` |
| LLM | Google Gemini |
| Lưu trữ | FAISS (vector), Neo4j (đồ thị và vector index) |
| Xử lý tài liệu | PyMuPDF, pypdf, python-docx, Tesseract OCR, pdf2image, antiword |
| Crawl | requests, BeautifulSoup |
