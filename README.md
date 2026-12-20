# my-favorite-things

Le Journal de SOL: 향수장, 옷장, 공방을 담는 취향 아카이브 사이트.

## 폴더

- `design/`: 프렌치 매거진 디자인 시안 (시작점, 아직 사이트로 빌드하지 않음)
- `.claude/skills/impeccable/`: [Impeccable](https://github.com/pbakaus/impeccable) 디자인 스킬 (Apache 2.0, 라이선스와 고지문은 `third_party/impeccable/`)
- `.claude/skills/kubai-icons/`: [Kubai Icons](https://github.com/kubai087/kubai-icons) 스킬 (Kubai Icons License, 원본 저장소를 서브모듈로 연결)
- `.claude/skills/apple-design/`: [apple-design](https://github.com/dickwu/apple-design-skill) 스킬, 애플 HIG 기준 화면 리뷰 (MIT, 애플 가이드라인 원문이 들어 있어 원본 저장소를 서브모듈로 연결)
- `.claude/skills/emil-apple-design/`: [emilkowalski/skills](https://github.com/emilkowalski/skills)의 apple-design 스킬, Designing Fluid Interfaces 기반 모션 (MIT, 이름만 `emil-apple-design`으로 바꿈, 고지문은 `third_party/emil-skills/`)

## 받을 때

Kubai Icons와 apple-design은 서브모듈이라 함께 받아야 해.

```bash
git clone --recurse-submodules https://github.com/evenoa9218-gif/my-favorite-things
# 이미 받았다면
git submodule update --init
```
