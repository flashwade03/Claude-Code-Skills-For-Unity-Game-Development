# Claude Code Skills for Unity Game Development

Unity 게임 개발 시 Claude Code와 함께 사용하는 스킬 모음입니다.

## Skills

### unity-asset-guide

유명 Unity 에셋들의 사용 패턴과 주의사항(pitfalls)을 모아놓은 스킬입니다.

**사용법:**
```
/unity-asset-guide [package]
```

**지원 에셋:**

| Package | Description | Status |
|---------|-------------|--------|
| soap | Scriptable Object Architecture Pattern | ✅ |
| feel | MMFeedbacks feedback system | ✅ |
| dotween | Tween animation | 🚧 Coming soon |

**예시:**
```
/unity-asset-guide soap   # SOAP 사용 패턴 및 주의사항
/unity-asset-guide feel   # FEEL 사용 패턴 및 주의사항
```

## Installation

1. Claude Code 설정 디렉토리에 스킬 폴더를 복사합니다:
```bash
cp -r unity-asset-guidelines-skill ~/.claude/skills/
```

2. Claude Code를 재시작합니다.

## Structure

```
unity-asset-guidelines-skill/
├── SKILL.md                 # 스킬 진입점
└── docs/
    ├── SOAP/
    │   ├── patterns.md      # 사용 패턴
    │   ├── pitfalls.md      # 주의사항 체크리스트
    │   └── pitfalls/        # 상세 문제 해결 가이드
    └── FEEL/
        ├── patterns.md
        ├── pitfalls.md
        └── pitfalls/
```

## Contributing

새로운 에셋 가이드라인 추가 시:
1. `docs/[ASSET_NAME]/` 디렉토리 생성
2. `patterns.md` - 사용 패턴 문서화
3. `pitfalls.md` - 주의사항 체크리스트 작성
4. `pitfalls/` - 상세 문제 해결 가이드 (필요 시)

## License

Apache License 2.0
