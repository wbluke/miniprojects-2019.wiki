### 이 문서는 공유하는 목적도 있지만, 개인적으로 개발 과정에서 너무 많은 이슈와 생각거리가 있어서 정리해나가며 개발하기 위한 문서입니다.
천천히 이해해가면서 읽으시면 아마도 많은 도움이 되시지 않을까..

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

lastArticleId를 사용하는 이유나, 4번의 **무조건 0번 페이지**를 가져오는 것이 이해가 가지 않으실 수 있는데, 다음과 같은 상황을 가정해 보겠습니다.  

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

... 계속 쓰는 중