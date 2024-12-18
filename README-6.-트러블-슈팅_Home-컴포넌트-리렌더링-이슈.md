### `Home` 컴포넌트 리렌더링 이슈
* **문제 상황** : 
  * **의도했던 기능** : `Home` 컴포넌트와 그 안의 자식 컴포넌트들이 상태나 데이터 변경이 있을 때만 렌더링되도록 하고, 불필요한 렌더링을 최소화하여 성능을 최적화하고자 함.
  * **발생한 현상(트러블)** : `Home` 컴포넌트의 상태 변화로 인해 자식 컴포넌트들이 불필요하게 리렌더링되는 이슈가 발생함. 

<br/>

* **트러블 원인 추론**
  * 상태 변화에 따라 자식 컴포넌트가 불필요하게 렌더링됨.
  * React 컴포넌트가 상태(State)나 `props`가 변경될 때마다 리렌더링되기 때문에 불필요한 렌더링이 발생했다. 특히 `Home` 컴포넌트 내부의 자식 컴포넌트들(예: `HotCommunity`, `PopularPost`)이 부모 컴포넌트의 상태 업데이트에 따라 불필요하게 리렌더링된 것으로 보임.

<br/>

* **해결 방법**
  * `React.memo`를 활용해 자식 컴포넌트 최적화
`PopularPost`와 `HotCommunity` 컴포넌트를 `React.memo`로 감싸서 불필요한 리렌더링을 방지함.
`React.memo`는 `props`가 변경되지 않는 한 컴포넌트를 리렌더링하지 않도록 도와주며, 이는 성능 최적화에 중요한 역할을 함.
   * **`React.memo` 적용 이유** : `React.memo`는 `props`가 변경되지 않는 한 컴포넌트의 리렌더링을 방지해 렌더링 성능을 개선함.`PopularPost`와 `HotCommunity`는 부모 컴포넌트에서 상태(State)가 변경될 때 불필요하게 리렌더링되었으므로 이를 최적화하기 위해 `React.memo`를 적용함.

```js
CODE)
// PopularPost 컴포넌트 최적화
const PopularPost = React.memo(
  ({ small, postData, comment = [], communityName, onClick }) => {
    const { userData } = useDataContext();
    const queryClient = useQueryClient();
    const [liked, setLiked] = useState(false);
    const [bookmarked, setBookmarked] = useState(false);

    // 컴포넌트 내용...
  }
);

// HotCommunity 컴포넌트 최적화
const HotCommunity = React.memo(
  ({ small, community, communityData, onClick }) => {
    // 컴포넌트 내용...
  }
);
```

