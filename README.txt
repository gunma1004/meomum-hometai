머뭄홈타이 정적 사이트 배포 패키지 (https://meomum-hometai.netlify.app)
=====================================================

포함 파일:
- index.html (메인 페이지)
- seoul/index.html ~ dongducheon/index.html (31개 지역 페이지)
  * 각 페이지 하단에 '가까운 지역(5곳)' + '전체 지역 안내(31곳)' + '← 홈으로' 포함
  * 지역별 고유 Title / Description / Canonical / JSON-LD(HealthAndBeautyBusiness, FAQPage) 적용
- robots.txt
- sitemap.xml (총 32개 URL)

배포 전 넣어야 할 파일:
1. images/main_banner.png (메인 배너 및 OG 이미지)
2. images/region_bg.png (지역 공통 배경 이미지)
3. (선택) images/{지역슬러그}_bg.png (예: seoul_bg.png) — 없으면 자동으로 region_bg.png 표시
4. favicon.ico, favicon-48.png, favicon-96.png, favicon.svg, apple-touch-icon.png

주의:
- 기존 샘플 사이트 소유권 확인 메타태그(네이버/구글)와 GA4/Google Ads 추적 태그는 제거했습니다.
- Netlify 배포 후 새 사이트 기준의 메타태그와 스크립트를 <head> 안에 추가해 주세요.
