# Job Collector

병원과 채용 플랫폼에 흩어진 공고를 모아 기관, 직무, 키워드로 검색하는 도구입니다. 사이트별 수집 결과를 하나의 검색 흐름으로 연결하고 JSON으로 반환합니다.

## 주요 기능

- 병원 채용 사이트와 채용 플랫폼의 공고 수집
- 기관별 검색 및 여러 출처의 공고 통합 검색
- 검색어와 직무 분류를 이용한 필터링
- AI 도구 등에서 호출할 수 있는 명령행 어댑터와 JSON 응답

## 처리 흐름

```text
검색어·기관 선택 → 사이트별 수집 → 검색 결과 정리 → JSON 반환
```

병원 사이트별 수집기는 `crawl_*.py`에, 수집 대상과 실행 흐름은 `main.py`에 구성되어 있습니다. `mcp_adapter.py`는 검색 명령의 입력과 성공·오류 응답을 공통 형태로 제공합니다. MCP 서버 자체가 아니라 명령행 어댑터입니다.

## 사용 예시

프로젝트 루트에서 실행합니다.

```bash
# 지원하는 검색 출처 확인
python3 mcp_adapter.py list_sources

# 특정 기관 검색
python3 mcp_adapter.py search_source --code dkuh --keyword "전산"

# 여러 출처에서 통합 검색
python3 mcp_adapter.py search_combined --keyword "emr"
```

출력은 `ok`, `tool`, `input`, `data`, `error` 필드를 포함한 JSON입니다. 상세 명령과 설정은 [MCP 도구 안내](MCP_TOOLS.md)를 참고하세요.

잡코리아·사람인 검색에는 Node.js가 필요하며, 관련 CLI가 빌드되지 않은 경우 최초 실행 시 의존성을 설치하고 빌드합니다. 검색 결과는 대상 사이트의 상태와 구조에 따라 달라질 수 있습니다.

## 외부 프로젝트

`job-search-mcp-main/`에는 채용 플랫폼 검색에 사용하는 [job-search-mcp](https://www.npmjs.com/package/job-search-mcp)가 포함되어 있습니다. 해당 프로젝트의 설명과 라이선스는 디렉터리 안의 [README](job-search-mcp-main/README.md)와 [LICENSE](job-search-mcp-main/LICENSE)를 참고하세요.
