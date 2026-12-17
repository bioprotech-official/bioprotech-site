# 검색 노출(SEO) 관리 메모

## 제품·뉴스를 고친 뒤
```
python3 tools/build_static_pages.py
```
- products/<id>.html, products/category-<id>.html, news/<id>.html 을 다시 만듭니다(직접 수정 금지).
- 원본 HTML에 제목·설명·canonical·구조화 데이터(JSON-LD)·영문 본문이 미리 들어갑니다.
- index.html, company/about.html 의 회사 정보 JSON-LD(<!--BP:ORG--> 블록)도 함께 갱신됩니다.
  회사 주소·전화·SNS가 바뀌면 build_static_pages.py 상단 ORGANIZATION 값을 고치세요.
- sitemap.xml 과 tools/indexnow-urls.txt 가 갱신됩니다.

## Bing에 바로 알리기 (IndexNow)
- 키 파일: /df10c03db304e042dd5a357d447562e1.txt (지우지 마세요)
- 배포 후 tools/indexnow-urls.txt 의 주소를 아래로 제출하면 Bing·Naver·Yandex 등이 바로 다시 수집합니다.
```
curl -X POST https://api.indexnow.org/indexnow -H "Content-Type: application/json" -d @- <<JSON
{"host":"www.protechsite.com","key":"df10c03db304e042dd5a357d447562e1","keyLocation":"https://www.protechsite.com/df10c03db304e042dd5a357d447562e1.txt",
 "urlList":[ ...tools/indexnow-urls.txt 의 주소들... ]}
JSON
```
  또는 Bing 웹마스터 도구 > URL 제출 화면에 주소를 붙여넣어도 됩니다.
