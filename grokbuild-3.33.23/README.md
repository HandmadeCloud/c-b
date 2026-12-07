# GrokBuildUserSetup-x64-3.33.23 (분할 압축)

Anysphere "Grok Build" 3.33.23 Windows 설치 파일 `GrokBuildUserSetup-x64-3.33.23.exe`(210,116,624 bytes)를 zip으로 압축한 뒤 45MB 단위로 분할했습니다.

| 파일 | 크기 |
|---|---|
| GrokBuildUserSetup-x64-3.33.23.zip.001 ~ .004 | 각 45MB |
| GrokBuildUserSetup-x64-3.33.23.zip.005 | 약 20MB |

## 복원 방법

**반디집 / 7-Zip** — 5개 파일을 같은 폴더에 두고 `.zip.001`을 열어 압축 해제.

**Windows (cmd)**
```bat
copy /b GrokBuildUserSetup-x64-3.33.23.zip.001+GrokBuildUserSetup-x64-3.33.23.zip.002+GrokBuildUserSetup-x64-3.33.23.zip.003+GrokBuildUserSetup-x64-3.33.23.zip.004+GrokBuildUserSetup-x64-3.33.23.zip.005 GrokBuildUserSetup-x64-3.33.23.zip
tar -xf GrokBuildUserSetup-x64-3.33.23.zip
```

**macOS / Linux**
```bash
cat GrokBuildUserSetup-x64-3.33.23.zip.0* > GrokBuildUserSetup-x64-3.33.23.zip
unzip GrokBuildUserSetup-x64-3.33.23.zip
```

## 체크섬 (SHA-256)

```
19248221d054bf52701cc542a8b6c82167e8adae88e349c68d208b004503ee0e  GrokBuildUserSetup-x64-3.33.23.zip
e1c8302265358b7858435c371b3bd4fd221102e387a8eb139992ffb95e9315fe  GrokBuildUserSetup-x64-3.33.23.exe
```

확인: Windows `certutil -hashfile GrokBuildUserSetup-x64-3.33.23.exe SHA256` / macOS `shasum -a 256 GrokBuildUserSetup-x64-3.33.23.exe`
