## Resilience 목적

외부 시스템의 장애가 내부 시스템으로 전파되는 것을 방지하기 위함입니다.

***

## Resilience Config 정의 예시

```java
@Configuration
public class AppStoreQueryResilienceConfig implements ResiliencePolicyConfigurer {
    public static final String RETRY_POLICY_NAME = "appStoreQueryRetry";
    public static final String CIRCUIT_BREAKER_POLICY_NAME = "appStoreQueryCircuitBreaker";
    private static final int MAX_ATTEMPTS = 2; // 최초 1회 + 재시도 1회
    private static final int RETRY_WAIT_DURATION_MILLIS = 200;

    @Override
    public void configure(RetryRegistry r, CircuitBreakerRegistry c) {
        r.retry(RETRY_POLICY_NAME, retryConfig());
        c.circuitBreaker(CIRCUIT_BREAKER_POLICY_NAME, circuitBreakerConfig());
    }

    private RetryConfig retryConfig() {
        IntervalFunction intervalFunction =
            IntervalFunction.ofExponentialRandomBackoff(
                Duration.ofMillis(RETRY_WAIT_DURATION_MILLIS), // 초기 지연 200ms
                2.0,      // 2배씩 증가
                0.3       // ±30% 지터
            );

        return RetryConfig.custom()
            .maxAttempts(MAX_ATTEMPTS)
            .intervalFunction(intervalFunction)
            .ignoreExceptions(
                FeignException.BadRequest.class,        // 400: 잘못된 요청
                FeignException.NotFound.class,          // 404: 트랜잭션 없음
                InvalidAppReceiptException.class,       // 잘못된 영수증
                AppStoreClientException.class           // 기타 클라이언트 예외 (재시도로 해결 불가)
            )
            .retryExceptions(
                FeignException.Unauthorized.class,          // 401: 인증 실패 (토큰 재발급 후 재시도)
                FeignException.TooManyRequests.class,       // 429: 요청 한도 초과
                FeignException.InternalServerError.class,   // 500: 서버 오류
                feign.RetryableException.class              // connection timeout, read timeout 등
            )
            .retryOnException(exception -> {
                if (exception instanceof feign.RetryableException) {
                    switch (exception.getCause()) {
                        case java.net.ConnectException connectException:
                            return true;
                        case java.net.SocketTimeoutException socketTimeoutException:
                            return false;
                        default:
                            return false;
                    }
                }
                return false;
            }
            .build();
    }

    private CircuitBreakerConfig circuitBreakerConfig() {
        return CircuitBreakerConfig.custom()
            .slidingWindowType(CircuitBreakerConfig.SlidingWindowType.TIME_BASED)
            .slidingWindowSize(30)                                          // 30초 시간 윈도우
            .minimumNumberOfCalls(10)                                        // 최소 10회 호출 후 실패율 계산
            .failureRateThreshold(50f)                                      // 실패율 50% 이상시 차단
            .slowCallRateThreshold(50f)                                     // 느린 응답 50% 이상시 차단
            .slowCallDurationThreshold(Duration.ofMillis(500))              // 500ms 이상을 느린 응답으로 판단
            .waitDurationInOpenState(Duration.ofMillis(5000))               // OPEN 상태에서 5초 대기
            .automaticTransitionFromOpenToHalfOpenEnabled(true)             // HALF_OPEN 상태로 자동 전환
            .permittedNumberOfCallsInHalfOpenState(5)                       // HALF_OPEN에서 5회 테스트 호출 허용
            .maxWaitDurationInHalfOpenState(Duration.ofMillis(10000))        // HALF_OPEN에서 최대 10초 대기
            .ignoreExceptions(
                FeignException.BadRequest.class,            // 400: 잘못된 요청
                FeignException.Unauthorized.class,          // 401: 인증 실패 (토큰 재발급 후 재시도)
                FeignException.NotFound.class               // 404: 트랜잭션 없음
            )
            .recordExceptions(
                FeignException.TooManyRequests.class,       // 429: 요청 한도 초과
                FeignException.InternalServerError.class,   // 500: 서버 오류
                feign.RetryableException.class              // connection timeout, read timeout 등
            )
            .recordException(exception -> {
                    if (exception instanceof feign.RetryableException) {
                        switch (exception.getCause()) {
                            case java.net.ConnectException connectException:
                                return true;
                            case java.net.SocketTimeoutException socketTimeoutException:
                                return false;
                            default:
                                return false;
                        }
                    }
                    return false;
                }
            )
            .build();
    }
}
```

***

## Retry 설정
| 설정 값 | 설명 | 주의사항 |
| -- | -- | -- |
| MAX_ATTEMPTS | 최대 시도 횟수. 2로 설정 시 재시도 1회 | 과도한 재시도는 외부 시스템에 부하 유발 및 내부 시스템 리소스 낭비가 발생할 수 있습니다. |
| RETRY_WAIT_DURATION_MILLIS | 재시도 시 대기 시간 | 짧게 설정하면 외부 시스템에 부하를 유발하고, 길게 설정하면 내부 시스템 리소스 낭비가 발생할 수 있습니다. |
| IntervalFunction | 재시도 대기 시간 추가. 재시도 반복 시 더 큰 대시 시간을 적용합니다. | - |
| ignoreExceptions | 재시도 하지 않을 예외 목록 | 여기에 정의한 예외가 가장 우선 순위 높게 처리됩니다. 재시도로 해결 불가능한 예외를 정의해야합니다. |
| retryExceptions | 재시도 할 예외 목록 | 여기에 정의한 예외는 두번째 우선 순위로 처리됩니다. 재시도로 해결 가능한 예외를 정의해야합니다. |
| retryOnException | 재시도 할 예외 상세하게 분류 로직 | 여기에 정의한 예외는 세번째 우선 순위로 처리됩니다. 예외에 포함된 값에 따라 다른 처리가 필요할 때 사용합니다. true는 retry, false는 ignore입니다. |

***

## CircuitBreaker 설정

| 설정 값 | 설명 | 주의사항 |
| -- | -- | -- |
| slidingWindowType | 슬라이딩 윈도우 기준. TIME_BASED는 최근 일정 시간 동안 완료된 호출을 집계, COUNT_BASED는 최근 일정 호출 수를 집계 | 실시간성/장애 감지 민감도가 중요 → TIME_BASED, 안정적 지표로 과도 반응 낮추기 → COUNT_BASED |
| slidingWindowSize | 윈도우 크기. TIME_BASED일 땐 초(sec), COUNT_BASED일 땐 호출 건수 | TIME_BASED에서 저 QPS면 표본이 작아질 수 있음(아래 minimumNumberOfCalls로 보완) |
| minimumNumberOfCalls | 집계를 시작하기 전 최소 호출 수. 이 값 미만에선 차단 임계치 비교를 하지 않음 | 저 QPS 서비스일수록 너무 크게 잡지 말 것 |
| failureRateThreshold | 실패율(%)이 임계값 이상이면 OPEN 전환 | 실패율 = “실패로 기록된 호출 / 집계 대상 호출” × 100 |
| slowCallRateThreshold | 느린 호출 비율(%)이 임계값 이상이면 OPEN 전환 | 느린 호출 비율 = “느린 호출 / 집계 대상 호출” × 100 |
| slowCallDurationThreshold | “느린 호출”로 간주할 응답 시간 임계치 | 클라이언트/타임아웃 설정과 정합성 맞추기 |
| waitDurationInOpenState | OPEN 상태 유지 시간(대기). 이후 HALF_OPEN으로 전이 시도 | 너무 길면 복구 감지 지연, 너무 짧으면 플랩핑 위험 |
| automaticTransitionFromOpenToHalfOpenEnabled | OPEN → HALF_OPEN 자동 전환 여부 | 운영 편의성 높지만, 외부 장애가 길면 불필요 시도 유발 가능 |
| permittedNumberOfCallsInHalfOpenState | HALF_OPEN에서 허용할 테스트 호출 수 | 작게 잡을수록 보수적, 너무 작으면 통계적 변동성 ↑ |
| maxWaitDurationInHalfOpenState | HALF_OPEN 유지 최대 시간(테스트 호출이 빨리 끝나지 않을 때 제한) | 트래픽 적은 서비스에서 회복 판정 지연 방지 |
| ignoreExceptions | 집계 하지 않을 예외 목록 | 여기에 정의한 예외가 가장 우선 순위 높게 처리됩니다. 호출 실패로 집계하지 않을 예외를 정의해야합니다. |
| recordExceptions | 집계 할 예외 목록 | 여기에 정의한 예외는 두번째 우선 순위로 처리됩니다. 호출 실패로 집계 할 예외를 정의해야합니다. |
| recordException | 집계 할 예외 상세하게 분류 로직 | 여기에 정의한 예외는 세번째 우선 순위로 처리됩니다. 예외에 포함된 값에 따라 다른 처리가 필요할 때 사용합니다. true는 retry, false는 ignore입니다. |

***

## 주의사항

#### retryExceptions, recordExceptions은 다를 수 있습니다.
 retryExceptions은 재시도로 해결 가능한 예외를 정의해야합니다. recordExceptions는 외부 시스템의 장애 상황에서 발생하는 예외를 정의해야합니다.

#### Query, Command 구분
 단순 조회 용도의 Query 성격의 외부 시스템은 재시도로 인한 부작용이 적습니다. 그러나 결제, 알림 발송 등 Command 성격의 외부 시스템은 재시도 시 정합성 문제 혹은 중복 문제가 발생할 수 있습니다. READ TIMEOUT 과 같은 예외에서는 요청이 처리 되었지만 내부에서 실패로 처리됐을 가능성이 있습니다.

***

## Resilience 적용 예시

```java
    @Retry(name = AppStoreQueryResilienceConfig.RETRY_POLICY_NAME, fallbackMethod = "getTransactionDecodedPayloadFallback")
    @CircuitBreaker(name = AppStoreQueryResilienceConfig.CIRCUIT_BREAKER_POLICY_NAME)
    public JWSTransactionDecodedPayload getTransactionDecodedPayload(@NonNull String appReceipt) {
        try {
            String transactionId = getTransactionId(appReceipt);
            TransactionInfoResponse transactionInfoResponse = client.getTransactionInfo(transactionId);
            return getPayload(transactionInfoResponse);
        } catch (APIException e) {
            handleAPIException(e);
            throw new AppStoreClientException(e);
        } catch (IOException e) {
            throw new AppStoreClientException(e);
        }
        String transactionId = extractTransactionIdFromReceipt(appReceipt);
        AppStoreTransactionResponse response = fetchTransactionFromAppStore(transactionId);
        return decodeTransactionPayload(response);
    }
```

***

## Fallback
실패한 상황에 대해 fallbackMethod를 정의하여 커스텀 예외를 감싸서 던지거나, 캐시된 값을 활용하여 정상 응답을 주도록 처리할 수 있습니다.

## 주의사항

#### Fallback 우선 순위

`@CircuitBreaker` 내부에 정의한 fallbackMethod가 `@Retry` 내부에 정의한 fallbackMethod 보다 우선으로 동작합니다. CircuitBreaker의 fallbackMethod가 예외를 던진다면 Retry의 fallbackMethod가 동작합니다. 따라서 fallbackMethod를 이중으로 정의하는 경우 이를 고려하여 fallbackMethod를 구현해야합니다.

***

## TIMEOUT
 외부 API를 호출하는 경우 SOCKET TIMEOUT, READ TIMEOUT 설정은 필수입니다. Query, Command API를 잘 구분하여 설정해야합니다.
