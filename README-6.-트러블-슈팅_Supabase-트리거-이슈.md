## Supabase 트리거 기능
* 문제 상황 : 
  *  기존에 사용했던 트리거 기능이 제 성능대로 동작하지 않는 것을 어떻게 해결해야 하는가
* 문제 추론 : 
  * 기존 Supabase에 삽입했던 트리거가 현재 코드와 맞물리지 않아 발생함
* 해결 방법 : 
  * 트리거를 수정하고 트리거의 전체 케이스를 일관성있게 처리하여 특이사항이 발생하지 않도록 처리

```
DECLARE
  sender_id UUID; -- UUID 타입으로 선언 (userid가 UUID인 경우)
BEGIN
  -- NEW.new_senderid를 sender_id에 저장
  sender_id := NEW.new_senderid;

  -- 새로운 메시지를 받은 사용자에게 알림 추가
  INSERT INTO public."Notification"(content, userid, createdat, isread)
  VALUES (
    'You have received a new message from ' || sender_id,
    NEW.new_receiverid,
    now(),
    false
  );

  RETURN NEW;
END;
```
```
 // 실시간 알림 구독 및 데이터 처리
  useEffect(() => {
    if (!userId || !notificationsData || !userMap || !communityMap) return;

    const channel = supabase
      .channel("notification_channel")
      .on(
        "postgres_changes",
        { event: "INSERT", schema: "public", table: "Notification" },
        () => queryClient.invalidateQueries(["notifications", userId])
      )
      .subscribe();

    const grouped = notificationsData.reduce((acc, notification) => {
      const notificationDate = new Date(notification.createdat);
      const correctedDate = new Date(notificationDate.getTime() + 9 * 60 * 60 * 1000); // UTC +9 보정
      const today = new Date();
      const correctedToday = new Date(today.getTime() + 9 * 60 * 60 * 1000);

      let dateLabel = correctedDate.toLocaleDateString();

      if (correctedDate.toDateString() === correctedToday.toDateString()) {
        dateLabel = "오늘";
      } else if (
        correctedDate.toDateString() ===
        new Date(correctedToday.setDate(correctedToday.getDate() - 1)).toDateString()
      ) {
        dateLabel = "어제";
      } else if (correctedDate > new Date(correctedToday.setDate(correctedToday.getDate() - 7))) {
        dateLabel = "이번 주";
      }

      let content = notification.content;
      let image = noprofile;

      if (notification.content.startsWith("You have received a new message from")) {
        const senderId = notification.content.split("from ")[1]?.trim();
        const sender = userMap?.[senderId];
        content = `${sender?.nickname || "알 수 없는 유저"}님이 메시지를 보냈습니다.`;
        image = sender?.profileimage || noprofile;
      } else if (notification.content.startsWith("A new post was created in the community")) {
        const parts = notification.content.split("community ")[1]?.split(" by ");
        const communityId = parseInt(parts?.[0], 10);
        const postAuthorId = parts?.[1]?.trim();
        const communityName = communityMap?.[communityId] || "알 수 없는 커뮤니티";
        const author = userMap?.[postAuthorId];
        content = author
          ? `${author.nickname}님이 ${communityName} 커뮤니티에 새 글을 작성하였습니다.`
          : `알 수 없는 유저님이 ${communityName} 커뮤니티에 새 글을 작성하였습니다.`;
        image = author?.profileimage || noprofile;
      } else if (notification.content.startsWith("Your post was liked by")) {
        const likerId = notification.content.split("by ")[1]?.trim();
        const liker = userMap?.[likerId];
        content = liker
          ? `${liker.nickname}님이 회원님의 게시물을 좋아합니다.`
          : "알 수 없는 유저님이 회원님의 게시물을 좋아합니다.";
        image = liker?.profileimage || noprofile;
      } else if (notification.content.startsWith("Your post received a new comment from")) {
        const commenterId = notification.content.split("from ")[1]?.trim();
        const commenter = userMap?.[commenterId];
        content = commenter
          ? `${commenter.nickname}님이 댓글을 남겼습니다.`
          : "알 수 없는 유저님이 댓글을 남겼습니다.";
        image = commenter?.profileimage || noprofile;
      }

      if (!acc[dateLabel]) {
        acc[dateLabel] = [];
      }
      acc[dateLabel].push({
        content,
        createdat: correctedDate.toISOString(),
        image,
      });

      return acc;
    }, {});
```