# libdap4name: Build Khmer AI Story Recap PRO APK

on:import os, tempfile, time
from fastapi import FastAPI, UploadFile, File, HTTPException
from google import genai
from google.genai import types

app = FastAPI(title="Khmer AI Story Recap PRO API")

@app.get("/health")
def health():
    return {"ok": True, "service": "Khmer AI Story Recap PRO"}

@app.post("/summarize")
async def summarize(video: UploadFile = File(...)):
    api_key = os.getenv("GEMINI_API_KEY")
    if not api_key:
        raise HTTPException(500, "GEMINI_API_KEY is not configured on server")
    if not video.content_type or not video.content_type.startswith("video/"):
        raise HTTPException(400, "Please upload a video file")
    suffix = ".mp4"
    with tempfile.NamedTemporaryFile(delete=False, suffix=suffix) as f:
        path = f.name
        while chunk := await video.read(1024 * 1024):
            f.write(chunk)
    client = genai.Client(api_key=api_key)
    uploaded = None
    try:
        uploaded = client.files.upload(file=path)
        # Wait until the uploaded video is ready for model processing.
        for _ in range(60):
            info = client.files.get(name=uploaded.name)
            state = getattr(info, "state", None)
            if str(state).upper().endswith("ACTIVE"):
                break
            if str(state).upper().endswith("FAILED"):
                raise HTTPException(502, "AI provider could not process this video")
            time.sleep(2)
        response = client.models.generate_content(
            model=os.getenv("GEMINI_MODEL", "gemini-2.0-flash"),
            contents=[
                types.Part.from_uri(file_uri=uploaded.uri, mime_type=uploaded.mime_type),
                "សូមវិភាគវីដេអូនេះ ហើយសរសេរសាច់រឿងសម្រាយជាភាសាខ្មែរធម្មជាតិ "
                "តាមលំដាប់ព្រឹត្តិការណ៍។ កុំបង្កើតព័ត៌មានដែលមិនមានក្នុងវីដេអូ។ "
                "កុំបង្ហាញចម្លើយជាភាសាផ្សេង។ សរសេរជាកថាខណ្ឌងាយស្រួលសម្រាប់អ្នកនិទាន។"
            ],
        )
        return {"summary_km": response.text or "", "model": os.getenv("GEMINI_MODEL", "gemini-2.0-flash")}
    except HTTPException:
        raise
    except Exception as exc:
        raise HTTPException(502, f"AI request failed: {type(exc).__name__}: {exc}")
    finally:
        try: os.unlink(path)
        except OSError: pass

  workflow_dispatch:
  push:
    paths:
      - 'KhmerAIStoryRecapPRO_Source.zip'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Download Source
        uses: actions/checkout@v4

      - name: Extract Project ZIP
        run: |
          sudo apt-get update
          sudo apt-get install -y unzip
          unzip -q KhmerAIStoryRecapPRO_Source.zip -d extracted
          cd extracted/KhmerAIStoryRecapPRO
          ls -la

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Build APK
        working-directory: extracted/KhmerAIStoryRecapPRO
        run: gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Khmer-AI-Story-Recap-PRO-APK
          path: extracted/KhmerAIStoryRecapPRO/app/build/outputs/apk/debug/app-debug.apk
name: Build Khmer AI Story Recap PRO APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'KhmerAIStoryRecapPRO_Source.zip'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Download Source
        uses: actions/checkout@v4

      - name: Extract Project ZIP
        run: |
          sudo apt-get update
          sudo apt-get install -y unzip
          unzip -q KhmerAIStoryRecapPRO_Source.zip -d extracted
          cd extracted/KhmerAIStoryRecapPRO
          ls -la

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Build APK
        working-directory: extracted/KhmerAIStoryRecapPRO
        run: gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Khmer-AI-Story-Recap-PRO-APK
          path: extracted/KhmerAIStoryRecapPRO/app/build/outputs/apk/debug/app-debug.apk
---

[![Build Status](https://app.travis-ci.com/OPENDAP/libdap4.svg?token=sZ7AH1JNbtUbge4Y4gRA&branch=master&status=passed)](https://app.travis-ci.com/github/OPENDAP/libdap4)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.1013914.svg)](https://doi.org/10.5281/zenodo.1013914)

---

The OPeNDAP C++ implementation of DAP2 and DAP4.

- API documentation: <https://opendap.github.io/libdap4/html/>
- Release history: [`NEWS`](NEWS)
- Build/install details: [`INSTALL`](INSTALL)
- CMake notes: [`README.cmake.md`](README.cmake.md)

## What this library provides

- Core DAP2/DAP4 data model and protocol classes.
- Client/server support libraries and utilities.
- Command-line clients including `getdap` and `getdap4`.

## Build quick start (autotools)

From a release tarball:

```sh
./configure
make
make check
make clean
make dist
```

From a git checkout:

```sh
autoreconf --force --install --verbose
./configure
make
make check
```

Consider using `--prefix=$prefix --enable-developer` for any build where you will be
working on the code.

## Requirements (summary)

- Modern C++ compiler (configure checks C++11/C++14 support).
- `autotools` or `cmake` to build the code.
- `libcurl` and `libxml2` (and `libuuid` on Linux).
- `flex` and `bison` for parser generation.
- `groff` for the man pages to render.
- `bear` for the `compile_commands.json` database used by vscode (and CLion)
- `CppUnit` to run `make check`.

For exact versions and platform notes, see [`INSTALL`](INSTALL).

## Project file guide

- [`NEWS`](NEWS): version-by-version release notes.
- [`ChangeLog`](ChangeLog): detailed historical changes.
- [`INSTALL`](INSTALL): build and install instructions.
- [`README.coverage.md`](README.coverage.md): How to build coverage data.
- [`README.dodsrc`](README.dodsrc): client `.dodsrc` behavior and options.
- [`README.AIS`](README.AIS): historical AIS notes.
- [`README.gh-pages.md`](README.gh-pages.md): publishing and maintenance notes for GitHub Pages docs.
- [`README.pre-commit.md`](README.pre-commit.md): pre-commit hook setup and usage.
- [`README.vscode.md`](README.vscode.md): VS Code workspace and task configuration notes.
- Zenodo GitHub integration/settings for `OPENDAP/libdap4`: <https://zenodo.org/account/settings/github/repository/OPENDAP/libdap4>

<!-- build me nao -->name: Build Khmer AI Story Recap PRO APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'KhmerAIStoryRecapPRO_Source.zip'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Download Source
        uses: actions/checkout@v4

      - name: Extract Project ZIP
        run: |
          sudo apt-get update
          sudo apt-get install -y unzip
          unzip -q KhmerAIStoryRecapPRO_Source.zip -d extracted
          cd extracted/KhmerAIStoryRecapPRO
          ls -la

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Build APK
        working-directory: extracted/KhmerAIStoryRecapPRO
        run: gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Khmer-AI-Story-Recap-PRO-APK
          path: extracted/KhmerAIStoryRecapPRO/app/build/outputs/apk/debug/app-debug.apk
import os, tempfile, time
from fastapi import FastAPI, UploadFile, File, HTTPException
from google import genai
from google.genai import types

app = FastAPI(title="Khmer AI Story Recap PRO API")

@app.get("/health")
def health():
    return {"ok": True, "service": "Khmer AI Story Recap PRO"}

@app.post("/summarize")
async def summarize(video: UploadFile = File(...)):
    api_key = os.getenv("GEMINI_API_KEY")
    if not api_key:
        raise HTTPException(500, "GEMINI_API_KEY is not configured on server")
    if not video.content_type or not video.content_type.startswith("video/"):
        raise HTTPException(400, "Please upload a video file")
    suffix = ".mp4"
    with tempfile.NamedTemporaryFile(delete=False, suffix=suffix) as f:
        path = f.name
        while chunk := await video.read(1024 * 1024):
            f.write(chunk)
    client = genai.Client(api_key=api_key)
    uploaded = None
    try:
        uploaded = client.files.upload(file=path)
        # Wait until the uploaded video is ready for model processing.
        for _ in range(60):
            info = client.files.get(name=uploaded.name)
            state = getattr(info, "state", None)
            if str(state).upper().endswith("ACTIVE"):
                break
            if str(state).upper().endswith("FAILED"):
                raise HTTPException(502, "AI provider could not process this video")
            time.sleep(2)
        response = client.models.generate_content(
            model=os.getenv("GEMINI_MODEL", "gemini-2.0-flash"),
            contents=[
                types.Part.from_uri(file_uri=uploaded.uri, mime_type=uploaded.mime_type),
                "សូមវិភាគវីដេអូនេះ ហើយសរសេរសាច់រឿងសម្រាយជាភាសាខ្មែរធម្មជាតិ "
                "តាមលំដាប់ព្រឹត្តិការណ៍។ កុំបង្កើតព័ត៌មានដែលមិនមានក្នុងវីដេអូ។ "
                "កុំបង្ហាញចម្លើយជាភាសាផ្សេង។ សរសេរជាកថាខណ្ឌងាយស្រួលសម្រាប់អ្នកនិទាន។"
            ],
        )
        return {"summary_km": response.text or "", "model": os.getenv("GEMINI_MODEL", "gemini-2.0-flash")}
    except HTTPException:
        raise
    except Exception as exc:
        raise HTTPException(502, f"AI request failed: {type(exc).__name__}: {exc}")
    finally:
        try: os.unlink(path)
        except OSError: pass
