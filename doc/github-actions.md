📄 doc/github‑actions.md
 
markdown
  
# การตั้งค่า GitHub Actions Workflows สำหรับ Crystal Castle

## 📂 โครงสร้างโฟลเดอร์
สร้างโฟลเดอร์ `.github/workflows/` แล้ววางไฟล์ YAML workflow ทั้งหมดไว้ข้างใน

## 1. Secrets Scanning (`secrets‑scan.yml`)

> **วัตถุประสงค์**: สแกนหา API Key, Token, Credential ที่อาจถูกคอมมิตเข้าไปใน Git โดยไม่ได้ตั้งใจ

```yaml
name: Secrets Scan

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 0 * * 0'  # ทุกวันอาทิตย์ เวลา 00:00 UTC

jobs:
  scan:
    runs-on: ubuntu‑latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch‑depth: 0 # สำคัญ: ต้องดาวน์โหลดประวัติ Git ทั้งหมด

      - name: Install truffleHog
        run: pip install truffleHog

      - name: Run truffleHog
        run: trufflehog git file://. --json --only‑verified > trufflehog_report.json || true

      - name: Upload report artifact
        uses: actions/upload‑artifact@v4
        with:
          name: trufflehog‑report
          path: trufflehog_report.json
 
 
2. CodeQL SAST ( codeql.yml )
 
วัตถุประสงค์: Static Application Security Testing สแกนหา Vulnerability ใน Source Code ก่อน Merge
 
yaml
  
name: CodeQL Security Scan

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]
  schedule:
    - cron: '30 2 * * 1' # ทุกวันจันทร์ เวลา 02:30 UTC

permissions:
  actions: read
  contents: read
  security‑events: write

jobs:
  analyze:
    name: CodeQL Analysis
    runs‑on: ubuntu‑latest
    strategy:
      fail‑fast: false
      matrix:
        language: [ python, javascript ]

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Initialize CodeQL
        uses: github/codeql‑action/init@v3
        with:
          languages: ${{ matrix.language }}

      - name: Autobuild
        uses: github/codeql‑action/autobuild@v3

      - name: Perform CodeQL Analysis
        uses: github/codeql‑action/analyze@v3
 
 
3. PR Automatic Labeler ( pr‑labeler.yml )
 
วัตถุประสงค์: ติด Label ให้กับ Pull Request อัตโนมัติ ตามไฟล์ที่ถูกเปลี่ยนแปลง เพื่อลดงาน Manual ของทีม
 
yaml
  
name: PR Labeler

on:
  pull_request:
    types: [ opened, synchronize, reopened ]

jobs:
  label:
    runs‑on: ubuntu‑latest
    steps:
      - uses: actions/labeler@v5
        with:
          repo‑token: ${{ secrets.GITHUB_TOKEN }}
 
 
📌 กฎการติด Label —  .github/labeler.yml 
 
yaml
  
# 📦 dependencies
"📦 dependencies":
  - changed‑files:
      - any‑glob‑to‑any‑file:
          - "requirements.txt"
          - "pyproject.toml"
          - "package.json"
          - "package‑lock.json"
          - "yarn.lock"

# 🔧 workflow
"🔧 workflow":
  - changed‑files:
      - any‑glob‑to‑any‑file:
          - ".github/workflows/**"

# 📖 documentation
"📖 documentation":
  - changed‑files:
      - any‑glob‑to‑any‑file:
          - "README.md"
          - "CONTRIBUTING.md"
          - "docs/**"

# 🐛 bug
"🐛 bug":
  - changed‑files:
      - any‑glob‑to‑any‑file:
          - "**/*.yml"
          - "**/*.yaml"
 
 
🎯 ภาพรวม DevSecOps Gates
 
1. Secrets Scanning → ป้องกันการรั่ว Credential
2. CodeQL SAST → ป้องกัน Source‑Code Vulnerability
3. PR Labeler → เพิ่มความสม่ำเสมอในการจัดหมวดหมู่ Pull Request
