name: Build Murchik Windows installer
on:
  workflow_dispatch:
  push:
    paths:
      - 'Murchik_Windows/**'
jobs:
  build:
    runs-on: windows-latest
    defaults:
      run:
        working-directory: Murchik_Windows
    steps:
      - uses: actions/checkout@v4
            - name: Unzip project
        run: 7z x Murchik_Windows_Full.zip
        working-directory: .
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Build application
        run: pyinstaller --noconfirm Murchik.spec
      - name: Install Inno Setup
        run: choco install innosetup --yes --no-progress
      - name: Build installer
        shell: cmd
        run: '"%ProgramFiles(x86)%\Inno Setup 6\ISCC.exe" installer.iss'
      - uses: actions/upload-artifact@v4
        with:
          name: Murchik-Windows-Installer
          path: Murchik_Windows/Output/Murchik_Setup.exe
