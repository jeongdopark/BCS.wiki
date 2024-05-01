## Tanstack Query ) 서버사이드에서 pre-fetch & Tanstack Query 컨벤션 리팩토링


### 1. prefetchQuery를 활용한 서버사이드 pre-fetch

### ▪️ 문제
서버 컴포넌트에서 데이터를 패칭한 후 클라이언트 컴포넌트로 전달하는 형태의 설계를 했습니다. <br/>
프로젝트 초반에는 데이터 패칭을 서버 컴포넌트에서 진행하는 형태였기에, Next의 [fetch](https://nextjs.org/docs/app/api-reference/functions/fetch)를 사용했습니다.<br/>
클라이언트 컴포넌트에서도 데이터 패칭을 해야하는 경우가 종종 생겼는데, 이와 같은 경우에는 useEffect를 사용했습니다. <br/>
useEffect로 데이터 패칭을 하게 될 경우
1. **서버 사이드와 클라이언트 사이드에서 중복 요청이 이루어질 수 있다. 즉, 서버사이드와 클라이언트사이드 간의 데이터 공유의 문제**
2. **컴포넌트 내부의 useEffect로 데이터 패칭하는 명령형 코드가 작성된다.**
3. **캐싱 기능이 없다.**
<br/>

또한, [Next 공식문서](https://nextjs.org/docs/app/building-your-application/data-fetching/fetching-caching-and-revalidating#fetching-data-on-the-client-with-third-party-libraries)와, [React 공식문서](https://react-ko.dev/reference/react/useEffect#fetching-data-with-effects)에서 라이브러리 사용을 나름 권장하고 있습니다.

### ▪️ 해결
이와 같은 이유로 Tanstack Query를 도입하였고, <br/>
prefetchQuery를 활용하여 서버 사이드에서 데이터를 패칭한 뒤 캐싱된 데이터를 클라이언트 사이드에서 재사용하는 방식으로 데이터를 관리하였습니다.

이를 통해 위에 세 가지 문제점이 모두 해결이 가능합니다.
1. **Tanstack Query의 동일한 Query Key를 통해 서버측과 클라이언트측의 데이터 공유 가능.**
2. **컴포넌트 내부에서 선언형으로 데이터 패칭 가능.**
3. **캐싱, 펜딩 상태, 로딩 상태 등 다양한 기능 활용 가능.**

<br/>

### 2. Tanstack Query 컨벤션

### ▪️문제

hooks 폴더 하위에 mutation과 query 폴더를 위치시켜 각각 useMutation, useQuery 관련 함수를 관리했습니다. <br/>
점차 파일의 개수가 늘면서 파일의 위치를 찾는 것에 어려움을 경험하였고, 이는 이어서 유지보수 측면에서 좋지 않음을 느꼈습니다.

<table align="center">
    <tr>
      <td align="center">Before</td>
      <td align="center">After</td>
    </tr>
    <tr>
      <td align="center" width="200" height="200"><img src="https://github.com/jeongdopark/BCS/assets/72500346/d3ea2c9b-7660-4e51-8d1a-c22aaa6a3565" width="200"/></td>
      <td align="center" width="200" height="200"><img src="https://github.com/jeongdopark/BCS/assets/72500346/03260933-4b9e-4457-8faf-e0ba91e1d01c" width="200"/></td>
    </tr>
 </table>


### ▪️해결

hooks 하위에 서비스 별로 폴더를 구성하였고, 각 폴더 하위에는 다음과 같이 세 가지의 파일로 구성하였습니다.<br/> 
- ~Service.ts : API 호출 함수
- queries.ts : Query Key와 Query Option 관리
- use~Service.ts : useQuery, useMutation 관련 함수 관리

### 1. **~Service : API 호출 함수**

<img width="1013" alt="CleanShot 2024-05-01 at 14 12 28@2x" src="https://github.com/jeongdopark/BCS/assets/72500346/799a1bd7-4729-4b45-b518-9aee1f9c4b93">

한 곳에서 API 호출 함수들을 관리함으로써, 가독성과 유지보수 측면에 이점이 있습니다.


### 2. queries.ts : Query Key와 Query Option 관리

<img width="823" alt="CleanShot 2024-05-01 at 14 12 43@2x" src="https://github.com/jeongdopark/BCS/assets/72500346/98a373fc-741e-4cc3-8787-b6b9779fb5ba">

Tanstack Query에서 Query Key의 역할은 중요합니다. <br/>
Query Key를 통해 캐시와 상호작용 할 수 있고 특정 쿼리를 무효화할 수 있고 키의 변경을 통해 자동으로 데이터를 불러올 수도 있습니다. <br/>
중요성을 가진 Query Key를 하드코딩으로 작성하기 보단 상수화 시켜서 관리하는 것이 좋을 것이라 판단하였습니다. <br/>
Query Key 관리에 대해 [메인테이너 분의 블로그 글](https://tkdodo.eu/blog/effective-react-query-keys#use-query-key-factories)을 참고하여 Query Key Factory를 통해 관리하였습니다. <br/>
이를 통해 유지보수의 측면과 휴먼 에러를 방지할 수 있으며, 선언적으로 쿼리키를 사용할 수 있는 장점이 있습니다.

### 3. **use~Service.ts : useQuery, useMutation 관련 함수 관리**

<img width="932" alt="CleanShot 2024-05-01 at 14 13 31@2x" src="https://github.com/jeongdopark/BCS/assets/72500346/7fe8a851-cb2e-4abd-9b84-7d6c377d5fec">

<br/>
<br/>

각 서비스별로 관리함으로써 파일에 접근성과 유지보수 측면에 이점이 있었고,
Factory를 형태로 Query Key를 관리함으로써 휴먼에러 방지, 유지보수 측면의 이점과 선언적 프로그래밍의 장점을 얻을 수 있었습니다.
