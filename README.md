# conv2pdf/php

Official PHP SDK for the [Conv2pdf API](https://conv2pdf.com/api/): PDF conversion and manipulation (20 tools), **hosted in the EU**, GDPR-compliant, DPA provided. A thin wrapper with **zero dependencies** (`ext-curl` only).

## Installation

```bash
composer require conv2pdf/php
```

Requires PHP 8.0 to 8.6 (every version is covered by CI) and the `curl` extension. [Get a free API key](https://conv2pdf.com/api/) (free trial: 100 conversions at signup, valid 12 months, no card).

## Quick start

```php
use Conv2pdf\Conv2pdf;

$c = new Conv2pdf('cpdf_live_...');

$job = $c->convert('pdf-to-word', 'report.pdf');
$c->download($job['download_url'], 'report.docx');
```

Every tool works the same way, an e-book, a PostScript or an XPS file included: `$c->convert('epub-to-pdf', 'book.epub')`, `$c->convert('ps-to-pdf', 'drawing.eps')`, `$c->convert('xps-to-pdf', 'invoice.xps')`. A web page is the one exception: it comes from an address, not a file (see [Web pages](#web-pages)).

## Usage

### Conversions with options

```php
$c->convert('compress-pdf', 'large.pdf', ['quality' => 'high']);      // low | medium | high
$c->convert('extract-pages','doc.pdf',   ['ranges' => '10-12,1']);     // one PDF, pages in the order written
$c->convert('split-pdf',    'doc.pdf');                                // one PDF per page, in a ZIP file
$c->convert('rotate-pdf',   'doc.pdf',   ['rotation' => 90]);          // 90 | 180 | 270
$c->convert('watermark-pdf','doc.pdf',   ['text' => 'CONFIDENTIAL']);
$c->convert('protect-pdf',  'doc.pdf',   ['password' => 'secret', 'prevent_print' => 'on']);
```

A PDF that asks for a password to open goes through the same `password` field, on `pdf-to-word`, `pdf-to-image`, `compress-pdf`, `extract-pages`, `split-pdf`, `rotate-pdf`, `watermark-pdf` and `page-numbers-pdf`. The result has no password:

```php
$c->convert('compress-pdf', 'statement.pdf', ['password' => 'its-password']);
```

### Merging

```php
$job = $c->convert('merge-pdf', ['a.pdf', 'b.pdf', 'c.pdf']);
$c->download($job['download_url'], 'merged.pdf');
```

### Web pages

`url-to-pdf` takes no file but the address of a public page, in the `url` field; `html-to-pdf` takes an HTML file. Both print the page as a browser would, with selectable text and working links:

```php
$job = $c->convert('url-to-pdf', null, ['url' => 'https://example.com/pricing']);
$job = $c->convert('html-to-pdf', 'invoice.html');
```

The page is opened without a session, so nothing behind a login is reachable. An address with credentials, on a private network or a local name is refused with `invalid_url`, the reason in the payload's `cause`.

### Account limits

The API bounds a request by account, not by tool:

| Account | Per file | Files per merge | Conversions |
|---|---|---|---|
| Free trial (no card) | 10 MB | 2 | 100 at signup, **once**, valid 12 months |
| After a pack | 200 MB | up to 20 | packs of 1,000 / 5,000 / 20,000, paid once, **no subscription** |

The balance is valid 12 months from the latest pack: each pack extends the whole balance, remaining conversions included, and what is left at expiry is lost. Beyond these limits the API answers `413 file_too_large` or `402 plan_limit_files`; during the free trial, the 413 carries the smallest pack, which accepts the file (see [Error handling](#error-handling)). Each tool's own bounds come from `tools()`.

### File names and in-memory content

The API identifies a file by its **content**, not by the extension of its name. The name only settles what the bytes cannot: `.doc`/`.xls`/`.ppt` share one container, `.txt`/`.csv` are the same bytes rendered as a different document, and an Apple Pages document looks like a Numbers spreadsheet, which is not converted. So a temp file with no extension should be sent under a name that has one:

```php
$c->convert('office-to-pdf', ['path' => $tmpPath, 'name' => 'export.csv']);

// A \CURLFile is sent as is, post name included. On PHP 8.1+, a \CURLStringFile
// sends in-memory content without touching the disk.
$c->convert('office-to-pdf', new \CURLStringFile($csv, 'export.csv'));

// Lists mix every form (merge-pdf).
$c->convert('merge-pdf', ['cover.pdf', ['path' => $tmpPath, 'name' => 'annex.pdf']]);
```

### Jobs

```php
$meta = $c->job($job['job_id']);     // metadata for a finished job (tool, size, expiry)
$c->deleteJob($job['job_id']);       // delete now (otherwise purged automatically after 1 hour)
```

A job that succeeded and still has its file answers 200. Otherwise `job()` and `download()` raise `409 job_not_ready` (the payload carries `status`: `pending`, `failed` or `rejected`), `410 job_deleted` after a `deleteJob()`, or `410 file_expired` past the one-hour retention. A 410 is final: do not retry.

`download()` writes the file next to its destination under a temporary name, and moves it into place once complete. A download that fails leaves the destination as it was, so a PDF compressed or rotated in place keeps its original.

### Listing the tools

```php
foreach ($c->tools()['tools'] as $tool) {
    echo $tool['id'], ' ', implode(',', $tool['accepted_exts']), "\n";
}
```

### Error handling

Every API error (4xx/5xx) and network error raises a `Conv2pdf\Conv2pdfException`.

```php
use Conv2pdf\Conv2pdfException;

try {
    $c->convert('pdf-to-word', 'scan.pdf');
} catch (Conv2pdfException $e) {
    $e->getStatus();      // 422
    $e->getErrorCode();   // 'pdf_scanned_needs_ocr'
    $e->getPayload();     // the whole error body: ['error' => 'pdf_scanned_needs_ocr', 'plan' => 'dev']
    $e->getRetryAfter();  // seconds to wait when the server said so (429 rate_limited, 503 server_busy), else null
    $e->isTransient();    // true when retrying later makes sense, i.e. getRetryAfter() is set
}
```

Match on `getErrorCode()` rather than on the message: error codes are part of the API contract, messages are not. The rest of the body is in `getPayload()`; the API puts there what a client can act on:

| Status | Code | In the payload |
|---|---|---|
| 400 | `invalid_page_range` | `cause` (`syntax`, `page_zero`, `beyond_last_page`, `whole_document`), `range`, and `total_pages` once the PDF is open |
| 402 | `plan_limit_files` | `max_allowed` |
| 402 | `credits_expired` | `expired_at` (millisecond timestamp) and `upgrade`, the smallest pack: the balance is past its validity, 12 months from the latest pack or from the free trial; not transient |
| 409 | `job_not_ready` | `status`: `pending`, `failed` or `rejected` |
| 410 | `file_expired`, `job_deleted` | Gone for good, do not retry |
| 413 | `file_too_large` | `max_bytes`, `plan`, and during the free trial `upgrade`: the smallest pack (`plan`, `price_eur`, `quota`, `max_bytes`, `url`), which accepts the file |
| 415 | `unsupported_content` | `detected_type`: what the file really is |
| 415 | `unsupported_media_type` | `received`, `accepted`: the request was not `multipart/form-data` |
| 422 | `empty_file`, `password_protected`, `pdf_scanned_needs_ocr`, `pdf_too_many_pages`, … | A verdict on the file itself |
| 422 | `invalid_url`, `url_unreachable`, `url_http_error`, `url_blank_page` | A verdict on the address (`url-to-pdf`): `cause` on `invalid_url`, the page's `http_status` on `url_http_error` |
| 429 | `rate_limited` | `retry_after`, `limit`: 20 conversions per minute per key; `getRetryAfter()` is set |
| 429 | `quota_exceeded` | `quota`, `used`, `soft_cap_limit`, and `upgrade`: the smallest pack (`plan`, `price_eur`, `quota`, `url`). Nothing resets on a date (`period_end` and `quota_period_end` are always `null`): only a pack reopens access; not transient |
| 503 | `server_busy` | Queue saturated; `getRetryAfter()` is set |

The full table is in the [API documentation](https://conv2pdf.com/api/documentation/).

```php
try {
    $job = $c->convert('compress-pdf', 'big.pdf');
} catch (Conv2pdfException $e) {
    if ($e->isTransient()) {
        sleep($e->getRetryAfter());
        $job = $c->convert('compress-pdf', 'big.pdf');
    } elseif ($e->getErrorCode() === 'file_too_large' && isset($e->getPayload()['upgrade'])) {
        $offer = $e->getPayload()['upgrade'];   // ['plan' => 'paid', 'price_eur' => 15, 'quota' => 1000, 'max_bytes' => ..., 'url' => ...]
    } elseif (in_array($e->getErrorCode(), ['quota_exceeded', 'credits_expired'], true)) {
        $offer = $e->getPayload()['upgrade'];   // the smallest pack: ['plan' => 'paid', 'price_eur' => 15, 'quota' => 1000, 'url' => ...]
    } else {
        throw $e;
    }
}
```

### Timeouts

```php
new Conv2pdf($key, 'https://api.conv2pdf.com/v1', $timeout = 600, $stallTimeout = 120);
```

A conversion is synchronous: the response comes back when the file is ready, within 90 seconds. Two clocks apply to every request:

- `$stallTimeout` (default 120 s) aborts a request when no byte has moved in either direction for that long. It also runs while the server is converting, hence a value above the API's 90 s. 0 disables it.
- `$timeout` (default 600 s) caps the whole request, upload and download included. It only has to cover a large transfer on a slow link: 200 MB take five minutes at 5 Mbit/s. 0 disables it.

Connecting is capped at 10 seconds. Every abort raises a `Conv2pdfException` with status 0.

### User-Agent

Every request carries `User-Agent: conv2pdf-php/<version> (PHP <version>)`. Mention it when you contact support: it tells your calls apart in the API's logs.

## Privacy

Processing runs on OVHcloud servers in France. No US service, no transfer outside the EU, no Cloud Act. Input and output files are deleted after one hour and no result is ever cached. DPA provided on request.

## Resources

- Documentation: <https://conv2pdf.com/api/documentation/>
- OpenAPI specification: <https://conv2pdf.com/openapi.json>
- Postman collection: <https://conv2pdf.com/conv2pdf.postman_collection.json>

## License

MIT — see [LICENSE](LICENSE).
