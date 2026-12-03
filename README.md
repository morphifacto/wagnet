<p align="center">
  <img src="docs/logo.png" width="112" alt="Wagnet 로고">
</p>

<h1 align="center">Wagnet</h1>

<p align="center">
  <b>단축키 하나로, 창을 격자에 착.</b><br>
  Windows 11을 위한 창 배치 도구
</p>

<p align="center">
  <a href="https://github.com/morphifacto/wagnet/releases/latest"><img src="https://img.shields.io/github/v/release/morphifacto/wagnet?label=%EC%B5%9C%EC%8B%A0%20%EB%B2%84%EC%A0%84&color=3B82F6&style=flat-square" alt="최신 버전"></a>
  <img src="https://img.shields.io/badge/Windows-11-20242C?style=flat-square" alt="Windows 11">
  <img src="https://img.shields.io/badge/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-x64-20242C?style=flat-square" alt="x64">
  <img src="https://img.shields.io/badge/%EA%B0%80%EA%B2%A9-%EB%AC%B4%EB%A3%8C-E5484D?style=flat-square" alt="무료">
</p>

<p align="center">
  <a href="https://github.com/morphifacto/wagnet/releases/latest/download/WagnetSetup.exe"><img src="https://img.shields.io/badge/%E2%AC%87%20%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-Windows%2011%20%C2%B7%20x64-3B82F6?style=for-the-badge&labelColor=20242C" height="42" alt="다운로드 — Windows 11 · 64비트(x64)"></a>
</p>

<p align="center">
  <sub><b>WagnetSetup.exe</b> · Windows 11 64비트 (x64) · 약 1 MB · .NET 10 실행 환경이 없으면 함께 설치해요</sub><br>
  <sub><a href="https://github.com/morphifacto/wagnet/releases">버전별 바뀐 것</a> &nbsp;·&nbsp; <a href="#english">English</a></sub>
</p>

<br>

<p align="center">
  <img src="docs/popup.png" width="420" alt="격자 팝업: 지금 창 자리(파란 테두리)와 옮길 칸 범위(파란 면)">
</p>

## 이렇게 써요

1. 옮길 창을 클릭해 두고
2. <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>Win</kbd> <kbd>Space</kbd> 를 누르면 커서 위치에 격자가 떠요
3. 칸을 드래그하거나 두 칸을 차례로 클릭하면, 그 자리로 창이 옮겨져요

단축키는 설정에서 바꿀 수 있어요. 창 테두리를 끌거나 제목 표시줄로 옮길 때도 칸에 맞춰져요.

## 할 수 있는 것

| | |
|---|---|
| **격자 팝업** | 커서 위치에 격자가 뜨고, 고르는 칸 범위와 지금 창 자리가 실제 화면에도 파란 덮개로 보여요 |
| **끌어도 격자** | 창 테두리를 끌거나 제목 표시줄로 옮겨도 칸 단위로 맞춰요 — <kbd>Ctrl</kbd>을 누른 채 잡으면 Windows 기본 동작 |
| **격자 효과** | 자석 · 스프링 · 즉시 — 창이 칸으로 미끄러져 들어가는 느낌을 고르고, 빠르기도 조절해요 |
| **그림 효과** | 크기가 바뀌는 동안 흐림 · 픽셀 그림으로 부드럽게 이어 줘요 |
| **모니터마다** | 해상도에 맞춰 격자를 자동으로 정하고, 모니터마다 따로 바꿀 수 있어요 |
| **원래 크기 · 크기 유지** | 바꾸기 전 크기로 되돌리고, 크기를 바꾸면 안 되는 프로그램은 자리만 옮겨요 |
| **자동 업데이트** | 새 버전이 나오면 알아서 설치하고 알려 줘요 |
| **밝은 · 어두운 테마** | Windows 테마와 강조색을 그대로 따라가요 |

<p align="center">
  <img src="docs/welcome.png" width="360" alt="처음 실행 화면">
  &nbsp;
  <img src="docs/settings.png" width="430" alt="설정 — 움직임">
</p>

## 설치

1. [**WagnetSetup.exe 다운로드**](https://github.com/morphifacto/wagnet/releases/latest/download/WagnetSetup.exe) 후 실행하고 「설치」를 눌러요.
   .NET 10 데스크톱 실행 환경이 없으면 Microsoft에서 받아 함께 설치해요.
2. 아직 코드 서명이 없어서 Windows가 「Windows의 PC 보호」 창을 띄울 수 있어요 — 「추가 정보」 → 「실행」을 눌러 주세요.
3. 다 되면 처음 실행 화면이 떠요. 그 창으로 바로 단축키를 눌러 봐도 돼요.

**제거** — 설정 › 앱 › 설치된 앱 › Wagnet › 제거. 설치 파일을 다시 실행해도 복구하거나 제거할 수 있어요.

<p align="center">
  <img src="docs/setup.png" width="420" alt="설치 화면">
</p>

## 요구 사항

- Windows 11, 64비트 (x64 — Intel·AMD)
- .NET 10 데스크톱 실행 환경 — 설치할 때 없으면 자동으로 설치해요

## 개인정보

Wagnet은 개인정보를 모으거나 밖으로 보내지 않아요. 설정(`wagnet.toml`)과 진단 기록(`wagnet.log`)은 이 PC에만 저장돼요.
자동 업데이트는 하루에 한 번 이 저장소에서 새 버전이 있는지만 확인해요 (설정 › 일반 › 업데이트에서 끌 수 있어요).
받은 업데이트는 서명과 지문을 확인한 뒤에만 설치해요.

## 사용권

무료로 쓸 수 있으며 [사용권 계약](LICENSE.txt)을 따릅니다. 소스 코드는 공개하지 않으며, 이 저장소는 설치 파일 배포용이에요.

<br>

---

<a id="english"></a>

### English

**Wagnet** is a window-placement tool for Windows 11. Click a window, press <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>Win</kbd> <kbd>Space</kbd>, and drag across the grid that appears at your cursor — the window glides into place. Dragging a window's border or title bar snaps to the same grid.

- Magnet / spring / instant motion, blur or pixel transition while resizing
- Per-monitor grids sized to each display's resolution
- Restore the original size, or keep a program's size and only move it
- Follows the Windows light/dark theme and accent color
- Updates itself automatically (signed and checksum-verified)

[**Download WagnetSetup.exe**](https://github.com/morphifacto/wagnet/releases/latest/download/WagnetSetup.exe) · Windows 11, 64-bit (x64) · about 1 MB · free to use under the [license agreement](LICENSE.txt) · the source code is not public.

<br>

<p align="center">
  <sub>© 2026 <a href="https://morphifacto.com">morphifacto</a></sub>
</p>
