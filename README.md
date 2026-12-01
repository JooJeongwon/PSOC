# 온밸런스 (PSOC)

PCOS 식사 선택과 관리 경과를 체험하는 정적 프로토타입입니다.

- [데스크톱 데모](https://joojeongwon.github.io/PSOC/)
- [모바일 데모](https://joojeongwon.github.io/PSOC/mobile/)

`onbalance/`는 데스크톱 버전, `onbalance-mobile/`은 모바일 버전입니다. 각 폴더의 `dist/`에 배포 파일, `scripts/`에 HTML 생성 스크립트, `tests/`에 기능 검증이 있습니다.

## 로컬 실행

```sh
python3 -m http.server 8000 --directory onbalance/dist
```

모바일 버전은 `--directory onbalance-mobile/dist`로 실행합니다.

## 검증

```sh
(cd onbalance && node tests/smoke.cjs)
(cd onbalance-mobile && node tests/smoke.cjs)
```

`main`에 푸시하면 두 버전을 검증한 뒤 GitHub Pages로 배포합니다. 이미지 분석 결과와 건강 지표는 시연용이며 실제 의료 분석 기능은 제공하지 않습니다.
