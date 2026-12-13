# SmartScan PDF Pro PWA
Upload all files in this folder to a GitHub repository root. Settings > Pages > Deploy from branch > main / root. Open the HTTPS URL on iPhone Safari, Share > Add to Home Screen. First open Settings > Prepare offline while online. No build required.

Camera uses native file capture or getUserMedia. Crop is manual percentage margins, not automatic edge detection or perspective correction. HEIC support depends on browser decoding. PDF tools load pinned CDN libraries; offline preparation caches PDF libraries, not OCR models. OCR downloads language data and worker assets on demand. Compression rasterizes pages and may increase size or remove searchable text. Local IndexedDB is not permanent storage; export backups. Google Drive access is through iOS file picker/share sheet when installed and enabled; no direct Drive sync. Sharing depends on recipient app.

Office conversion is a client integration only: configure an HTTPS server accepting multipart POST fields `file` and `format`, returning converted file bytes, with appropriate CORS. No conversion server is included. Do not send confidential files to untrusted endpoints. No PDF-to-Office layout preservation guarantee.

Tested JavaScript syntax only; browser, camera, CDN availability and iOS sharing not tested. No automatic document edge detection, perspective correction, PDF preview, or fully offline OCR. UI translations cover main controls, not all errors or browser prompts.

## V1.1
Local edge detection and perspective correction. Enable edge detection, capture/import, adjust four corners, apply or keep original. No external library for edge detection. Real-device testing pending.

## V1.2
Image enhancement: global non-destructive presets, brightness, contrast, saturation, sharpening, B&W threshold, thumbnail previews, A4 resolution cap 150–400 DPI. No upscaling; actual DPI depends on source and crop. Existing PDFs are not enhanced by these scan controls. Auto is a fixed preset, not adaptive AI. JPEG quality remains independent. Browser/device testing required.
