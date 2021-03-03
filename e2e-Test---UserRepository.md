# e2e-Test / UserRepository

> 기본적으로 전체 application을 load해서 resolver를 테스트한다.

## 주요 코드

```tsx
afterAll(async () => {
  await getConnection().dropDatabase();
  //Test시작 시 데이터에비스를 migrate하고 종료시 drop한다. 
  app.close(); 
  //jest를 실행시킨후 app이 종료되도록한다.
});
```

```tsx
jest.mock("got", () => {
  return{
  post: jest.fn()

}

})
//실제로 메일을 보낼 것이 아니기 때문에 mocking을 한다.
```

## 테스트 결과
<img src="https://user-images.githubusercontent.com/70435257/109777424-0991bb80-7c47-11eb-90af-d8f9610c0df8.png"  width="500" height="500">
