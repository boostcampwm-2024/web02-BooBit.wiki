<html>
<body>
<!--StartFragment--><h2>npm trends</h2>
<p><img src="https://github.com/user-attachments/assets/4e0de90d-774e-4ce4-b395-414a9d34d5d5" alt="image.png"></p>
<ul>
<li>prisma의 다운로드 수가 점차 증가 및 현재 가장 많음</li>
</ul>

<p><a href="https://npmtrends.com/prisma-vs-sequelize-vs-typeorm">https://npmtrends.com/prisma-vs-sequelize-vs-typeorm</a></p>

기능 | TypeORM | @prisma/client | Sequelize
-- | -- | -- | --
타입 지원 | TypeScript로 작성되어 강력한 타입 지원 제공. 데이터베이스 모델에 타입 정보 활용 가능 | TypeScript와 완벽히 통합되어 타입 안전성 보장, 코드 작성 시 오류 방지 | JavaScript로 작성되어 타입 지원 제한적. TypeScript용 타입 정의 파일 제공하여 어느 정도 타입 안전성 지원
쿼리 작성 방식 | QueryBuilder 제공. Active Record 패턴으로 모델 인스턴스에서 쿼리 실행 가능 | Prisma Client API로 직관적이고 체계적으로 쿼리 작성 가능. 복잡한 쿼리도 쉽게 작성 가능 | 다양한 메서드와 체인 방식을 통해 SQL 쿼리 생성 가능. 복잡한 쿼리 구성에 유리
데이터베이스 지원 | MySQL, PostgreSQL, SQLite, MariaDB, Oracle, MongoDB 등 다양한 데이터베이스 지원 | PostgreSQL, MySQL, SQLite, SQL Server 등 주요 데이터베이스 지원 | MySQL, PostgreSQL, SQLite, MSSQL 등 여러 SQL 데이터베이스 지원
사용 용이성 | 다양한 기능 제공하나 설정이 다소 복잡할 수 있음. TypeScript 초보자에게는 다소 어려움 | 직관적인 API와 간단한 마이그레이션으로 사용이 쉬움. 문서화가 잘 되어 있어 학습이 용이 | 간단한 API로 빠른 시작 가능. 그러나 복잡한 기능 사용 시 학습 필요
커뮤니티 및 지원 | 성장 중인 커뮤니티와 잘 정리된 문서 제공. 상대적으로 사용자 수 적어 문제 해결에 시간이 걸릴 수 있음 | 활발한 커뮤니티와 다양한 튜토리얼, 예제 제공. 문제 해결이 용이함 | 오랜 역사를 가진 라이브러리로 자료와 사용자 많음. 커뮤니티 지원 활발해 문제 해결이 용이
조인 지원 | relations 옵션 및 QueryBuilder를 사용한 관계 조인 지원 | 모델 간 관계를 통한 조인(include, select 옵션) 지원 | include 옵션을 사용하여 관계 기반 조인 지원
커서 기반 페이징 | 수동 구현 필요 (기본적으로 오프셋 기반 페이징 제공) | 기본적으로 cursor 옵션을 통해 커서 기반 페이징 지원 | 커서 기반 페이징 수동 구현 필요 (기본적으로 오프셋 기반 제공)


<p><a href="https://npm-compare.com/ko-KR/@prisma/client,sequelize,typeorm">https://npm-compare.com/ko-KR/@prisma/client,sequelize,typeorm</a></p>
<p><a href="https://medium.com/@tamartwena/node-js-data-access-layer-tools-which-orm-to-choose-40473bc09ad0">https://medium.com/@tamartwena/node-js-data-access-layer-tools-which-orm-to-choose-40473bc09ad0</a></p>
<ul>
<details>
<summary><p>오프셋과 커서 기반 페이징 GPT 답변</p></summary>

<h3>오프셋 기반 페이징 (Offset-based Pagination)</h3>
<ul>
<li><strong>설명</strong>: <code>OFFSET</code>과 <code>LIMIT</code> 구문을 사용하여 특정 위치에서 일정 개수의 데이터를 가져옵니다. 예를 들어, <code>LIMIT 10 OFFSET 20</code>은 21번째부터 30번째까지의 데이터를 조회합니다.</li>
<li><strong>장점</strong>:
<ul>
<li><strong>구현이 간단</strong>하고 널리 사용됩니다. SQL에서 지원하기 때문에 대부분의 ORM에서도 기본 기능으로 제공됩니다.</li>
<li><strong>데이터 위치와 관계없이</strong> 사용이 가능하여, 특정 페이지나 결과 집합으로 쉽게 이동할 수 있습니다.</li>
</ul>
</li>
<li><strong>단점</strong>:
<ul>
<li><strong>성능 저하</strong>: 페이지가 증가할수록 데이터베이스가 많은 데이터를 스캔해야 하므로 성능이 저하될 수 있습니다. 예를 들어, OFFSET이 1000인 경우 앞의 1000개 데이터를 무시하고 그 이후의 데이터를 검색하게 되어 비효율적입니다.</li>
<li><strong>데이터 변경에 취약</strong>: 데이터가 실시간으로 추가되거나 삭제되면, 페이지 간 이동 시 일관성이 떨어질 수 있습니다. 새 데이터가 추가되거나 삭제되면 페이지의 데이터 위치가 변경되기 때문입니다.</li>
</ul>
</li>
<li><strong>성능</strong>: 초반에는 성능이 우수하지만 페이지가 깊어질수록 성능이 급격히 저하됩니다. 특히 대량의 데이터에서 성능 문제가 두드러집니다.</li>
</ul>

<h3>커서 기반 페이징 (Cursor-based Pagination)</h3>
<ul>
<li><strong>설명</strong>: 특정 커서(기준 값)를 기준으로 다음 또는 이전의 데이터를 가져오는 방식입니다. 예를 들어, <code>cursor</code>가 특정 ID나 생성 날짜라면 이 값을 기준으로 이후의 데이터를 조회합니다.</li>
<li><strong>장점</strong>:
<ul>
<li><strong>고정된 커서로 일관성 유지</strong>: 데이터가 추가되거나 삭제되더라도 커서 기반으로 다음 데이터를 가져오기 때문에 일관성이 유지됩니다. 실시간 데이터 애플리케이션에서 특히 유리합니다.</li>
<li><strong>성능 우수</strong>: 페이지가 깊어져도 조회 범위를 기준으로 데이터를 가져오므로 성능이 일정하게 유지됩니다. 대규모 데이터에서 효과적입니다.</li>
</ul>
</li>
<li><strong>단점</strong>:
<ul>
<li><strong>구현 복잡성</strong>: 특정 필드를 커서로 설정하고 쿼리를 커스터마이징해야 하기 때문에, 오프셋 방식보다 구현이 복잡할 수 있습니다.</li>
<li><strong>임의 페이지 접근 불가능</strong>: 오프셋처럼 특정 페이지로 이동이 어려우며, 페이지 이동이 순차적으로 이루어져야 합니다.</li>
</ul>
</li>
<li><strong>성능</strong>: 조회 범위가 일정하므로 데이터가 많아도 성능이 안정적입니다. 특히 페이지가 깊어질수록 오프셋보다 훨씬 우수합니다.</li>
</ul>

</details>

<p>prisma 커서 방법 성능 개선</p>
<p><a href="https://study-easy-coding.tistory.com/165">https://study-easy-coding.tistory.com/165</a></p>
<p><a href="https://www.prisma.io/docs/orm/prisma-client/queries/pagination#cursor-based-pagination">https://www.prisma.io/docs/orm/prisma-client/queries/pagination#cursor-based-pagination</a></p>
</li>
</ul>
<h3>Prisma 선정 이유</h3>
<ul>
<li>
<p>데이터베이스 모델에 대한 <strong>타입 정의를 자동 생성</strong>하므로, 코드 작성 중에도 타입 안전성이 보장 ⇒ TypeScript 타입 체킹을 통해 <strong>컴파일 시점에서 오류를 조기에 감지</strong> 가능</p>
</li>
<li>
<p>최신 ORM 중 하나로, <strong>트렌디하고 활발한 커뮤니티</strong>와 <strong>지속적인 업데이트</strong>를 제공</p>
</li>
<li>
<p>Prisma 사용법</p>
<p><a href="https://suloth.tistory.com/207">https://suloth.tistory.com/207</a></p>
<p><a href="https://www.prisma.io/docs/getting-started/setup-prisma/start-from-scratch/relational-databases-typescript-mysql">https://www.prisma.io/docs/getting-started/setup-prisma/start-from-scratch/relational-databases-typescript-mysql</a></p>
</li>
</ul>
<!-- notionvc: 68a73bb6-3097-4e9d-b18e-c160ec765833 --><!--EndFragment-->
</body>
</html>