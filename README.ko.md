<p align="center">
  <img src="docs/logo.png" width="96" alt="">
</p>

<h1 align="center">Wagnet</h1>

<p align="center">Windows 11용 창 배치 도구</p>

<p align="center">
  <a href="https://github.com/morphifacto/wagnet/releases/latest/download/WagnetSetup.exe"><img src="https://img.shields.io/badge/%E2%AC%87%20%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-Windows%2011%20%C2%B7%20x64-3B82F6?style=for-the-badge&labelColor=20242C" height="42" alt="Windows 11(x64)용 다운로드"></a>
</p>

<p align="center">
  <sub>WagnetSetup.exe · 약 1.5MB · <a href="https://github.com/morphifacto/wagnet/releases">버전별 변경 내용</a> · <a href="README.md">English</a></sub>
</p>

<p align="center">
  <img src="docs/ko/popup.png" width="420" alt="두 칸을 고른 격자 팝업">
</p>

## 사용 방법

1. 옮길 창을 선택합니다.
2. <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>Win</kbd> <kbd>Space</kbd> 키를 누르면 커서 위치에 격자가 나타납니다.
3. 칸을 드래그하거나 두 칸을 차례로 클릭하면 창이 그 자리로 옮겨집니다.

창 테두리나 제목 표시줄을 끌 때도 격자에 맞춥니다. 끄는 동안 칸 단위로 맞출지, 놓을 때 맞출지 설정에서 고를 수 있습니다. <kbd>Ctrl</kbd>+<kbd>Shift</kbd> 키를 누르고 있으면 창 어디든 잡을 수 있습니다. 왼쪽 단추로 끌면 격자에 맞추고, 오른쪽 단추로 끌면 맞추지 않습니다. 단축키는 설정에서 바꿀 수 있습니다.

## 기능

- 모니터마다 해상도에 맞춘 격자
- 격자 팝업에 모든 모니터를 실제 배치와 크기 비율대로 표시
- 자석, 스프링, 즉시 중에서 고르는 움직임
- 원래 크기: Wagnet이 바꾸기 전 크기로 복원
- 크기 유지: 지정한 앱의 창은 크기를 바꾸지 않고 위치만 옮김
- Wagnet이 실행되는 동안 Windows 창 맞춤 끄기
- Windows 강조색을 따르는 밝은 테마와 어두운 테마
- 10개 언어: 한국어, English, 日本語, 简体中文, 繁體中文, Español, Deutsch, Français, Português (Brasil), Русский
- 자동 업데이트

<p align="center">
  <img src="docs/ko/welcome.png" width="360" alt="처음 실행 화면">
  &nbsp;
  <img src="docs/ko/settings.png" width="430" alt="설정의 움직임 페이지">
</p>

## 설치

1. [WagnetSetup.exe를 다운로드](https://github.com/morphifacto/wagnet/releases/latest/download/WagnetSetup.exe)해 실행합니다.
2. 설치 파일에 아직 코드 서명이 없어서 「Windows의 PC 보호」 창이 나타날 수 있습니다. **추가 정보**를 선택한 후 **실행**을 선택하세요.
3. .NET 10 데스크톱 런타임이 없으면 설치 프로그램이 Microsoft에서 다운로드합니다.

Windows 11 64비트(x64)가 필요합니다.

제거하려면 설정 > 앱 > 설치된 앱 > Wagnet > 제거를 선택하거나, 설치 파일을 다시 실행하세요.

<p align="center">
  <img src="docs/ko/setup.png" width="420" alt="설치 화면">
</p>

## 개인정보

Wagnet은 개인정보를 수집하거나 외부로 보내지 않습니다. 설정(`wagnet.toml`)과 진단 로그(`wagnet.log`)는 이 PC에만 저장됩니다. Wagnet은 하루에 한 번 이 저장소에서 새 버전을 확인합니다. 설정 > 일반 > 업데이트에서 끌 수 있습니다. 업데이트는 서명과 체크섬을 확인한 후에만 설치합니다.

## 사용권

[사용권 계약](LICENSE.txt)에 따라 무료로 사용할 수 있습니다. 소스 코드는 공개하지 않습니다. 이 저장소는 설치 파일을 배포하는 곳입니다.

<br>

<p align="center"><sub>© 2026 <a href="https://morphifacto.com">morphifacto</a></sub></p>
