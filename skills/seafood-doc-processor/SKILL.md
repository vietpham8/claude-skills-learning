---
name: seafood-doc
description: Đọc tài liệu xuất khẩu thủy sản (invoice, packing list, spec sheet) và trích xuất thông tin cấu trúc
argument-hint: "<file-path>"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Write
model: sonnet
---

# Seafood Document Processor

## Mục đích
Tự động trích xuất thông tin từ tài liệu xuất khẩu thủy sản:
- Invoice / Commercial Invoice
- Packing List
- Spec Sheet / Product Specification
- Purchase Order

## Cách dùng
```
/seafood-doc invoice.xlsx
/seafood-doc "Hasaco/PO-2026-001.pdf"
/seafood-doc packing_list.docx
```

## Thông tin cần trích xuất

### Từ Invoice:
- Buyer / Seller
- Invoice number & date
- Product name, species, form, size
- Quantity (kg / carton / MT)
- Unit price & total value (USD)
- Payment terms
- Port of loading / discharge

### Từ Packing List:
- Carton count & net/gross weight
- Size distribution
- Production date / Best before date
- Cold chain requirements

### Từ Spec Sheet:
- Species (scientific name)
- Processing form (IQF fillet, HOSO, PDTO...)
- Size grade / count per kg
- Glazing % / moisture %
- Certifications (ASC, BAP, MSC, EU)
- Storage temperature

## Output format

Trả về JSON structured data:
```json
{
  "doc_type": "invoice",
  "date": "2026-04-03",
  "buyer": "Dylan",
  "supplier": "Hasaco",
  "products": [
    {
      "name": "Pangasius fillet IQF",
      "species": "Pangasius",
      "form": "IQF fillet",
      "size": "170-220g",
      "quantity": 20000,
      "unit": "kg",
      "price_usd_kg": 2.85
    }
  ],
  "incoterms": "FOB",
  "port": "Ho Chi Minh City",
  "total_usd": 57000
}
```

## Notes
- Hỗ trợ tiếng Việt và tiếng Anh
- Nếu file là PDF scan (ảnh) → báo user cần dùng OCR tool
- Luôn xác nhận với user trước khi ghi vào database
