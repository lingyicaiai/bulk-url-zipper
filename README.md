# Bulk URL Zipper

A tiny web tool to fetch multiple direct file URLs and download them as one ZIP.

## Why
People often ask for a quick way to batch-download many files without writing scripts.
This MVP works fully in-browser.

## Features
- Paste URLs (one per line)
- Fetch files with per-file timeout
- Zip everything and download once
- No backend required

## Limitations
- URLs must be directly accessible from browser
- CORS/login-protected links may fail

## Local run
Just open `index.html` in a browser.

## Deploy
Static deploy on Vercel.
