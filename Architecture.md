```
src
├── main
│   ├── java
│   │   └── org
│   │       └── example
│   │           └── bookstoreapp
│   │               ├── BookstoreAppApplication.java
│   │               ├── common
│   │               │   ├── SoftDelete.java
│   │               │   ├── config
│   │               │   │   ├── JpaAuditingConfig.java
│   │               │   │   └── QuerydslConfig.java
│   │               │   ├── entity
│   │               │   │   └── BaseEntity.java
│   │               │   ├── exception
│   │               │   │   ├── BusinessException.java
│   │               │   │   ├── ErrorCode.java
│   │               │   │   └── GlobalExceptionHandler.java
│   │               │   ├── response
│   │               │   │   ├── ApiResponse.java
│   │               │   │   └── PageResponse.java
│   │               │   └── security
│   │               │       ├── CustomAccessDeniedHandler.java
│   │               │       ├── JwtAuthenticationFilter.java
│   │               │       ├── JwtAuthenticationToken.java
│   │               │       ├── JwtUtil.java
│   │               │       └── SecurityConfig.java
│   │               └── domain
│   │                   ├── auth
│   │                   │   ├── config
│   │                   │   │   └── DataInitializer.java
│   │                   │   ├── controller
│   │                   │   │   └── AuthController.java
│   │                   │   ├── dto
│   │                   │   │   ├── AuthUser.java
│   │                   │   │   └── request
│   │                   │   │       ├── SigninRequest.java
│   │                   │   │       └── SignupRequest.java
│   │                   │   ├── exception
│   │                   │   │   └── AuthErrorCode.java
│   │                   │   └── service
│   │                   │       └── AuthService.java
│   │                   ├── book
│   │                   │   ├── controller
│   │                   │   │   └── BookController.java
│   │                   │   ├── dto
│   │                   │   │   ├── BookCreateRequest.java
│   │                   │   │   ├── BookResponse.java
│   │                   │   │   ├── BookSingleResponse.java
│   │                   │   │   └── BookUpdateRequest.java
│   │                   │   ├── entity
│   │                   │   │   ├── Book.java
│   │                   │   │   └── BookCategory.java
│   │                   │   ├── exception
│   │                   │   │   ├── BookErrorCode.java
│   │                   │   │   └── InvalidBookException.java
│   │                   │   ├── repository
│   │                   │   │   ├── BookRepository.java
│   │                   │   │   ├── BookRepositoryImpl.java
│   │                   │   │   ├── BookSpecs.java
│   │                   │   │   └── CustomBookRepository.java
│   │                   │   └── service
│   │                   │       └── BookService.java
│   │                   ├── bookcontributor
│   │                   │   ├── BookContributorRepository.java
│   │                   │   ├── dto
│   │                   │   │   ├── BookContributorRequest.java
│   │                   │   │   └── BookContributorResponse.java
│   │                   │   └── entity
│   │                   │       └── BookContributor.java
│   │                   ├── contributor
│   │                   │   ├── controller
│   │                   │   │   └── ContributorController.java
│   │                   │   ├── dto
│   │                   │   │   ├── ContributorCreateRequest.java
│   │                   │   │   ├── ContributorResponse.java
│   │                   │   │   └── SearchContributorResponse.java
│   │                   │   ├── entity
│   │                   │   │   ├── Contributor.java
│   │                   │   │   └── ContributorRole.java
│   │                   │   ├── repository
│   │                   │   │   └── ContributorRepository.java
│   │                   │   └── service
│   │                   │       └── ContributorService.java
│   │                   ├── library
│   │                   │   ├── controller
│   │                   │   │   └── LibraryController.java
│   │                   │   ├── dto
│   │                   │   │   ├── request
│   │                   │   │   │   └── AddBookRequest.java
│   │                   │   │   └── response
│   │                   │   │       ├── LibraryBookResponse.java
│   │                   │   │       └── LibraryBookSimpleResponse.java
│   │                   │   ├── entity
│   │                   │   │   ├── Library.java
│   │                   │   │   └── LibraryBook.java
│   │                   │   ├── exception
│   │                   │   │   └── LibraryErrorCode.java
│   │                   │   ├── repository
│   │                   │   │   ├── LibraryBookRepository.java
│   │                   │   │   └── LibraryRepository.java
│   │                   │   └── service
│   │                   │       └── LibraryService.java
│   │                   ├── review
│   │                   │   ├── controller
│   │                   │   │   └── ReviewController.java
│   │                   │   ├── dto
│   │                   │   │   ├── request
│   │                   │   │   │   └── ReviewRequest.java
│   │                   │   │   └── response
│   │                   │   │       └── ReviewResponse.java
│   │                   │   ├── entity
│   │                   │   │   └── Review.java
│   │                   │   ├── exception
│   │                   │   │   └── ReviewErrorCode.java
│   │                   │   ├── repository
│   │                   │   │   ├── CustomReviewRepository.java
│   │                   │   │   ├── ReviewRepository.java
│   │                   │   │   └── ReviewRepositoryImpl.java
│   │                   │   └── service
│   │                   │       └── ReviewService.java
│   │                   ├── searchHistory
│   │                   │   ├── controller
│   │                   │   │   ├── SearchHistoryController1.java
│   │                   │   │   └── SearchHistoryController2.java
│   │                   │   ├── dto
│   │                   │   │   └── response
│   │                   │   │       ├── MySearchHistoryResponse.java
│   │                   │   │       └── SearchResponse.java
│   │                   │   ├── entity
│   │                   │   │   └── SearchHistory.java
│   │                   │   ├── exception
│   │                   │   │   └── enums
│   │                   │   │       └── SearchErrorCode.java
│   │                   │   ├── repository
│   │                   │   │   └── SearchHistoryRepository.java
│   │                   │   └── service
│   │                   │       └── SearchHistoryService.java
│   │                   └── user
│   │                       ├── controller
│   │                       │   ├── UserAdminController.java
│   │                       │   └── UserController.java
│   │                       ├── dto
│   │                       │   ├── request
│   │                       │   │   ├── UserChangeNameAndPasswordRequest.java
│   │                       │   │   └── UserRoleChangeRequest.java
│   │                       │   └── response
│   │                       │       └── UserResponse.java
│   │                       ├── entity
│   │                       │   └── User.java
│   │                       ├── enums
│   │                       │   └── UserRole.java
│   │                       ├── repository
│   │                       │   └── UserRepository.java
│   │                       └── service
│   │                           ├── UserAdminService.java
│   │                           └── UserService.java
│   └── resources
│       └── application.yml
└── test
    ├── java
    │   └── org
    │       └── example
    │           └── bookstoreapp
    │               ├── BookstoreAppApplicationTests.java
    │               ├── config
    │               │   ├── TestSecurityConfig.java
    │               │   ├── WithMockAuthUser.java
    │               │   └── WithMockUserSecurityContextFactory.java
    │               ├── domain
    │               │   ├── auth
    │               │   │   └── AuthServiceTest.java
    │               │   ├── review
    │               │   │   └── ReviewServiceTest.java
    │               │   └── user
    │               │       ├── UserAdminServiceTest.java
    │               │       └── UserServiceTest.java
    │               └── security
    │                   ├── AuthIntegrationTest.java
    │                   └── JwtUtilTest.java
    └── resources
        └── application-test.yml
```