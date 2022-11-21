### Page 에서 Slice 근데 다시 Page로.. 
- 프로젝트의 Page 도입기를 설명하기에 앞서 먼저 JPA 환경에서의 페이징 기법들을 소개하겠습니다.
#### Pagable Interface
- 스프링은 `Pagable`을 활용한 `Pagination`을 지원하고 있습니다.
  - `URL`에서 @RequestParam `page=3&size=10&sort=id,DESC`을 통해 편리하게 `Page`에 해당하는 정보를 입력받을 수 있습니다.
  - `Spring Data Jpa Named Query`는 Pagable을 지원하기 때문에 손쉽게 `Pagination`을 구현할 수 있습니다.
- **장점**
  - 스프링에서 공식 지원하는 기능이기에 안정성을 보장하며, Named Query를 통한 빠른 페이징을 구현할 수 있다.
- **단점**
  - offset 기반 페이징이기 때문에 데이터가 많아짐에 따라 쿼리의 속도가 느려진다.
  - 전체 페이지를 계산하기 위해서 count 쿼리의 비용이 소모된다.

#### Slice Interface
- 스프링은 `Slice`를 통한 페이징을 지원한다
- Slice의 특징은 count 쿼리를 사용하지 않아 추가적인 비용이 소모되지 않는다.
- **장점**
  - 추가적인 count 쿼리를 사용하지 않는다.
- **단점**
  - 무한 스크롤을 구현하기 위한 추가적인 코드가 필요하다.
  - 같은 offset 기반이기에 데이터가 많아짐에 따라 쿼리의 속도가 느려진다.


#### 프로젝트에 Page을 사용하는 이유
- 현재 프로젝트에 Pagination은 Cursor 기반 페이징과 Pagable을 커스텀한 Util 클래스를 통해 Pagination을 사용하고 있다.
- Post 기능의 경우 기존 Pagable을 통한 페이징을 사용했다. 하지만, 데이터가 증가함에 따라 응답속도가 현저히 줄어들었고, 부하 테스트 결과 데이터베이스 데드락도 발생하여, 커서기반 페이징으로 전환했다.
 - 하지만 커서기반 페이징은 기본적으로 무한스크롤으로 구현해야한다는 단점이 존재한다.
- 그렇기에 다른 기능들은 일반 Pagable을 통한 페이지네이션을 구현하기로 결정했다.

- 커서 기반 페이징 
``` java 
@Getter
public class CursorRequest {
    public static final Long NONE_KEY = -1L;

    @Nullable
    private Long key;

    private Integer size;

    public CursorRequest(Long key, Integer size) {
        this.key = key;
        this.size = size == null? 20 : size;
    }

    public Boolean hasKey(){
        return key != null;
    }

    public CursorRequest next(final Long key){
        return new CursorRequest(key, size);
    }
}

@Getter
public class PageCursor<T>{
    private CursorRequest nextCursorRequest;
    private List<T> request;

    @Builder
    public PageCursor(CursorRequest nextCursorRequest, List<T> request) {
        this.nextCursorRequest = nextCursorRequest;
        this.request = request;
    }
}
```
- Pagable Custom
``` java
@Getter
public class PageCustom<T> {
    private PageData page;
    private List<T> content;
    public PageCustom(Page<T> page) {
        this.page = PageData.builder()
                .pageNum(page.getNumber() + 1)
                .pageElement(page.getNumberOfElements())
                .totalPages(page.getTotalPages())
                .totalElement(page.getTotalElements())
                .first(page.isFirst())
                .last(page.isLast())
                .build();

        this.content = page.getContent();
    }
}

@Getter
@NoArgsConstructor
public class PageData {
    private int pageNum;      // 현제 페이지 번호
    private int pageElement;  // 현제 페이지의 요소 갯수
    private int totalPages;   // 전체 페이지 수
    private long totalElement; // 전체 요소 갯수
    private boolean first;
    private boolean last;

    @Builder
    public PageData(int pageNum, int pageElement, int totalPages, long totalElement, boolean first, boolean last) {
        this.pageNum = pageNum;
        this.pageElement = pageElement;
        this.totalPages = totalPages;
        this.totalElement = totalElement;
        this.first = first;
        this.last = last;

        validatePage(pageNum, totalPages);
    }
    private void validatePage(int pageNum, long totalPages){
        if (totalPages == 0){
            throw new DonationNotFoundException("해당 정보가 존재하지 않습니다.");
        }

        if(pageNum > totalPages){
            throw new DonationNotFoundException("존재하지 않는 페이지입니다.");
        }
    }
}
``` 