# PDF Compressor

A local web app for reducing the size of PDFs, images, and Word or PowerPoint files. Choose a compression mode, review the result, and download the smaller file when compression saves space. If it does not, the original is returned.

![PDF Compressor in action](docs/compression-demo.gif)

## Features

- Compress PDFs, JPG/JPEG, PNG, WebP, DOCX/DOCM, and PPTX/PPTM files.
- Process up to five files in a batch, with a 100 MB limit per file.
- Choose Lossless, Balanced, Medium, or Strong compression. Balanced is the recommended starting point when Ghostscript is installed.
- Check PDF inputs and outputs, and preserve the page count of compressed PDFs.
- Keep Word and PowerPoint text and layout intact while reducing embedded images.
- Record aggregate usage statistics in a local SQLite database or an optional Turso database.

Lossy modes reduce image resolution and can soften scanned text and photos. Lossless mode makes no intended visual changes. Digitally signed PDFs may lose signature validity when rewritten. PDF and image metadata may also be removed during processing.

## Requirements

- Node.js 24 or newer and npm.
- `qpdf` for PDF validation and Lossless PDF compression.
- Ghostscript (`gs`) for Balanced, Medium, and Strong PDF compression. Image and Office file compression does not require either PDF tool.

Install the PDF tools with your system package manager. For example, on macOS use `brew install qpdf ghostscript`; on Debian or Ubuntu use `sudo apt-get install qpdf ghostscript`.

## Run locally

```sh
npm install
cp .env.example .env
npm run dev
```

Open <http://127.0.0.1:3333>. The provided `.env.example` is set up for local development. Set a private `APP_KEY` in `.env` before using the app beyond local development; generate one with `node ace generate:key`.

The server uses `qpdf` and `gs` from `PATH` by default. If they are installed elsewhere, set `QPDF_BIN` or `GS_BIN` in `.env` to their executable paths. Without Ghostscript, PDF compression is limited to Lossless mode. Without qpdf, PDF compression is unavailable.

## Configuration

| Variable | Purpose | Default / notes |
| --- | --- | --- |
| `HOST` | Address the server binds to | `127.0.0.1` for local development; the Docker image sets `0.0.0.0` |
| `PORT` | HTTP port | `3333` |
| `APP_KEY` | Signs and encrypts application data | Set a private key outside local development |
| `APP_URL` | Canonical application URL | `http://${HOST}:${PORT}` in `.env.example` |
| `SESSION_DRIVER` | Session storage | `cookie` |
| `QPDF_BIN` | qpdf executable path | `qpdf` on `PATH` |
| `GS_BIN` | Ghostscript executable path | `gs` on `PATH` |
| `COMPRESSION_CONCURRENCY` | Maximum concurrent compression jobs | CPU count when unset |
| `DB_FILE` | Local SQLite database path for usage stats | `tmp/db.sqlite3` |
| `TURSO_URL` | Use a Turso database for usage stats | Unset uses local SQLite |
| `TURSO_AUTH_TOKEN` | Optional Turso auth token | Needed for authenticated Turso databases |

Compression jobs are queued when concurrency is reached. Each file can take up to two minutes to process. Temporary per-request files are removed after the response is prepared.

## Docker

Build and run the included image:

```sh
docker build -t pdf-compressor .
docker run --rm -p 3333:3333 \
  -e APP_KEY=your-private-key \
  -e APP_URL=http://localhost:3333 \
  pdf-compressor
```

Replace `your-private-key` with a private key generated with `node ace generate:key`. The image includes qpdf and Ghostscript, builds the app, and runs database migrations at startup. It binds to `0.0.0.0` inside the container; publish the port only on interfaces appropriate for your deployment. To persist local usage statistics between container runs, mount a volume at `/app/tmp`.

## Development commands

```sh
npm run dev       # Start the app with hot reload
npm run build     # Create a production build in build/
npm start         # Start the built app
npm test          # Run the test suite
npm run lint      # Check lint rules
npm run typecheck # Check TypeScript types
```

## Routes

- `GET /` — compression interface
- `POST /compress` — submit one file for compression
- `GET /stats` — aggregate usage statistics

## Stack

AdonisJS 7, Edge templates, Vite, TypeScript, SQLite/libSQL, `pdf-lib`, and `sharp`. PDF operations use qpdf and Ghostscript.

## License

This project is licensed under the [MIT License](LICENSE).
