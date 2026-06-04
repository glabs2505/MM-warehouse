# Semantic Chunking for n8n

## Ý tưởng từ dự án "Understand-Anything"
Thay vì cắt văn bản một cách thô bạo theo số ký tự (làm mất nghĩa ở giữa câu), chúng ta sẽ ưu tiên cắt tại các điểm ngắt tự nhiên như dấu xuống dòng (`\n\n`) hoặc dấu chấm câu.

## Code Node (n8n)
Dưới đây là đoạn code anh có thể dán vào node **Code** trong n8n để chia nhỏ văn bản dài trước khi gửi cho Gemini/OpenAI.

```javascript
// Cấu hình
const MAX_LENGTH = 2000; // Số ký tự tối đa mỗi chunk
const text = items[0].json.text; // Giả sử văn bản nằm trong field 'text'

function semanticChunking(input, limit) {
  const chunks = [];
  let currentChunk = "";
  
  // Chia nhỏ theo đoạn văn trước
  const paragraphs = input.split(/\n\n/);
  
  for (let para of paragraphs) {
    if ((currentChunk + para).length < limit) {
      currentChunk += (para + "\n\n");
    } else {
      if (currentChunk) chunks.push({ json: { chunk: currentChunk.trim() } });
      currentChunk = para + "\n\n";
    }
  }
  
  if (currentChunk) chunks.push({ json: { chunk: currentChunk.trim() } });
  return chunks;
}

return semanticChunking(text, MAX_LENGTH);
```

## Sơ đồ vận hành

```mermaid
graph LR
    A[Văn bản dài] --> B{Code Node: Semantic Split}
    B -->|Chunk 1| C[Gemini AI]
    B -->|Chunk 2| C
    B -->|Chunk 3| C
    C --> D[Tổng hợp kết quả cuối]
```
