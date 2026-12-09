CXXXXD 낚시용품 쇼핑몰
========================

파일 구성
- index.html : 쇼핑몰 화면 전체
- schema.sql : Supabase 테이블, RLS 정책, 예시 상품
- img/ : SVG 및 PNG 이미지

설치 및 공개 순서
1. Supabase 프로젝트에서 SQL Editor를 열고 schema.sql 전체를 붙여 넣어 실행합니다.
2. Supabase 프로젝트 설정의 API 관련 페이지에서 Project URL과 공개용 Publishable key 또는 anon key를 확인합니다.
   화면 이름이나 메뉴 위치가 다르면 '확인 필요'입니다. secret/service_role 키는 사용하지 마세요.
3. index.html 맨 아래 JavaScript 설정에서 SUPABASE_URL과 SUPABASE_KEY 두 값만 교체합니다.
4. GitHub에서 새 저장소를 만들고 index.html, schema.sql, img 폴더를 업로드합니다.
5. 저장소 Settings > Pages에서 배포 설정을 확인하고 공개 주소를 엽니다. 메뉴가 다르면 '확인 필요'입니다.

주의
- 실제 결제는 없습니다.
- 장바구니는 접속한 브라우저의 localStorage에만 저장됩니다.
- 주문은 Supabase orders 테이블에 INSERT만 합니다. 저장한 주문 행을 다시 읽지 않습니다.
- 공개 키는 브라우저에 노출되는 키입니다. secret 또는 service_role 키를 절대 넣지 마세요.
- 실제 판매용으로 전환할 때는 스팸 방지, 주문 검증, 개인정보 보호 조치를 추가해야 합니다.
