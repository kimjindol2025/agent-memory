# agent-memory: AI 에이전트 통합 플랫폼

Claude AI를 위한 **메모리 + RAG + 프롬프트 관리 + 피드백** 통합 플랫폼.

## 핵심 아이디어

```
POST /agent/query {user_id, question}
↓
[Step 1] 메모리 로드 (사용자 대화 히스토리)
[Step 2] 프롬프트 선택 (A/B 성능 기반)
[Step 3] RAG 검색 (FTS5 + cosine-sim)
[Step 4] AI 응답 생성
[Step 5] 메모리 저장 (자동)
[Step 6] 피드백 ID 발급
↓
응답: {answer, sources, feedback_id}
```

**한 번의 API 호출**로 전체 파이프라인 자동 실행.

## 프로젝트 구조

```
agent-memory/
├── src/
│   ├── memory.fl        # 장기 메모리 (SQLite CRUD)
│   ├── rag.fl           # RAG 검색 (FTS5)
│   ├── prompt-mgr.fl    # 프롬프트 A/B 관리
│   ├── feedback.fl      # 피드백 수집
│   └── pipeline.fl      # 통합 파이프라인
├── app/
│   └── server.fl        # HTTP 서버 (포트 30250)
├── db/
│   └── memory.sqlite    # SQLite 파일
└── README.md
```

## 실행

### 서버 시작
```bash
node /root/kim/freelang-v11/bootstrap.js run /root/kim/agent-memory/app/server.fl
```

### API 테스트
```bash
curl -X POST http://localhost:30250/agent/query \
  -H 'Content-Type: application/json' \
  -d '{"user_id":"user1","question":"FreeLang이란?"}'

응답:
{
  "status": "ok",
  "answer": "Based on 3 documents: FreeLang이란?",
  "sources": [...],
  "feedback_id": "fb_1234567890"
}
```

### 메모리 조회
```bash
curl http://localhost:30250/agent/memory/user1
```

## 기술 스택

- **FreeLang v11**: 전체 구현
- **SQLite**: 메모리 저장소
- **FTS5**: 전문 검색 (RAG)
- **stdlib-workflow**: 파이프라인 자동화
- **stdlib-db**: 데이터 지속성

## 재사용 자원

- `stdlib-workflow` — 단계별 자동 실행
- `stdlib-agent` — 에이전트 상태머신 (향후)
- `stdlib-cache` — 세션 캐시 (향후)
- `stdlib-ai` — Claude API 호출 (향후)

## 다음 단계

- [ ] 실제 Claude API 연동 (ai-call)
- [ ] 벡터 임베딩 (embed)
- [ ] 메모리 요약 (장기 → 단기 압축)
- [ ] 대시보드 (프롬프트 A/B 성능 시각화)
- [ ] Redis/멀티 에이전트 지원

## 포트

- **30250**: agent-memory API 서버
