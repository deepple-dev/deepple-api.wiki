## 목적
API의 Query Parameter, Request Body, Response Body에 사용하는 Enum의 allowableValues를 Swagger UI에 노출하여
1. FE와 효율적인 소통을 하고
2. 오타 혹은 유지보수 누락으로 인한 문서와 Enum의 allowableValues 값의 차이가 발생하는 것을 방지할 수 있습니다.

## Enum

1. `io.swagger.v3.oas.annotations.media.Schema` 어노테이션을 사용
2. `description, example, type` 정의

```java
// 예시
@Schema(
    description = "인터뷰 질문 카테고리",
    example = "PERSONAL",
    type = "string"
)
public enum InterviewCategory {
    PERSONAL("나"),
    SOCIAL("관계"),
    ROMANTIC("연애");

    private String description;

    InterviewCategory(String description) {
        this.description = description;
    }
}
```

## Request Body

1. `Request record`에서 enum을 string으로 받는 경우
2. `io.swagger.v3.oas.annotations.media.Schema` 어노테이션을 사용
3.  `implementation`으로 enum class 정의

```java
// 예시
public record InterviewQuestionSaveRequest(
    @Schema(implementation = InterviewCategory.class)
    @NotBlank(message = "인터뷰 질문 카테고리는 필수입니다.")
    String category
) {
}
```

<img width="488" alt="스크린샷 2025-05-21 오후 5 31 35" src="https://github.com/user-attachments/assets/95c6024f-904e-4f33-8326-e664aacd9604" />

## Response Body

1. `Response record`에서 enum을 string으로 사용하는 경우
2. `io.swagger.v3.oas.annotations.media.Schema` 어노테이션을 사용
3.  `implementation`으로 enum class 정의

```java
// 예시
public record InterviewQuestionView(
    @Schema(implementation = InterviewCategory.class)
    String category
) {
    @QueryProjection
    public InterviewQuestionView {
    }
}
```

<img width="730" alt="스크린샷 2025-05-21 오후 5 35 40" src="https://github.com/user-attachments/assets/14cd0547-29dc-44a2-abbc-a233a58f8730" />

## Query Parameter

1. `SearchCondition record`에서 enum을 string으로 사용하는 경우
2. `io.swagger.v3.oas.annotations.media.Schema` 어노테이션을 사용
3.  `implementation`으로 enum class 정의
4. 컨트롤러에서 `SearchCondition record`에 `org.springframework.web.bind.annotation.ModelAttribute` 어노테이션 적용
5. `SearchCondition record` 변수명은 `SearchCondition record` 클래스명과 동일하게 사용 (Swagger UI 하단의 Schemas에서 찾기 위함)

```java
## 예시

## InterviewQuestionSearchCondition.java

public record InterviewQuestionSearchCondition(
    @Schema(implementation = InterviewCategory.class)
    @NotBlank(message = "인터뷰 카테고리를 입력해주세요.")
    String category
) {
}

## InterviewQuestionController.java

    @GetMapping
    public ResponseEntity<BaseResponse<List<InterviewQuestionView>>> getQuestionAllByCategory(
        @ModelAttribute InterviewQuestionSearchCondition interviewQuestionSearchCondition,
        @AuthPrincipal AuthContext authContext
    ) {
        List<InterviewQuestionView> views = interviewQuestionQueryRepository.findAllQuestionByCategoryWithMemberId(
            interviewQuestionSearchCondition, authContext.getId());
        return ResponseEntity.ok(BaseResponse.of(StatusType.OK, views));
    }
```
1. Parameters -> Name 에서 Schemas 이름을 찾고
2. Schemas 에서 동일한 이름의 Schemas 찾아서 enum 확인

<img width="556" alt="스크린샷 2025-05-21 오후 5 44 21" src="https://github.com/user-attachments/assets/79b9e463-3f60-4c86-adc8-23f17ae5d266" />

<img width="477" alt="스크린샷 2025-05-21 오후 5 44 56" src="https://github.com/user-attachments/assets/63e75e1b-f878-409a-9468-1c46eb40055b" />

## Controller

1. `Controller` 상단에 `io.swagger.v3.oas.annotations.tags.Tag` 어노테이션 추가
2. Tag의 name으로 `Figma에서 사용되는 용어`를 사용하여 Controller 설명 작성
3. `Controller method` 상단에 `io.swagger.v3.oas.annotations.Operation` 어노테이션 추가
4. Operation의 summary으로 `Figma에서 사용되는 용어`를 사용하여 Controller 설명 작성

```java
## 예시

@Tag(name = "어드민 인터뷰 질문 관리 API")
@RestController
@RequiredArgsConstructor
@RequestMapping("/admin/interview/question")
public class AdminInterviewQuestionController {
    private final InterviewQuestionService interviewQuestionService;
    private final AdminInterviewQuestionQueryRepository adminInterviewQuestionQueryRepository;

    @Operation(summary = "어드민 인터뷰 질문 생성 API")
    @PostMapping
    public ResponseEntity<BaseResponse<Void>> createQuestion(
        @Valid @RequestBody InterviewQuestionSaveRequest request
    ) {
        interviewQuestionService.createQuestion(request);
        return ResponseEntity.ok(BaseResponse.from(StatusType.OK));
    }

    @Operation(summary = "어드민 인터뷰 질문 수정 API")
    @PatchMapping("/{id}")
    public ResponseEntity<BaseResponse<Void>> updateQuestion(
        @PathVariable Long id,
        @Valid @RequestBody InterviewQuestionSaveRequest request
    ) {
        interviewQuestionService.updateQuestion(id, request);
        return ResponseEntity.ok(BaseResponse.from(StatusType.OK));
    }

    @Operation(summary = "어드민 인터뷰 목록 조회 API")
    @GetMapping
    public ResponseEntity<BaseResponse<Page<AdminInterviewQuestionView>>> getQuestionPage(
        @PageableDefault(size = 100) Pageable pageable
    ) {
        Page<AdminInterviewQuestionView> views = adminInterviewQuestionQueryRepository.findAdminInterviewQuestionPage(
            pageable);
        return ResponseEntity.ok(BaseResponse.of(StatusType.OK, views));
    }

    @Operation(summary = "어드민 인터뷰 상세 조회 API")
    @GetMapping("/{id}")
    public ResponseEntity<BaseResponse<AdminInterviewQuestionView>> getQuestionById(
        @PathVariable Long id
    ) {
        AdminInterviewQuestionView view = adminInterviewQuestionQueryRepository.findAdminInterviewQuestionById(id)
            .orElseThrow(InterviewQuestionNotFoundException::new);
        return ResponseEntity.ok(BaseResponse.of(StatusType.OK, view));
    }
}
```

<img width="576" alt="스크린샷 2025-05-21 오후 10 47 13" src="https://github.com/user-attachments/assets/01bdb11d-0d97-4dd2-b535-ff41a465f4e2" />
