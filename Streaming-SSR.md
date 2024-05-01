## Streaming SSR

<br/>

<p align="center">
<img width="707" alt="CleanShot 2024-05-01 at 12 58 06@2x" src="https://github.com/jeongdopark/BCS/assets/72500346/a5ca18e7-615d-43c2-8187-bad1ffe13643">
</p>

주문 페이지에는 세 가지 API 호출을 통해 UI를 나타냅니다. 
1. 카테고리
2. 추천 메뉴
3. 카테고리별 메뉴
기존 구현에는 **모든 API 호출이 완료된 이후 한번에 렌더링이 진행**되었습니다.<br/>
Next의 Parallel Route를 적용하여 **각 영역을 나눈뒤 독립적으로 API 호출 및 렌더링**이 되도록 개선하였습니다. 

### ▪️ 비교
<table align="center">
    <tr>
      <td align="center">Before</td>
      <td align="center">After</td>
    </tr>
    <tr>
      <td align="center" width="500" height="400"><img src="https://github.com/jeongdopark/BCS/assets/72500346/1a04b2fd-9f55-4409-842c-b657aafb0c54" width="400"/></td>
      <td align="center" width="500"><img src="https://github.com/jeongdopark/BCS/assets/72500346/6269c860-15bd-44e2-93ac-07c7ea9a3a2f" width="400"/></td>
    </tr>
 </table>

### ▪️ Lighthouse 개선 지표

**이를 통해 FCP와 TBT를 개선하였고, Fallback UI를 통해 CLS 또한 개선하였습니다.** <br/>
FCP :0.4s → 0.3s, TBT : 300ms → 140ms, CLS : 0.09 → 0

<table align="center">
    <tr>
      <td align="center">Before</td>
      <td align="center">After</td>
    </tr>
    <tr>
      <td align="center" width="500"><img src="https://github.com/jeongdopark/BCS/assets/72500346/c48db040-89a6-4d25-bdcf-c5ab8d2bc49e" width="500"/></td>
      <td align="center" width="500" height="400"><img src="https://github.com/jeongdopark/BCS/assets/72500346/832c6b01-0fd0-4944-b5f3-e2c6f7388e52" width="500"/></td>
    </tr>
 </table>



