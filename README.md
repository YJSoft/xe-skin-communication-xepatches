# XE Patches 커뮤니케이션 스킨

XpressEngine 1.x용 반응형 커뮤니케이션 스킨. [XE Patches 레이아웃](https://github.com/YJSoft/xe-layout-xepatches)과 같은 디자인이며, 레이아웃의 색·글꼴 값(`layouts/xe_patches/css/tokens.css`)을 그대로 씁니다. [XE Patches](https://xe-patches.c01.kr/) 사이트에서 쓰고 있습니다.

## 설치

저장소 내용을 XE 설치 폴더에 그대로 복사합니다.

```
modules/communication/skins/xe_patches/      PC 스킨 (반응형)
modules/communication/m.skins/xe_patches/    모바일 스킨 (PC 스킨 파일을 그대로 불러옴)
```

관리자 → 커뮤니케이션 설정에서 PC 스킨과 모바일 스킨으로 "XE Patches"를 고릅니다.

쪽지함(받은·보낸·보관), 쪽지 읽기, 친구 목록과 그룹, 쪽지 보내기·친구 추가 팝업을 포함합니다. 계정 탭과 폼 스타일은 회원 스킨의 파일을 그대로 불러와서, 쪽지·친구 화면이 회원 화면과 같은 탭 줄에 나옵니다. 모바일에서는 쪽지 보내기를 팝업 대신 페이지 안에 띄웁니다.

## 요구 사항

- XpressEngine 1.x
- [XE Patches 레이아웃](https://github.com/YJSoft/xe-layout-xepatches). 다른 레이아웃에서는 색과 글꼴 값이 없어 모양이 맞지 않습니다.
- [XE Patches 회원 스킨](https://github.com/YJSoft/xe-skin-member-xepatches) (`modules/member/skins/xe_patches`). 이 스킨의 `common_header.html`, `common_footer.html`, `_popup.html`이 회원 스킨 경로를 직접 참조합니다.

## 라이선스

GPL-2.0-or-later. [NOTICE](NOTICE)에 출처 고지가 있습니다.
