### 좋아요 기능 이슈
* **문제 상황**
  * **의도했던 기능** : 사용자가 하트 아이콘을 클릭하면 supabase의 PostLike 테이블에 데이터가 insert 또는 delete되고, 하트 아이콘이 on 또는 off 상태로 시각적으로 변경되고, 하트 아이콘 옆에 표시된 해당 Post의 총 좋아요 수가 +1 또는 -1로 바로 반영됨 
  * **발생한 현상(트러블)** : 평소에는 의도했던 대로 기능이 잘 동작하지만, **페이지를 새로고침**한 후 하트 아이콘을 클릭하면 총 좋아요 수가 바로 반영되지 않는 현상이 발생함

<br/>

* **트러블 원인 추론**
  * 페이지 새로고침 후 발생하는 문제라는 점을 고려했을 때,
    * 클라이언트에서 캐시된 데이터와 서버의 실제 상태 간 불일치가 원인이라고 판단함
    * 하트 아이콘 클릭 시 클라이언트의 캐시만 변경되고 서버 데이터를 다시 가져오지 않아 발생한 것으로 보임

<br/>

* **해결 방법**
  * onSuccess 부분에 refetch()를 추가하여 서버에서 최신 데이터를 다시 가져오도록 수정함
  * 이로 인해 페이지 새로고침 후에도 총 좋아요 수가 즉각적으로 업데이트되면서 의도했던 기능이 정상적으로 작동하게 됨

```js
const fetchPostLikeData = async (postId) => {
  const { data, error } = await supabase
    .from("PostLike")
    .select("*", { count: "exact" })
    .eq("postid", postId);

  if (error) throw new Error(error.message);
  return data;
};

...

  const { data: postLike = [], isLoading: isLikeLoading, refetch, } = useQuery({
    queryKey: ["postLike", postId],
    queryFn: () => fetchPostLikeData(postId),
    staleTime: 0,
    refetchOnWindowFocus: true,
    initialData: [],
    onError: (error) => console.log(error.message),
  });

...

  const likeMutation = useMutation({
    mutationFn: async ({ newLike, liked }) => {
      const { data, error } = liked
        ? await supabase
            .from("PostLike")
            .delete()
            .eq("postid", postId)
            .eq("userid", newLike.userid)
        : await supabase.from("PostLike").insert([newLike]);

      if (error) {
        console.error("Error on mutation:", error.message);
        throw new Error(error.message);
      }

      return data;
    },
    onMutate: async ({ newLike, liked }) => {
      await queryClient.cancelQueries(["postLike", postId]);

      const previousLike = queryClient.getQueryData(["postLike", postId]);

      if (liked) {
        queryClient.setQueryData(["postLike", postId], (old) => {
          if (!old) return [];
          return old.filter((like) => like.userid !== newLike.userid);
        });
      } else {
        const currentDate = new Date();
        currentDate.setHours(currentDate.getHours() + 9);
        queryClient.setQueryData(["postLike", postId], (old) => {
          if (!old) return [{ ...newLike, createdat: currentDate }];
          return [...old, { ...newLike, createdat: currentDate }];
        });
      }

      return { previousLike };
    },
    onError: (err, { newLike }, context) => {
      queryClient.setQueryData(["postLike", postId], context.previousLike);
    },
    onSuccess: (data) => {
      refetch();
    },
    onSettled: async () => {
      await queryClient.invalidateQueries(["postLike", postId]);
    },
  });
```