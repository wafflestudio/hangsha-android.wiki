### web과 다른 점

대부분의 경우는 web과 동일하지만, 안드로이드의 경우 filter를 적용할 때 "n개의 행사 보기" 때문에 조금 복잡한 로직을 사용해야 함. filter 체크박스 하나 클릭했다고 매번 서버에서 가지고 오기는 너무 무겁고 지연이 큼. <br>
<img width="365" height="245" alt="image" src="https://github.com/user-attachments/assets/606182e6-ecc3-4d48-bb8e-9dadfc776df8" />

### 현재 로직
맨 처음 calender가 init 될 때, 2가지를 요청함.

***

1. Filter에 있는 내용들을 고정시키기 우선 아무런 filter가 적용되지 않은 (모집 현황 조차도!) 채로 한 번 /month api를 가져옴.
- 이것은 filter를 고정하기 위함. 만약 모집 현황 2L filter가 적용된 채로 /month api를 보낸다고 생각해보면...
> 예를 들어서 orgId = 42인 event가 모두 모집 현황이 1L일 때 (즉 아직 모집을 하지 않았다면) 이를 server에서 보내지 않기 때문에 주최 기관에는 orgId = 42를 선택할 수가 없게 됨.
- 이를 막기 위해 전체 이벤트를 한 번 가져와서 filter를 적용함.  <br> <br>


2. 이후 곧바로 모집 현황 2L filter가 적용된 /month api를 가져옴.
- 이는 사용자에게 보여주기 위함.

***

3. filter에서 추가적으로 filter를 적용했을 때 아래에 뜨는 "n개의 행사 보기" << 이건 local 에서 counting함.

4. 이후 보기를 눌렀을때 다시 서버에 filter가 추가로 적용된 /month api를 요청함. 

***


즉 개수 세기 같은 가벼운 건 그냥 local에서 처리하고, 실제로 행사를 가지고 오는 건 server에 요청해서 보여준다고 생각하면 됌.