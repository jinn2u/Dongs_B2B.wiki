[변경로그 보기](https://github.com/jinn2u/Dongs_B2B/commit/7a6da98501dc38c7175348ea29683a83aa1caf92)

# 제목 없음

# 🗒 Dishes를 OrderItem으로 변경한 이유


```TypeScript
@Field(()=>[Dish])
@ManyToMany(()=> Dish)
@JoinTable()
dishes: Dish[]
```
```
order entity는 dishes배열을 가진다.
하지만 실제로 저장할 array는 단순한 Dish array이 아니라 dishOption이 되어야 한다.
사용자는 음식을 고를 때 사이즈나, 맛 등을 선택해야 한다. 따라서 이러한 것들을 저장할 모델이 필요하다.
⇒ user가 원하는 dish랑 user가 choice한 property를 저장해야 한다.
```
<hr/>

# 🗒 DishOption을 entity의 relationship으로 생성하지 않은 이유

```
점주가 원할 때 옵션을 지우거나 변경할 수 있다. 
이럴 경우, entity로 연결한다면, 이전의 주문들이 영향을 받게된다. 
따라서 text로 저장을 한다면, 주문들은 매 순간 유효하다.
```

# 🗒 createOrder.dto.ts의 수정 이유

- 주문을 할 경우 매 순간 음식의 모든 정보를 input해야 하기 때문에 CreateOrderItem을 통하여 받고 싶은 option만을 제공받는다.