# macOS 환경설정

## Homebrew

[Homebrew 설정방법](./homebrew/README.md)

## Karabiner

[Karabiner 설정방법](./karabiner/README.md)

## LinearMouse

[LinearMouse 설정파일](./linearmouse.json)

### MX Master 버튼 매핑

설정 파일의 제품 ID와 일련번호가 일치하는 기기에만 적용

- Control + 버튼 3 → 왼쪽 Space로 이동
- Control + 버튼 4 → 오른쪽 Space로 이동
- 버튼 5 → Mission Control 열기

## xcode-select 재설치

Command Line Tools 손상으로 Git이나 Clang이 실행되지 않을 때

```sh
if [ "$(xcode-select -p)" = "/Library/Developer/CommandLineTools" ]; then
  sudo rm -rf /Library/Developer/CommandLineTools && xcode-select --install
fi
```

## 아이콘캐시 초기화

```sh
# The command to remove the main store is
sudo rm -rfv /Library/Caches/com.apple.iconservices.store

# That for the subsidiary data is
# which includes the Dock icon cache too.
sudo find /private/var/folders/ \( -name com.apple.dock.iconcache -or -name com.apple.iconservices \) -exec rm -rfv {} \;

killall Dock Finder
```

## 시스템 설정

### 동기화

`시스템 설정 > 인터넷 계정`

- iCloud (제외): Mail, 연락처, 캘린더
- Google (포함): Mail, 캘린더

### 메뉴 막대

`시스템 설정 > 메뉴 막대`

- 최근 문서, 응용 프로그램 및 서버: 없음

### 배터리

`시스템 설정 > 배터리`

- 저전력 모드: 배터리 사용 시에만
- 충전 옆 정보 버튼(ⓘ)
  - 최적화된 배터리 충전: AlDente 등 배터리 관리 앱 사용 시 off
- 옵션
  - 배터리를 사용할 때 화면 밝기를 약간 낮추기: on
  - 네트워크 연결 시 깨우기: 전원 어댑터 연결 시에만
