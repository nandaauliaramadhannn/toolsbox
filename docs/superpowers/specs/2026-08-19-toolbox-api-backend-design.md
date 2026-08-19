# ToolBox API Backend — Design Specification

**Date:** 2026-08-19
**Scope:** Laravel API backend for ToolBox platform — all tool categories, full external binary integration
**Architecture:** Monolithic Service-Oriented (Opsi A)

---

## 1. Technical Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Architecture | Monolithic Service-Oriented | Simple, follows Laravel conventions, service layer ready for extraction |
| Database | MySQL with UUID PKs | As specified in rules.md, IDs not guessable, cross-service sync ready |
| Queue | Redis | As specified in rules.md, fast job dispatch |
| Storage | Cloudflare R2 (S3-compatible) | Direct upload via presigned URLs, cost-effective |
| Auth | Laravel Sanctum (token-based) | API-first, works with Next.js frontend |
| Guest Access | Allowed | 3-5 processes/day per IP, small files only, user_id nullable |
| Workers | Full integration | FFmpeg, LibreOffice, Tesseract, ImageMagick, Ghostscript, qpdf, Poppler, libvips |
| API Versioning | URL prefix `/api/v1/` | Standard, easy to evolve |

---

## 2. Project Structure

```
app/
├── Http/
│   ├── Controllers/Api/V1/
│   │   ├── Auth/ (Login, Register, ForgotPassword, ResetPassword)
│   │   ├── Tool/ (ToolController, UploadController, ProcessController)
│   │   ├── User/ (Profile, JobHistory, Usage)
│   │   ├── Billing/ (Plan, Subscription)
│   │   └── Admin/ (Auth, UserMgmt, ToolMgmt, JobMonitor, Analytics)
│   ├── Middleware/ (GuestRateLimiter, TierQuotaCheck, AdminAuth)
│   ├── Requests/ (FormRequest per endpoint)
│   └── Resources/ (API Resources)
├── Services/
│   ├── ToolService, FileService, JobService, BillingService, etc.
│   └── Tools/ (Pdf/, Image/, Video/, Security/, Developer/)
├── Jobs/ (ProcessToolJob base + per-tool jobs)
├── Models/ (User, Tool, ToolJob, Subscription, Payment, AdminUser, ApiKey)
├── Enums/ (ToolCategory, JobStatus, UserTier, etc.)
├── Events/ (JobCompleted, JobFailed, SubscriptionChanged)
├── Listeners/ (Notification handlers)
└── Policies/ (ToolJobPolicy, SubscriptionPolicy)
```

---

## 3. Database Schema

### users
id(uuid PK), name, email(unique), password, tier(enum:free/pro/business), quota_used_today(int:0), email_verified_at, timestamps

### tools
id(uuid PK), slug(unique), name, description, category(enum), is_active(bool:true), accepted_mimes(json), output_mime, max_file_size_free(int), max_file_size_pro(int), max_file_size_business(int), daily_limit_free(int:5), daily_limit_pro(int:-1), requires_file_upload(bool:true), processing_queue(string), sort_order(int), timestamps

### tool_jobs
id(uuid PK), user_id(uuid FK nullable), tool_id(uuid FK), guest_ip(string:45 nullable), status(enum:queued/processing/done/failed/expired), input_path, output_path(nullable), input_file_name, output_file_name(nullable), file_size(bigint), output_file_size(bigint nullable), options(json nullable), error_message(text nullable), progress(int:0-100 nullable), started_at(nullable), completed_at(nullable), expires_at, timestamps

### subscriptions
id(uuid PK), user_id(uuid FK), plan(enum:pro/business), status(enum:active/cancelled/expired), amount(decimal:10,2), currency(string:3 default:IDR), payment_gateway, gateway_subscription_id(nullable), starts_at, ends_at, cancelled_at(nullable), timestamps

### payments
id(uuid PK), user_id(uuid FK), subscription_id(uuid FK nullable), amount(decimal:10,2), currency(string:3), method, status(enum), gateway_transaction_id(nullable), paid_at(nullable), timestamps

### admin_users
id(uuid PK), name, email(unique), password, role(enum:super_admin/support/finance), last_login_at(nullable), timestamps

### api_keys
id(uuid PK), user_id(uuid FK), name, key_hash, key_prefix(string:8), last_used_at(nullable), expires_at(nullable), timestamps

### guest_usage
id(uuid PK), ip_address(string:45), date, usage_count(int:0), timestamps

---

## 4. API Endpoints

### Auth (`/api/v1/auth`)
POST /register, /login, /logout, GET /me, POST /forgot-password, /reset-password

### Tools (`/api/v1/tools`)
GET / (list, filter by category), GET /{slug} (detail), POST /{slug}/upload (presigned URL), POST /{slug}/process (create job)

### Jobs (`/api/v1/jobs`)
GET /{uuid} (status), GET /{uuid}/download (presigned download URL)

### User (`/api/v1/user`)
GET/PUT /profile, GET /jobs, /usage, /subscription, /api-keys, POST /api-keys, DELETE /api-keys/{uuid}

### Billing (`/api/v1/billing`)
GET /plans, POST /subscribe, /cancel, GET /payments, POST /webhook/{gateway}

### Admin (`/api/v1/admin`)
POST /auth/login, /auth/logout, GET/PATCH /users, /tools, GET /jobs, POST /jobs/{uuid}/retry, DELETE /jobs/{uuid}, GET /analytics/*

---

## 5. Tools (47 total)

### PDF & Document (15): pdf-to-word, word-to-pdf, pdf-to-excel, pdf-to-ppt, merge-pdf, split-pdf, compress-pdf, rotate-pdf, pdf-to-jpg, ocr-pdf, remove-pdf-password, jpg-to-pdf, png-to-pdf, encrypt-pdf, decrypt-pdf
### Image (9): remove-background, compress-image, resize-image, convert-image, webp-convert, image-to-pdf, crop-image, blur-image, image-upscaler
### Video & Audio (9): video-to-mp3, video-to-wav, video-to-gif, compress-video, convert-video, extract-audio, resize-video, trim-video, merge-video
### Security (5): password-generator, hash-generator, qr-generator, qr-scanner, file-checksum
### Developer (10): json-formatter, json-validator, base64, url-encoder, html-formatter, css-formatter, jwt-decoder, uuid-generator, timestamp-converter, regex-tester

---

## 6. Rate Limiting

| Tier | Limit | File Size | Retention |
|---|---|---|---|
| Guest | 3/day per IP | 5 MB | 1 hour |
| Free | 10/day | 25 MB | 24 hours |
| Pro | 100/hour | 100 MB | 7 days |
| Business | 1000/hour | 500 MB | 30 days |

---

## 7. External Dependencies

laravel/sanctum, laravel/horizon, league/flysystem-aws-s3-v3, chillerlan/php-qrcode, khanamiryan/qrcode-detector-decoder, intervention/image

System binaries: LibreOffice, FFmpeg, Tesseract, ImageMagick, Ghostscript, qpdf, Poppler
