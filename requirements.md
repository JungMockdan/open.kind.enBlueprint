# en Blueprint System - 요구사항 정의서

## 1. 개요

### 1.1 프로젝트 개요
- **프로젝트명**: en Blueprint Engine
- **프로젝트유형**: Context Engineering 도구
- **핵심기능**: LLM 컨텍스트 관리 및 최적화
- **대상사용자**: 소프트웨어 엔지니어, AI 개발자

### 1.2 프로젝트 배경
Claude Context Engineering 가이드에 기반한 컨텍스트 관리 시스템을 구현하여, 제한된 컨텍스트 윈도에서 최대 성능을 달성한다.

### 1.3 용어 정의
| 용어 | 정의 |
|------|------|
| Context Engineering | LLM에 입력될 전체 컨텍스트(토큰)를 설계·관리하는 prática |
| High-Signal Context | 작업에 가장 관련성 높은 정보 |
| Context Budgeter | 토큰 임계값 감지 및 경고 시스템 |

---

## 2. 기능 요구사항

### 2.1 High-Signal Context Selection (Pruning Logic)

#### FR-01: 입력 분류 기능
- 사용자 입력을 'Critical'과 'Optional'로 분류
- 분류 기준: 작업 관련성 점수

#### FR-02: Context Budgeter
- 토큰 임계값 감지
- 임계값 초과 시 사용자 경고
- 프러닝 제안

#### FR-03: 자동 프러닝
- 저우선순위 컨텍스트 자동 제거
- 핵심 정보 보존

### 2.2 Structured Information (XML Tagging)

#### FR-04: 자동 XML 래핑
- 생성된 출력을 4가지 태그셋으로 래핑
- `<system_instructions>`: 핵심 동작 및 톤
- `<constraints`: 네거티브 제약 및 안전 레일
- `<project_context>`: 기술 스택 및 파일 구조
- `<tools>`: 동적 검색 및 액션 정의

#### FR-05: 파싱 기능
- XML 태그 기반 파싱
- 구조화된 정보 추출

### 2.3 Compaction & Summarization Strategy

#### FR-06: Memory/History 압축
- 이전 작업 상태를 구조화된 요약으로 압축
- 템플릿 기반 압축

#### FR-07: 진행 리포트 생성
- periodic progress report 생성
- 핵심 milestone 추출

### 2.4 Hybrid Retrieval Design (Just-in-Time)

#### FR-08: Skeleton Map 생성
- 파일 경로 및 시그니처 맵 생성
- 전체 소스 코드 대신 메타데이터 제공

#### FR-09: File-on-Demand Reader
- 필요할 때 특정 파일만 읽어오는 기능
- 지연 로딩 지원

### 2.5 Multi-Agent Context Isolation

#### FR-10: 서브에이전트 블루프린트 생성
- Architect 블루프린트
- Coder 블루프린트
- Tester 블루프린트
- 각 에이전트 전용 컨텍스트 생성

#### FR-11: 컨텍스트 격리
- 에이전트 간 컨텍스트 간섭 방지
- 독립적인 컨텍스트 윈도우

---

## 3. 비기능 요구사항

### 3.1 성능 요구사항
- **NFR-01**: 토큰 사용량 50% 이상 최적화
- **NFR-02**: 응답 시간 2초 이내

### 3.2 확장성 요구사항
- **NFR-03**: 모듈식 아키텍처로 유연한 확장 지원

### 3.3 사용성 요구사항
- **NFR-04**: 직관적인 사용자 인터페이스
- **NFR-05**: Wizard 기반 프로젝트 설정

### 3.4 신뢰성 요구사항
- **NFR-06**: 핵심 데이터 손실 방지
- **NFR-07**: Graceful degradation

---

## 4. 기술 스택

### 4.1 개발 언어
- TypeScript / JavaScript

### 4.2 프레임워크
- Node.js 기반 런타임

### 4.3 주요 라이브러리
- XML 파싱 라이브러리
- 토큰 계산 유틸리티
- 템플릿 엔진

### 4.4 아키텍처 패턴
- 모듈식 아키텍처
- 플러그인 시스템