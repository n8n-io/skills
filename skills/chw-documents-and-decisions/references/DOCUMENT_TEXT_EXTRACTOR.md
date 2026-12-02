# Document Text Extractor (`CUSTOM.documentTextExtractor`)

Extracts embedded text from PDFs and runs local OCR (Tesseract.js) on scanned PDF pages and images. Type `CUSTOM.documentTextExtractor`, typeVersion 1. No credential.

## Parameters

| Parameter (`name`) | UI label | Default | Allowed | Notes |
|---|---|---|---|---|
| `mode` | PDF Extraction Mode | `auto` | `auto`, `text`, `ocr` | Execution-wide, see below. |
| `binaryPropertyName` | Input Binary Field | `data` | string or expression | |
| `language` | OCR Language | `eng` | up to five codes joined by `+` (`eng+fra`) | Execution-wide. |
| `pageSegmentationMode` | Page Segmentation | `auto` | `auto`, `singleBlock`, `singleColumn`, `sparseText` | Execution-wide. |
| `maxPages` | Maximum PDF Pages | `20` | integer 1 to 100 | Per item. |
| `renderScale` | PDF Render Scale | `2` | number 1 to 4 (fractions allowed) | Per item. Higher is more detail and more memory. |
| `minimumTextLength` | Minimum Embedded Text Length | `20` | integer 0 to 10000 | Only shown in `auto`. Non-whitespace characters per page. |
| `password` | PDF Password | empty | string | Encrypted PDFs. |
| `pageSeparator` | Page Separator | two newlines | max 1000 characters | Joins page text. |
| `maxCharacters` | Maximum Output Characters | `1000000` | integer 1000 to 10000000 | Per item. |
| `documentTimeoutMs` | Document Timeout (ms) | `120000` | integer 1000 to 300000 | Execution-wide. Includes OCR worker start-up. |
| `destinationField` | Destination Field | `documentText` | required | Top-level JSON field for the result. |
| `keepBinary` | Keep Input Binary | `false` | boolean | Copies the source binary to the output item. |

Out-of-range, fractional, non-numeric or non-finite values fail the item. The node never clamps or rounds. Limits are checked before the binary is read, so an invalid value on one item does not block a valid later item under Continue On Fail.

## Modes

| `mode` | UI label | Behavior | Use when |
|---|---|---|---|
| `auto` | Automatic | Embedded text per page. Pages below `minimumTextLength` are rendered and OCRed. | Unknown or mixed PDFs. Recommended default. |
| `text` | Embedded Text Only | PDF text layer only. No OCR worker starts. Scanned pages return empty text. | Known digital PDFs where speed matters. |
| `ocr` | OCR All Pages | Every processed page is rendered and OCRed. | No usable text layer, corrupt text layer, or bad reading order. |

Images always use OCR, whatever `mode` says.

Read `mode`, `language`, `pageSegmentationMode` and `documentTimeoutMs` from the first item. Setting them with per-item expressions has no per-item effect.

## Output

Written to `destinationField` (default `documentText`), next to the original JSON fields:

```json
{
  "documentText": {
    "text": "Combined text",
    "method": "mixed",
    "pages": [
      { "pageNumber": 1, "text": "Embedded text", "method": "pdfText", "confidence": null },
      { "pageNumber": 2, "text": "OCR text", "method": "ocr", "confidence": 93 }
    ],
    "pageCount": 2,
    "processedPageCount": 2,
    "truncated": false,
    "textTruncated": false,
    "sourceFileName": "document.pdf",
    "sourceMimeType": "application/pdf"
  }
}
```

| Field | Meaning |
|---|---|
| `method` | `pdfText` (all pages from the text layer), `ocr` (all pages OCRed), or `mixed`. Images are always `ocr`. |
| `pageCount` | Total pages in the PDF. Images are `1`. |
| `processedPageCount` | Pages actually extracted, at most `maxPages`. |
| `truncated` | True when the PDF had more pages than `maxPages`. |
| `textTruncated` | True when text was cut at `maxCharacters`. |
| `confidence` | Tesseract confidence for OCR pages. `null` for text-layer pages. |

Source binary is dropped unless `keepBinary` is true.

## Inputs

- PDFs are detected by MIME type `application/pdf` or by the `%PDF-` header. Encrypted PDFs need `password`.
- Images must carry a MIME type starting with `image/`. The node checks the MIME type first and then the bytes, so a PNG tagged `application/octet-stream` fails with "Unsupported file type". Fix the MIME type upstream.
- Image formats: BMP, JPEG, PNG, TIFF and WebP. Other types fail.
- Size limits: 25 MB input. 16 million pixels per decoded image or rendered PDF page. Oversized inputs fail.

## Performance and resources

- Pages are rendered and OCRed one at a time. Expect OCR time to scale with page count and `renderScale`. Cap `maxPages` for large batches.
- One OCR worker is reused across items in an execution. PDF parsing runs in its own worker per document.
- Tesseract downloads language data on first use of a language. Workers without outbound access need the trained data cached or a hosted OCR service.
- `documentTimeoutMs` covers worker start-up. Total wall time can exceed it because workers are awaited to shut down.

## Errors

| Error | Cause |
|---|---|
| "Unsupported file type" | MIME type is neither PDF nor `image/*`. |
| "Unsupported image format" | Image bytes are not one of the supported formats. |
| Timeout | `documentTimeoutMs` exceeded. Raise it, lower `renderScale`, or lower `maxPages`. |
| Password error | Encrypted PDF without the right `password`. |
| Invalid limit | A numeric parameter is outside its range. Message names the parameter. |
| Page Separator too long | More than 1000 characters. |

With Continue On Fail, a failed item emits its original JSON plus `error`, paired to its input. If worker shutdown itself fails, execution stops even with Continue On Fail.

Full docs: https://bcgov.github.io/common-hosted-workflow/community-nodes/document-text-extractor , https://bcgov.github.io/common-hosted-workflow/community-nodes/document-text-extractor/node-operations , https://bcgov.github.io/common-hosted-workflow/community-nodes/document-text-extractor/architecture
Source: https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/DocumentTextExtractor
