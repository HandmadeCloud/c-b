# GrokBuildUserSetup-x64-3.35.4 (분할 압축)

Anysphere "Grok Build" 3.35.4 Windows 설치 파일 `GrokBuildUserSetup-x64-3.35.4.exe`(179,998,104 bytes)를 zip으로 압축한 뒤 45MB 단위로 분할했습니다.

| 파일 | 크기 |
|---|---|
| GrokBuildUserSetup-x64-3.35.4.zip.001 ~ .003 | 각 45MB |
| GrokBuildUserSetup-x64-3.35.4.zip.004 | 약 36MB |

## 복원 방법

**반디집 / 7-Zip** — 4개 파일을 같은 폴더에 두고 `.zip.001`을 열어 압축 해제.

**Windows (cmd)**
```bat
copy /b GrokBuildUserSetup-x64-3.35.4.zip.001+GrokBuildUserSetup-x64-3.35.4.zip.002+GrokBuildUserSetup-x64-3.35.4.zip.003+GrokBuildUserSetup-x64-3.35.4.zip.004 GrokBuildUserSetup-x64-3.35.4.zip
tar -xf GrokBuildUserSetup-x64-3.35.4.zip
```

**macOS / Linux**
```bash
cat GrokBuildUserSetup-x64-3.35.4.zip.0* > GrokBuildUserSetup-x64-3.35.4.zip
unzip GrokBuildUserSetup-x64-3.35.4.zip
```

## 체크섬 (SHA-256)

```
b1a5102eec62c4449fa644e6995ba43b4150bce6adb3fb7bb78b708e4a9177da  GrokBuildUserSetup-x64-3.35.4.zip
eb50d359f5378ba3376c8998304c71a1c53ce2ceae9b23f75b7a6ed7cd0474fb  GrokBuildUserSetup-x64-3.35.4.exe
```

확인: Windows `certutil -hashfile GrokBuildUserSetup-x64-3.35.4.exe SHA256` / macOS `shasum -a 256 GrokBuildUserSetup-x64-3.35.4.exe`
