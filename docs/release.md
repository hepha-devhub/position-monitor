# Windows 배포

모든 푸시와 PR에서 Windows 앱과 NSIS 설치 파일을 빌드합니다. `v`로 시작하는 버전 태그를 푸시하면 GitHub Release를 게시합니다.

1. 배포할 변경 사항을 병합합니다.
2. 해당 커밋에 버전 태그를 만들고 푸시합니다.

   ```powershell
   git tag v1.2.3
   git push origin v1.2.3
   ```

3. GitHub의 **Actions** 탭에서 빌드 상태를 확인합니다. 성공하면 다음 파일이 포함된 GitHub Release가 생성됩니다.
   - `position-monitor.exe` (포터블 앱)
   - `position-monitor-amd64-installer.exe` (Windows 설치 파일)
   - `SHA256SUMS.txt` (SHA-256 체크섬)

별도 저장소 비밀 값은 필요하지 않습니다. 빌드 작업은 저장소 읽기 권한만 사용하고, 릴리스 게시 작업에만 게시 권한을 부여합니다.
