# Redux
- 정보를 캐싱해서 서비스의 어디에서도 편안하게 read/write를 할 수 있게 한다.
- 글로벌하게 사용가능하도록 state를 저장해서, 페이지에서 다른 페이지로 갈 때에, 복잡하게 계속 props로 넘기지 않도록 한다.

store를 하나 만들고, 그곳에 state를 모아둔 후, state가 필요한 컴포넌트에 store를 연결해서 read/write를 하게 만드는 전략을 사용한다.

![](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F98d4b86c-638f-4eea-94d2-ae9ff74a6ea9%2FScreen_Shot_2021-03-31_at_3.22.55_PM.png?table=block&id=a9c8fa12-97a5-4572-950f-4170ffe2cc24&spaceId=7a778b56-ea28-42b3-8e99-1b230a60ea73&width=1920&userId=&cache=v2)

### Redux의 흐름
1. 컴포넌트에서 먼저 action을 dispatch 한다.
2. action은 reducer를 호출한다.
3. reducer는 조건에 맞춰 state를 업데이트 해준다.
4. state가 바뀌면 해당 state를 get하고 있는 컴포넌트들이 조건에 맞춰 리렌더링 된다.

![](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F8cc5a6e8-f6f9-4d07-90d2-23def2bdce22%2FScreen_Shot_2021-03-31_at_3.31.13_PM.png?table=block&id=8c2be2e7-29fd-408d-adaf-755752e79a3b&spaceId=7a778b56-ea28-42b3-8e99-1b230a60ea73&width=2250&userId=&cache=v2)

정리하자면, 중앙에 state를 저장하는 박스(store)를 하나 만들고, 우리가 login을 할 때에 서버 콜백에서 주는 유저 정보로 중앙에 있는 user state값을 업데이트 해주면, 다른 컴포넌트에서 read/write를 하게 하면 된다.

- 중앙에 state를 저장하는 박스(store) => Redux store에 state들이 있다.
- state를 사용하는 컴포넌트들이 있다. => 컴포넌트가 store에 있는 state에 연결이 되어 있다.
- 어떠한 일이 일어나는 경우 state를 수정할 것이다. => Action을 dispatch해서 Reducer를 통하여 Redux Store를 업데이트 한다.
- 변경된 스테이트를 사용하는 컴포넌트는 리렌더링된다.

....

