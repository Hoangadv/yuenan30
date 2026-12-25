# 越南语 30 天

Web app dạy người Trung Quốc đọc tiếng Việt trong 30 ngày: chữ cái, 6 thanh điệu, ghép vần, từ và câu, có phát âm và bài tập.

Trang tĩnh, không cần build. Chạy thử: `python3 -m http.server` rồi mở http://localhost:8000

- `index.html`: toàn bộ app và nội dung bài học
- `voice-v2.mp3`, `voice-v2.json`: âm thanh các từ và vị trí từng đoạn (byte, tính sau thẻ ID3)
- `fonts/`: Be Vietnam Pro (SIL OFL 1.1)

Tiến độ học lưu trong trình duyệt của người học. Giọng đọc tổng hợp bằng [VieNeu-TTS v3 Turbo](https://huggingface.co/pnnbao-ump/VieNeu-TTS-v3-Turbo) (Apache 2.0).
