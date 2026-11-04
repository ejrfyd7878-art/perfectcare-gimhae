# 퍼펙트케어 김해점 GitHub Pages 홈페이지

## 업로드 방법
1. GitHub에서 새 공개 저장소 `perfectcare-gimhae`를 생성합니다. (기존 저장소 파일을 삭제하거나 덮어쓰지 마세요.)
2. ZIP을 컴퓨터에서 압축 해제합니다. 압축 해제한 폴더 **안의 내용물**(index.html, assets, services, blog, works, robots.txt)을 저장소 최상단에 업로드합니다. 폴더째 한 단계 더 중첩하지 마세요.
3. GitHub 저장소 Settings > Pages > Build and deployment에서 Deploy from a branch, main, /(root)를 선택하고 Save합니다.
4. 공개 주소는 보통 `https://사용자이름.github.io/perfectcare-gimhae/`입니다. 실제 계정명 확인 후 확정합니다.

## 검색등록 전 필수 작업
- 실제 GitHub Pages 주소 또는 연결된 도메인을 확정하고, 모든 HTML 문서에 해당 실제 페이지의 canonical URL을 추가합니다. 현재는 틀린 URL이 들어가는 것을 막기 위해 canonical을 넣지 않았습니다.
- robots.txt에 `Sitemap: https://실제-주소/sitemap.xml` 한 줄을 추가합니다. **현재 sitemap.xml은 포함되어 있지 않습니다.** 사이트 최종 URL이 확정된 후 전체 URL로 생성해야 합니다.
- 네이버 서치어드바이저와 구글 서치콘솔에서 사이트 소유권 확인, 사이트맵 제출, 색인 상태 확인을 진행합니다.
- 상담 전화번호·폼 링크, 사업자 상세정보와 브랜드 로고는 실제 정보를 확인한 뒤 반영합니다.
- 실제 작업사례는 당사 작업임이 확인된 사진과 기록만 게시합니다.
- 본 홈페이지는 정적 HTML이며 관리자 글쓰기 화면이 없습니다. 새 글은 HTML 파일을 추가하고 목록과 sitemap을 갱신하는 방식입니다. 이후 작업사례 추가 자동화가 가능합니다.
- 검색 등록이나 사이트맵 제출만으로 검색 노출 또는 상위 순위가 보장되지는 않습니다.

## 주요 폴더
- index.html: 메인
- services/: 청소 업종별 서비스 페이지
- blog/: 정보성 블로그 글
- works/: 실제 작업사례 목록
- assets/style.css: 전체 디자인
