# en Blueprint Engine - 개발Plan

## Depth 1: 아키텍처 설계

### 1-1. Context Engineering 핵심 모듈 설계
- [1-1-1] **Pruning Logic 모듈** - High-Signal Selector 구현
- [1-1-2] **XML Tagging Parser** - Structured Output Generator 구현
- [1-1-3] **Summarization Engine** - Compaction Strategy 구현
- [1-1-4] **Just-in-Time Retrieval Hooks** - Hybrid Fetcher 구현
- [1-1-5] **Multi-Agent Context Isolator** - 서브에이전트 분리 로직

### 1-2. 데이터 플로우 아키텍처 정의
- [1-2-1] 입력 → 처리 → 출력 플로우 정의
- [1-2-2] 모듈 간 인터페이스 설계

### 1-3. 사용자 인터페이스 (Wizard) 구조 설계
- [1-3-1] 프로젝트 설정 마법사
- [1-3-2] 컨텍스트 편집 UI

---

## Depth 2: 핵심 기능 구현

### 2-1. Pruning Logic 구현
- [2-1-1] 토큰 임계값 감지 알고리즘
- [2-1-2] Context Budgeter UI 컴포넌트

### 2-2. XML Tagging 시스템 구현
- [2-2-1] 4가지 태그셋 정의
  - `<system_instructions>`
  - `<constraints>`
  - `<project_context>`
  - `<tools>`
- [2-2-2] 자동 래핑 파서

### 2-3. Summarization Template 구현
- [2-3-1] Memory/History 압축 템플릿
- [2-3-2] 진행률 리포트 생성기

### 2-4. Hybrid Retrieval 구현
- [2-4-1] Skeleton Map 생성기
- [2-4-2] File-on-demand Reader 도구

---

## Depth 3: 통합 및 검증

### 3-1. Multi-Agent 모드 구현
- [3-1-1] 서브에이전트 블루프린트 생성기
  - Architect 블루프린트
  - Coder 블루프린트
  - Tester 블루프린트

### 3-2. End-to-End 테스트
- [3-2-1] 통합 테스트 시나리오
- [3-2-2] 성능 검증

### 3-3. 문서화 및 배포
- [3-3-1] 사용자 가이드
- [3-3-2] API 문서
- [3-3-3] 배포 구성

---

## 진행 상태 추적

| Depth | Task | Status |
|-------|------|--------|
| 1 | 아키텍처 설계 | - |
| 2 | 핵심 기능 구현 | - |
| 3 | 통합 및 검증 | - |