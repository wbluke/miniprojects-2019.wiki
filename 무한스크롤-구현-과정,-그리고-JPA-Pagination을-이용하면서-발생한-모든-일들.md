### 이 문서는 공유하는 목적도 있지만, 개인적으로 개발 과정에서 너무 많은 이슈와 생각거리가 있어서 정리해나가며 개발하기 위한 문서입니다.
천천히 이해해가면서 읽으시면 아마도 많은 도움이 되시지 않을까..

나중에 개인 블로그에 옮겨놓을 겸 해서 작성했습니다.  

---

### 무한 스크롤을 구현하자

로그인하면 나오는 인스타 첫 페이지를 만들면서, 인스타그램이라는 서비스에서 `[1] [2] [3] [4] ...` 와 같이 페이지네이션을 구현한다는 것이 굉장히 어색하고 마음에 들지 않았습니다.  
모든 게시물 불러오는 것도 말이 안되고, 어차피 페이지네이션 할거 무한 스크롤로 게시물을 5개 정도씩 가져오고 싶었습니다.  

머릿속으로 생각한 과정은 다음과 같습니다.  

```markdown
1. 클라이언트에서 scroll event 감지
2. 다음 차례의 게시글 목록을 구성하기 위해 아래와 같은 정보를 담아 ajax 콜
   - lastArticleId : 현재까지 나온 id 중 가장 작은 값 (역순으로 게시글이 나열되기 때문에 가장 아래 있는 글이 가장 오래된 글)
   - size : 가져올 글의 개수

3. 내가 팔로우하고 있는 Member의 List를 먼저 꺼내와서, 그 Member들의 글들을 기준으로 Article을 꺼낼 준비를 한다.
4. 내 글도 포함해야 하므로 List<Member>에 나도 포함시킨다.

5. 클라이언트에서 넘겨준 정보와 List<Member>를 조건으로 PageRequest 객체를 사용하여 repository에서 pagination한다.
   이 때 lastArticleId 보다 id 값이 작은 게시물들을 기준으로 한다.
6. PageRequest 객체는 보통 size와 page값을 필요로하는데, 이 때 page는 `무조건 0번 페이지`를 가져오도록 한다.

7. 서버에서 내려준 json을 파싱하여 Article card template을 구성한 후, 화면에 그려준다.
```

lastArticleId를 사용하는 이유나, 6번의 **무조건 0번 페이지**를 가져오는 것이 이해가 가지 않으실 수 있는데, 다음과 같은 상황을 가정해 보겠습니다.  

10번부터 1번 글까지 DB에 있고, 2개씩 끊어서 가져오려고 합니다.  
아무 문제가 없다면, [10 9], [8 7], ... 의 순서로 잘 가져올 것입니다.  
처음 로딩 시 내가 지정한 조건에 2 size, 0 page 로 [10 9]을 잘 가지고 왔습니다.  
그런데 만약 다음 순간 내가 팔로우하고 있는 어떤 사람이 [8, 7]을 가져오려고 하는 그 시점에 글을 썼다면?  

같은 조건의 JPQL이라면 pagination 조건이 [11 10], [9 8], [7 6] 처럼 하나씩 밀릴 것입니다.  
나는 똑같은 조건에서 2 size, 1 page를 가져오라고 주문했는데, 기대한 [8 7]이 아닌 [9 8]을 가져올 수도 있지 않을까요?  
결과적으로 화면에는 9번 게시글이 중복해서 보여질 수도 있습니다.  

그래서 저는 현재 화면에 보여진 가장 마지막 게시물의 id 값을 이용해 조건을 추가하고, page는 0번 페이지로 고정하는 방식을 사용했습니다.  
(더 좋은 방법이 있을지는 모르겠네요)

---

### 뚝딱뚝딱

내가 follow하고 있는 사람들의 글을 뽑는 것은 뒤로 미루고, 먼저 기본적인 페이지네이션부터 구현합니다.

```java
// ArticleRestController

@GetMapping("/articles")
public List<ArticleResponse> getArticlePages(@RequestParam(value = "lastArticleId") Long lastArticleId
        , @RequestParam(value = "size") int size) {
    return articleService.getArticlePages(lastArticleId, size);
}
```

```java
// ArticleService

public List<ArticleResponse> getArticlePages(Long lastArticleId, int size) {
    PageRequest pageRequest = PageRequest.of(0, size);
    Page<Article> articles = articleRepository.findArticlesByPages(lastArticleId, pageRequest);

    return articles.stream().map(ArticleAssembler::toDto).collect(Collectors.toList());
}
```

Pagable 구현체인 PageRequest의 생성자는 Deprecated 상태라, static factory method인 of로 생성합니다.  

```java
// ArticleRepository

@Query(value = "SELECT a FROM Article a WHERE a.id < :lastArticleId ORDER BY a.id DESC")
Page<Article> findArticlesByPages(@Param("lastArticleId") Long lastArticleId, Pageable pageable);
```

위와 같이 JPQL로 구현하면 원하는 page를 가져올 수 있습니다.  

---

### 아맞다 JPQL을 사용할 때는 연관관계를 고려하지 않는다고 했는데

JPQL을 사용할 때 각별히 주의해야 할 점은 JPQL이 엔티티 간의 연관관계를 전혀 고려하지 않는다는 점입니다.  
N+1 문제가 발생하는 주요 원인 중 하나인데요.  

아무튼 제가 원하는 상황에서는 Article의 Member가 늘 같이 필요하기 때문에 JPQL의 fetch join을 사용하여 한 번에 가져오려고 했습니다.  
그런데 pagination과 fetch join을 같이 사용하려고 하니 여러 가지 이슈들이 발생했습니다.  
그래서 개발하다 말고 실험해 보았습니다.  

**1. fetch join 사용**  

다음과 같이 Article의 Member author를 같이 불러오기 위해 fetch join을 걸어보았습니다.  

```java
@Query(value = "SELECT a FROM Article a JOIN FETCH a.author WHERE a.id < :lastArticleId ORDER BY a.id DESC")
Page<Article> findArticlesByPages(@Param("lastArticleId") Long lastArticleId, Pageable pageable);
```

그랬더니 바로 터지네요.  

```console
java.lang.IllegalArgumentException: Count query validation failed for method public abstract {메소드이름}
```

알아보니 pagination에서는 내부적으로 count query를 사용하는데(개수를 세야 하니까?), fetch join 쿼리로 바꾸는 순간 **야! 여기서는 count query가 뭐냐!** 하고 예외를 던진 것 같았습니다.  

그래서 count query를 명시적으로 지정해 주었더니 잘 가지고 옵니다.  

```java
@Query(value = "SELECT a FROM Article a JOIN FETCH a.author WHERE a.id < :lastArticleId ORDER BY a.id DESC",
        countQuery = "SELECT count(a) FROM Article a JOIN a.author WHERE a.id < :lastArticleId")
Page<Article> findArticlesByPages(@Param("lastArticleId") Long lastArticleId, Pageable pageable);
```

**2. limit의 유무**

검색 도중 cheese10yun님의 다음과 같은 글을 보았습니다.  
[JPA Fetch Join 적용시 limit 동작하지 않는 이슈 - cheese10yun](https://cheese10yun.github.io/jpa-fetch-paging/)  

결론부터 보자면
```markdown
1. @OneToMany 관계에서
2. pagination을 하면서
3. fetch join을 사용하면

성능에 큰 문제가 생긴다.  
```
는 것입니다.  

다시 보니 제가 위에서 다루었던 쿼리는 @ManyToOne 관계(Article -> Member)였고, 쿼리 로그도 보니 다음과 같이 마지막 order by 부분에 limit 도 잘 걸려 있었습니다.  

```console
Hibernate: 
    select
        article0_.id as id1_0_0_,
        member1_.id as id1_4_1_,
        article0_.created_date as created_2_0_0_,
        article0_.last_modified_date as last_mod3_0_0_,
        article0_.author as author6_0_0_,
        article0_.contents as contents4_0_0_,
        article0_.image_url as image_ur5_0_0_,
        member1_.created_date as created_2_4_1_,
        member1_.last_modified_date as last_mod3_4_1_,
        member1_.email as email4_4_1_,
        member1_.name as name5_4_1_,
        member1_.nick_name as nick_nam6_4_1_,
        member1_.password as password7_4_1_,
        member1_.profile_image_url as profile_8_4_1_ 
    from
        article article0_ 
    inner join
        member member1_ 
            on article0_.author=member1_.id 
    where
        article0_.id<? 
    order by
        article0_.id DESC limit ?
```

Article에는 @OneToMany 관계인 List<Comment>도 있어서, 안그래도 fetch join 걸어서 가져오려고 했는데 본 김에 실험해 보았습니다.  

쿼리는 다음과 같이 날렸습니다.  

```java
@Query(value = "SELECT a FROM Article a JOIN FETCH a.comments WHERE a.id < :lastArticleId ORDER BY a.id DESC",
        countQuery = "SELECT count(a) FROM Article a JOIN a.comments WHERE a.id < :lastArticleId")
Page<Article> findArticlesByPages(@Param("lastArticleId") Long lastArticleId, Pageable pageable);
```

그랬더니 다음과 같은 경고가 뜨면서  

```console
08:59:15.368 [WARN ] [http-nio-8080-exec-7] [o.h.h.i.ast.QueryTranslatorImpl]
- HHH000104: firstResult/maxResults specified with collection fetch; applying in memory!
```

limit 조건이 걸리지 않은 쿼리가 날아간 것을 볼 수 있었고,

```console
Hibernate: 
    select
        article0_.id as id1_0_0_,
        comments1_.id as id1_1_1_,
        article0_.created_date as created_2_0_0_,
        article0_.last_modified_date as last_mod3_0_0_,
        article0_.author as author6_0_0_,
        article0_.contents as contents4_0_0_,
        article0_.image_url as image_ur5_0_0_,
        comments1_.created_date as created_2_1_1_,
        comments1_.last_modified_date as last_mod3_1_1_,
        comments1_.article_id as article_5_1_1_,
        comments1_.commenter_id as commente6_1_1_,
        comments1_.contents as contents4_1_1_,
        comments1_.article_id as article_5_1_0__,
        comments1_.id as id1_1_0__ 
    from
        article article0_ 
    inner join
        comment comments1_ 
            on article0_.id=comments1_.article_id 
    where
        article0_.id<? 
    order by
        article0_.id DESC
```

결과도 올바르게 가져오지 못했습니다.  
(제가 원하는 결과는 [5 4], [3 2] 이런 식이었는데, [1], [1] 이렇게 개수도 맞지 않고 id도 올바르지 않은 결과를 가져왔습니다.)  

cheese10yun님의 글에 따르면 `Article 테이블을 FULL Scan 진행해서 애플리케이션 단에서 pagination size 만큼 limit을 조정`하기 때문인 듯 한데, 그건 그렇다 쳐도 왜 결과값을 제대로 가져오지 못했는지 까지는 알 수 없었습니다.  

블로그 글의 결론은 N+1 문제가 발생하더라도 Full Scan을 막는 것이 낫다는 결론이네요.  

아무튼 그래서 @ManyToOne 관계인 Member만 fetch join으로 가져오기로 하고 다른 @OneToMany 관계는 따로 가져오기로 결정했습니다.  

---

### Follow 중인 사람들의 게시물 가져오기

이제 해당 JPQL에 팔로우하는 Member들의 게시물을 가져오라고 조건을 추가해 줍니다.  

```java
// ArticleService

public List<ArticleResponse> getArticlePages(Long lastArticleId, int size, Long memberId) {
    // 로그인 Member가 follow 중인 List<Member>
    List<Member> followers = findFollowersByMemberId(memberId);

    // List<Member>에 현재 로그인 Member 추가 (내 글도 피드에 보여주어야 하므로) 
    addLoginMemberTo(followers, memberId);

    PageRequest pageRequest = PageRequest.of(0, size);
    Page<Article> articles = articleRepository.findArticlesByPages(lastArticleId, followers, pageRequest);

    return articles.stream().map(ArticleAssembler::toDto).collect(Collectors.toList());
}

private List<Member> findFollowersByMemberId(Long memberId) {
    List<Long> followingsIds = followService.findFollowingsIds(memberId);
    return memberService.findByIds(followingsIds);
}

private void addLoginMemberTo(List<Member> followers, Long memberId) {
    followers.add(memberService.findById(memberId));
}
```

피드에는 나의 게시물도 포함해서 나와야하므로, follower list에 나 자신(login한 Member)도 추가해줍니다.  

```java
@Query(value = "SELECT a FROM Article a JOIN FETCH a.author WHERE a.id < :lastArticleId AND a.author IN :members ORDER BY a.id DESC",
        countQuery = "SELECT count(a) FROM Article a JOIN a.author WHERE a.id < :lastArticleId AND a.author IN :members")
Page<Article> findArticlesByPages(@Param("lastArticleId") Long lastArticleId, @Param("members") List<Member> members, Pageable pageable);
```

`IN` 키워드를 써서 author가 members에 포함되는 게시글들만 가져오도록 합니다.  

이렇게 JPA 페이지네이션을 활용하여 팔로우한 사람들의 글을 무한 스크롤로 구현해 보았습니다. :)  