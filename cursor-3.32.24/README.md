# CursorUserSetup-x64-3.32.24 (분할 압축)

원본 `CursorUserSetup-x64-3.32.24.exe`(209,011,632 bytes)를 zip으로 압축한 뒤 45MB 단위로 분할했습니다.

| 파일 | 크기 |
|---|---|
| CursorUserSetup-x64-3.32.24.zip.001 ~ .004 | 각 45MB |
| CursorUserSetup-x64-3.32.24.zip.005 | 약 19MB |

## 복원 방법

**반디집 / 7-Zip** — 5개 파일을 같은 폴더에 두고 `.zip.001`을 열어 압축 해제.

**Windows (cmd)**
```bat
copy /b CursorUserSetup-x64-3.32.24.zip.001+CursorUserSetup-x64-3.32.24.zip.002+CursorUserSetup-x64-3.32.24.zip.003+CursorUserSetup-x64-3.32.24.zip.004+CursorUserSetup-x64-3.32.24.zip.005 CursorUserSetup-x64-3.32.24.zip
tar -xf CursorUserSetup-x64-3.32.24.zip
```

**macOS / Linux**
```bash
cat CursorUserSetup-x64-3.32.24.zip.0* > CursorUserSetup-x64-3.32.24.zip
unzip CursorUserSetup-x64-3.32.24.zip
```

## 체크섬 (SHA-256)

```
a8a4e8ff4c6335a3092c91e1c117f4b0f1b1e96d7245c87c6bb7c419c0588186  CursorUserSetup-x64-3.32.24.zip
897da1a8d88d81bb4887d85469b305965cb168d968b70affcf40eac8476d1bed  CursorUserSetup-x64-3.32.24.exe
```

확인: Windows `certutil -hashfile CursorUserSetup-x64-3.32.24.exe SHA256` / macOS `shasum -a 256 CursorUserSetup-x64-3.32.24.exe`
