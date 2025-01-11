## 1. recompile 노하우 :

spring-devtools 의존성 추가 → 상단메뉴의 build → recomplie’’ 클릭 → 해당 파일만 리컴파일 함

## 2. Test 관련

* Test 실행시 `Transactional`내에서 이루어 져야 함
   * spring annotation사용이 좋음(라이브러리 2개임, javax도 있음)
   * test에 있는 transactional은 실행 후 롤백 진행.

* test 작성 단축키 : crtl + shift + t 


## 3. live template
### 1. Live Template 등록하기
**(1) IntelliJ 설정 열기**
* File > Settings(Windows/Linux) 또는 IntelliJ IDEA > Preferences(macOS)를 클릭합니다.
* 설정 창에서 Editor > Live Templates로 이동합니다.
**(2) 새로운 Template Group 만들기 (선택 사항)**
* Live Template 설정 창에서 + 버튼 > Template Group을 선택합니다.
* 새 그룹 이름을 입력합니다 (예: user).
**(3) 새로운 Template 추가**
* + 버튼 > Live Template을 선택합니다.
* 생성된 템플릿 이름 옆에 텍스트 필드가 나타나면, 사용할 단축어를 입력합니다.
* Template text 영역에 코드 스니펫을 입력합니다.
```java
Log.d("$TAG$", "$MESSAGE$");
```
변수 부분은 $로 감싸서 입력합니다. 위 예제에서는 $TAG$와 $MESSAGE$가 변수입니다.
 **(4) 변수 설정**
* Edit Variables 버튼을 클릭합니다.
* 각 변수에 대해 기본값을 설정하거나 입력 프롬프트를 지정합니다.
 **(5) 템플릿 사용 범위 설정**
* _**Applicable context에서 템플릿이 활성화될 파일 유형을 선택합니다.**_ <br>
예: Java 또는 Kotlin.
### 2. 등록한 Live Template 사용하기
 **(1) 템플릿 호출**
* 텍스트 편집기에 등록한 단축어를 입력합니다.
* 단축어를 입력한 후 Tab 키를 누르면 템플릿이 확장됩니다.

## 4. 엔티티 메서드
핵심 비즈니스 로직의 메서드는 엔티티 안에 있는 것이 객체지향적

```java
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "dtype")
@Getter
@Setter
public abstract class Item {
    @Id
    @GeneratedValue
    @Column(name = "item_id")
    private Long id;

    private String name;

    private int price;

    private int stockQuantity;

    @ManyToMany(mappedBy = "items")
    private List<Category> categories;

    //==비즈니스 로직==//

    /**
     * stock 증가
     *
     * @param quantity
     */
    public void addStockQuantity(int quantity) {
        this.stockQuantity += quantity;
    }

    /**
     * stock 감소
     *
     * @param quantity
     */
    public void removeStockQuantity(int quantity) {
        int restStock = this.stockQuantity -= quantity;
        if (restStock < 0) {
            throw new NoEnoughStockException("need more stock");

        }

        this.stockQuantity = restStock;
    }
}

```


## 5. Intellij short cut
* 메서드화 : ctrl + alt + m
* 하드코딩 매개변수화 : ctrl+ alt + p
* test 코드에서 기존 클래스 이동 : ctrl+ shift + t
* 변수화 : ctrl + alt + v
