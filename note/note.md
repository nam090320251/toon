# Tài liệu phân tích Project TOON

## 1. Tổng quan về Project

**TOON (Token-Oriented Object Notation)** là một định dạng dữ liệu được thiết kế đặc biệt để tối ưu hóa cho các mô hình ngôn ngữ lớn (LLM - Large Language Models). Đây là một cách mã hóa dữ liệu JSON thành định dạng nhỏ gọn hơn, dễ đọc hơn và tiết kiệm token hơn khi sử dụng với AI.

**Thông tin cơ bản:**
- **Tên project**: @toon-format/monorepo
- **Phiên bản**: 1.0.0
- **Ngôn ngữ**: TypeScript
- **License**: MIT
- **Tác giả**: Johann Schopplich
- **Website**: https://toonformat.dev
- **Repository**: https://github.com/toon-format/toon

## 2. Vấn đề TOON giải quyết

### 2.1. Tại sao cần TOON?

Khi làm việc với LLM (như ChatGPT, Claude, v.v.), chúng ta thường cần truyền dữ liệu lớn vào prompt. Tuy nhiên:

- **JSON tiêu tốn nhiều token**: JSON có cú pháp dài dòng với nhiều dấu ngoặc, dấu phẩy, dấu ngoặc kép
- **Token = Chi phí**: Mỗi token API của LLM đều có giá, context window lớn hơn = chi phí cao hơn
- **JSON không tối ưu cho AI**: Cấu trúc lặp đi lặp lại các key trong mảng làm tăng kích thước

### 2.2. Ví dụ so sánh

**Dữ liệu JSON** (316 tokens):
```json
{
  "hikes": [
    {
      "id": 1,
      "name": "Blue Lake Trail",
      "distanceKm": 7.5,
      "elevationGain": 320,
      "companion": "ana",
      "wasSunny": true
    },
    {
      "id": 2,
      "name": "Ridge Overlook",
      "distanceKm": 9.2,
      "elevationGain": 540,
      "companion": "luis",
      "wasSunny": false
    }
  ]
}
```

**Cùng dữ liệu ở định dạng TOON** (chỉ ~180 tokens, tiết kiệm ~43%):
```toon
hikes[2]{id,name,distanceKm,elevationGain,companion,wasSunny}:
  1,Blue Lake Trail,7.5,320,ana,true
  2,Ridge Overlook,9.2,540,luis,false
```

## 3. Đặc điểm chính của TOON

### 3.1. Các tính năng nổi bật

1. **Tiết kiệm token**: Thường giảm 30-60% token so với JSON có format
2. **Thân thiện với LLM**:
   - Cú pháp rõ ràng với độ dài mảng (`[N]`) và danh sách trường (`{field1,field2}`)
   - Giúp LLM dễ dàng validate và parse dữ liệu
3. **Cú pháp tối giản**: Loại bỏ các dấu ngoặc, dấu phẩy không cần thiết
4. **Cấu trúc theo indentation**: Giống YAML, sử dụng khoảng trắng thay vì dấu ngoặc
5. **Mảng dạng bảng (Tabular arrays)**: Khai báo key một lần, dữ liệu thành các hàng
6. **Key folding**: Có thể gộp các chuỗi key lồng nhau thành dạng `data.metadata.items`

### 3.2. Hiệu quả so với các định dạng khác

Theo benchmark trên 209 câu hỏi với 4 model LLM:

```
Hiệu quả (Độ chính xác / 1K tokens):
TOON           ████████████████████   26.9  │  73.9% acc  │  2,744 tokens
JSON compact   █████████████████░░░   22.9  │  70.7% acc  │  3,081 tokens
YAML           ██████████████░░░░░░   18.6  │  69.0% acc  │  3,719 tokens
JSON           ███████████░░░░░░░░░   15.3  │  69.7% acc  │  4,545 tokens
XML            ██████████░░░░░░░░░░   13.0  │  67.1% acc  │  5,167 tokens
```

TOON đạt **73.9% độ chính xác** trong khi sử dụng **ít hơn 39.6% token** so với JSON.

## 4. Cấu trúc Project

### 4.1. Kiến trúc Monorepo

Project được tổ chức dưới dạng monorepo với pnpm workspace:

```
toon/
├── packages/
│   ├── toon/              # Core library - encode/decode TOON format
│   │   ├── src/
│   │   │   ├── encode/    # Encoding logic
│   │   │   ├── decode/    # Decoding logic
│   │   │   ├── shared/    # Shared utilities
│   │   │   └── index.ts   # Main exports
│   │   └── test/          # Unit tests
│   └── cli/               # Command-line interface
│       ├── src/
│       └── bin/
├── benchmarks/            # Performance benchmarks
├── README.md             # Documentation
├── SPEC.md              # Link to spec repository
└── package.json         # Root package configuration
```

### 4.2. Các package chính

#### Package 1: @toon-format/toon (Core Library)

**Mục đích**: Thư viện chính để encode/decode giữa JSON và TOON

**File chính**:
- `src/index.ts`: Export 2 hàm chính `encode()` và `decode()`
- `src/encode/`: Logic chuyển đổi từ JavaScript value sang TOON
  - `encoders.ts`: Các encoder cho từng kiểu dữ liệu
  - `normalize.ts`: Chuẩn hóa giá trị đầu vào
  - `folding.ts`: Key folding logic
  - `writer.ts`: Write TOON string
- `src/decode/`: Logic parse TOON thành JavaScript value
  - `decoders.ts`: Các decoder cho từng cấu trúc
  - `parser.ts`: Parse logic
  - `scanner.ts`: Scan và tokenize
  - `validation.ts`: Validate TOON syntax
  - `expand.ts`: Path expansion logic

**Dependencies**: Không có dependencies runtime (chỉ dev dependencies)

#### Package 2: @toon-format/cli

**Mục đích**: Command-line tool để convert giữa JSON và TOON

**Dependencies**:
- `citty`: CLI framework
- `consola`: Console logger
- `tokenx`: Token counting

**Binary**: `toon` command

## 5. Cách sử dụng TOON

### 5.1. Cài đặt

#### Sử dụng CLI (không cần cài đặt):
```bash
# Convert JSON sang TOON
npx @toon-format/cli input.json -o output.toon

# Pipe từ stdin
echo '{"name": "Ada", "role": "dev"}' | npx @toon-format/cli
```

#### Cài đặt thư viện TypeScript:
```bash
npm install @toon-format/toon
# hoặc
pnpm add @toon-format/toon
# hoặc
yarn add @toon-format/toon
```

### 5.2. Sử dụng API trong TypeScript/JavaScript

#### Encode (JSON → TOON):

```typescript
import { encode } from '@toon-format/toon'

// Ví dụ 1: Object đơn giản
const data = {
  id: 123,
  name: 'Ada',
  active: true
}
console.log(encode(data))
// Output:
// id: 123
// name: Ada
// active: true

// Ví dụ 2: Mảng các object
const users = {
  users: [
    { id: 1, name: 'Alice', role: 'admin' },
    { id: 2, name: 'Bob', role: 'user' }
  ]
}
console.log(encode(users))
// Output:
// users[2]{id,name,role}:
//   1,Alice,admin
//   2,Bob,user

// Ví dụ 3: Với options
const encoded = encode(data, {
  indent: 4,              // 4 spaces indent (default: 2)
  delimiter: '\t',        // Tab delimiter (default: ',')
  keyFolding: 'safe'      // Enable key folding (default: 'off')
})
```

#### Decode (TOON → JSON):

```typescript
import { decode } from '@toon-format/toon'

const toonString = `
users[2]{id,name,role}:
  1,Alice,admin
  2,Bob,user
`

const data = decode(toonString)
console.log(data)
// Output:
// {
//   users: [
//     { id: 1, name: 'Alice', role: 'admin' },
//     { id: 2, name: 'Bob', role: 'user' }
//   ]
// }

// Với options
const decoded = decode(toonString, {
  strict: false,          // Disable strict validation (default: true)
  expandPaths: 'safe'     // Enable path expansion (default: 'off')
})
```

### 5.3. Sử dụng CLI

#### Các tùy chọn CLI:

| Option | Mô tả |
|--------|-------|
| `-o, --output <file>` | File đầu ra (nếu không có sẽ in ra stdout) |
| `-e, --encode` | Bắt buộc chế độ encode |
| `-d, --decode` | Bắt buộc chế độ decode |
| `--delimiter <char>` | Delimiter: `,`, `\t`, hoặc `\|` |
| `--indent <number>` | Kích thước indentation (default: 2) |
| `--stats` | Hiển thị token count và savings |
| `--no-strict` | Tắt strict validation khi decode |
| `--key-folding <mode>` | Key folding mode: `off`, `safe` |
| `--expand-paths <mode>` | Path expansion: `off`, `safe` |

#### Ví dụ sử dụng CLI:

```bash
# Auto-detect từ extension file
npx @toon-format/cli input.json -o output.toon
npx @toon-format/cli data.toon -o output.json

# Output ra stdout
npx @toon-format/cli input.json

# Pipe từ stdin
cat data.json | npx @toon-format/cli
echo '{"name": "Ada"}' | npx @toon-format/cli

# Hiển thị thống kê token
npx @toon-format/cli data.json --stats -o output.toon

# Sử dụng tab delimiter
npx @toon-format/cli data.json --delimiter "\t" -o output.toon

# Pipe delimiter
npx @toon-format/cli data.json --delimiter "|" -o output.toon

# Decode với lenient mode
npx @toon-format/cli data.toon --no-strict -o output.json

# Enable key folding
npx @toon-format/cli data.json --key-folding safe -o output.toon
```

## 6. Syntax TOON chi tiết

### 6.1. Objects (Đối tượng)

**Object đơn giản:**
```typescript
{ id: 123, name: 'Ada', active: true }
```
→
```toon
id: 123
name: Ada
active: true
```

**Object lồng nhau:**
```typescript
{
  user: {
    id: 123,
    name: 'Ada'
  }
}
```
→
```toon
user:
  id: 123
  name: Ada
```

### 6.2. Arrays (Mảng)

#### Mảng primitive (inline):
```typescript
{ tags: ['admin', 'ops', 'dev'] }
```
→
```toon
tags[3]: admin,ops,dev
```

#### Mảng objects (dạng bảng):
```typescript
{
  items: [
    { sku: 'A1', qty: 2, price: 9.99 },
    { sku: 'B2', qty: 1, price: 14.5 }
  ]
}
```
→
```toon
items[2]{sku,qty,price}:
  A1,2,9.99
  B2,1,14.5
```

**Điều kiện để dùng dạng bảng:**
- Tất cả objects phải có cùng tập hợp fields
- Chỉ chứa giá trị primitive (string, number, boolean, null)

#### Mảng không đồng nhất (list format):
```typescript
{ items: [1, { a: 1 }, 'text'] }
```
→
```toon
items[3]:
  - 1
  - a: 1
  - text
```

#### Mảng của mảng:
```typescript
{ pairs: [[1, 2], [3, 4]] }
```
→
```toon
pairs[2]:
  - [2]: 1,2
  - [2]: 3,4
```

#### Empty arrays và objects:
```typescript
{ items: [] }  →  items[0]:
[]            →  [0]:
{}            →  (empty output)
{ config: {} } →  config:
```

### 6.3. Key Folding (Gộp key)

**Không có key folding:**
```toon
data:
  metadata:
    items[2]: a,b
```

**Với key folding:**
```toon
data.metadata.items[2]: a,b
```

**Sử dụng:**
```typescript
const data = { data: { metadata: { items: ['a', 'b'] } } }

// Encode với key folding
const toon = encode(data, { keyFolding: 'safe' })
// → "data.metadata.items[2]: a,b"

// Decode với path expansion để restore structure
const restored = decode(toon, { expandPaths: 'safe' })
// → { data: { metadata: { items: ['a', 'b'] } } }
```

### 6.4. Delimiters

TOON hỗ trợ 3 loại delimiter:

1. **Comma (`,`)** - Default
2. **Tab (`\t`)** - Thường tiết kiệm token hơn
3. **Pipe (`|`)** - Trung bình

**Ví dụ với tab delimiter:**
```toon
items[2	]{sku	name	qty	price}:
  A1	Widget	2	9.99
  B2	Gadget	1	14.5
```

**Ví dụ với pipe delimiter:**
```toon
items[2|]{sku|name|qty|price}:
  A1|Widget|2|9.99
  B2|Gadget|1|14.5
```

### 6.5. Quoting Rules (Quy tắc quote)

TOON chỉ quote string khi cần thiết:

**Object keys**: Quote nếu không phải identifier (chứa space, ký tự đặc biệt):
- Unquoted: `id`, `userName`, `user_name`, `user.name`
- Quoted: `"user name"`, `"order-id"`, `"123"`

**String values**: Quote khi:
- Empty string: `""`
- Leading/trailing spaces: `" padded "`
- Chứa delimiter, colon, quote, backslash
- Giống boolean/number/null: `"true"`, `"42"`, `"null"`
- Giống structural token: `"[5]"`, `"{key}"`

**Ví dụ:**
```toon
name: hello world          # OK - inner spaces
note: "hello, world"       # Quote - có comma
items[2]: "true",true      # Quote string "true" vs boolean true
```

### 6.6. Type Conversions

TOON tự động convert một số kiểu:

| Input | Output |
|-------|--------|
| `NaN`, `±Infinity` | `null` |
| `BigInt` | Number hoặc quoted string |
| `Date` | ISO string: `"2025-01-01T00:00:00.000Z"` |
| `undefined`, `function`, `symbol` | `null` |

## 7. Khi nào nên/không nên dùng TOON

### 7.1. Nên dùng TOON khi:

✅ **Dữ liệu tabular/uniform arrays**: Mảng các object có cùng cấu trúc
- Ví dụ: danh sách users, products, transactions

✅ **Làm việc với LLM**: Muốn tiết kiệm token khi gửi data vào prompt
- Giảm chi phí API
- Tăng context window có thể sử dụng

✅ **Cần validation**: TOON có built-in length và field validation
- `[N]` giúp LLM track số lượng items
- `{fields}` giúp validate structure

### 7.2. Không nên dùng TOON khi:

❌ **Deeply nested structures**: Dữ liệu lồng sâu nhiều cấp
- JSON compact có thể hiệu quả hơn

❌ **Non-uniform data**: Dữ liệu không đồng nhất (~40-60% tabular)
- Token savings giảm đi

❌ **Pure tabular data**: Chỉ là bảng phẳng không có nested
- CSV nhỏ hơn TOON (TOON overhead ~5-10%)

❌ **Latency-critical**: Nếu tốc độ response quan trọng nhất
- Một số model xử lý JSON nhanh hơn dù TOON ít token

## 8. Sử dụng TOON với LLM Prompts

### 8.1. Gửi TOON vào LLM (Input)

Wrap data trong code block với label `toon`:

````markdown
Data trong TOON format (2-space indent):

```toon
users[3]{id,name,role,lastLogin}:
  1,Alice,admin,2025-01-15T10:30:00Z
  2,Bob,user,2025-01-14T15:22:00Z
  3,Charlie,user,2025-01-13T09:45:00Z
```

Question: How many admin users are there?
````

### 8.2. Yêu cầu LLM generate TOON (Output)

Cần explicit hơn, show expected header:

````markdown
Task: Return only users with role "user" as TOON.

Format rules:
- 2-space indent
- [N] matches actual row count
- Use same header structure

Expected output:
```toon
users[N]{id,name,role,lastLogin}:
  ...rows...
```
````

**Tip**: Với bảng lớn, dùng tab delimiter và nói với model "fields are tab-separated" để tối ưu hơn.

## 9. Development

### 9.1. Setup môi trường

```bash
# Clone repository
git clone https://github.com/toon-format/toon.git
cd toon

# Install dependencies
pnpm install

# Build packages
pnpm build

# Run tests
pnpm test

# Run linter
pnpm lint
```

### 9.2. Cấu trúc code

**Encoding workflow**:
1. `normalizeValue()`: Chuẩn hóa input (handle Date, BigInt, undefined, etc.)
2. `encodeValue()`: Quyết định encoder phù hợp
3. Các encoder riêng cho từng type (object, array, primitive)
4. `Writer`: Write output string với indentation

**Decoding workflow**:
1. `toParsedLines()`: Scan và tokenize TOON string
2. `LineCursor`: Navigate qua các lines
3. `decodeValueFromLines()`: Parse từng cấu trúc
4. `expandPathsSafe()`: (Optional) Expand dotted paths

### 9.3. Testing

```bash
# Run all tests
pnpm test

# Run tests in watch mode
pnpm test --watch

# Type checking
pnpm test:types
```

## 10. Tài nguyên tham khảo

### 10.1. Documentation chính thức

- **Website**: https://toonformat.dev
- **Specification**: https://github.com/toon-format/spec
- **Full Spec Document**: https://github.com/toon-format/spec/blob/main/SPEC.md
- **Changelog**: https://github.com/toon-format/spec/blob/main/CHANGELOG.md
- **Conformance Tests**: https://github.com/toon-format/spec/tree/main/tests

### 10.2. Playgrounds

Thử nghiệm TOON trực tuyến:
- **Format Tokenization Playground**: https://www.curiouslychase.com/playground/format-tokenization-exploration
- **TOON Tools**: https://toontools.vercel.app/

### 10.3. Implementations khác

TOON đã có implementations cho nhiều ngôn ngữ:
- **.NET**: toon-dotnet (in development)
- **Python**: toon-python (in development)
- **Rust**: toon-rust (in development)
- **Go**: gotoon (in development)
- **Dart**: toon-dart (in development)
- **PHP**: toon-php
- **Ruby**: toon-ruby
- **Swift**: TOONEncoder
- Và nhiều ngôn ngữ khác...

## 11. Kết luận

TOON là một công cụ mạnh mẽ để tối ưu hóa việc làm việc với LLM. Với khả năng giảm 30-60% token so với JSON, TOON giúp:

- **Tiết kiệm chi phí** API của LLM
- **Tăng hiệu quả** với context window lớn hơn
- **Cải thiện độ chính xác** với built-in validation
- **Dễ đọc hơn** cho cả con người và AI

Project có kiến trúc rõ ràng, documentation đầy đủ, và được maintain tích cực. Nếu bạn đang làm việc với LLM và có nhu cầu truyền dữ liệu structured, TOON là một lựa chọn đáng cân nhắc.

---

**Phiên bản tài liệu**: 1.0.0
**Ngày cập nhật**: 2025-11-17
**Tác giả phân tích**: Claude AI
