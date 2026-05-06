# Unit Testing by Class — Handler Package

## 테스트 파일: `ErrorInfoTest.cpp`

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-01 | DefaultConstructorSetsNone | 인자 없이 생성 시 기본값이 NONE인지 확인 | Pass |
| UT-02 | ConstructWithMotorError | MOTOR_ERROR로 생성 시 해당 타입이 저장되는지 확인 | Pass |
| UT-03 | ConstructWithSensorError | SENSOR_ERROR로 생성 시 해당 타입이 저장되는지 확인 | Pass |
| UT-04 | ConstructWithCleanerError | CLEANER_ERROR로 생성 시 해당 타입이 저장되는지 확인 | Pass |
| UT-05 | ConstructWithUnknownError | UNKNOWN_ERROR로 생성 시 해당 타입이 저장되는지 확인 | Pass |
| UT-06 | GetErrorReturnsExactTypeMotor | getError()가 지정한 타입만 반환하고 다른 타입과 구별되는지 확인 | Pass |
| UT-07 | GetErrorIsIdempotent | getError()를 여러 번 호출해도 동일한 값을 반환하는지 확인 (멱등성) | Pass |
| UT-08 | TwoInstancesAreIndependent | 서로 다른 타입으로 생성된 두 인스턴스가 독립적인지 확인 | Pass |

---

## 테스트 파일: `CLIHandlerTest.cpp`

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-09 | DisplayIncludesRVCPrefix | 출력 결과에 "[RVC]" 접두사가 포함되는지 확인 | Pass |
| UT-10 | DisplayIncludesGivenMessage | 출력 결과에 전달한 메시지 내용이 포함되는지 확인 | Pass |
| UT-11 | DisplayExactFormatUC1 | UC1 시나리오: 전원 ON 후 출력 형식이 정확한지 확인 | Pass |
| UT-12 | DisplayExactFormatUC8 | UC8 시나리오: 정상 종료 시 출력 형식이 정확한지 확인 | Pass |
| UT-13 | DisplayEmptyMessageStillHasPrefix | 빈 문자열 전달 시에도 "[RVC] " 접두사가 출력되는지 확인 | Pass |
| UT-14 | DisplayCalledTwiceOutputsBothLines | display()를 연속 두 번 호출했을 때 두 메시지가 모두 출력되는지 확인 | Pass |
| UT-15 | DisplaySpecialCharacters | 특수문자가 포함된 메시지도 그대로 출력되는지 확인 | Pass |
| UT-16 | ErrDisplayIncludesErrorPrefix | 에러 출력 결과에 "[ERROR]" 접두사가 포함되는지 확인 | Pass |
| UT-17 | ErrDisplayMotorError | MOTOR_ERROR 출력 형식이 정확한지 확인 | Pass |
| UT-18 | ErrDisplaySensorError | SENSOR_ERROR 출력 형식이 정확한지 확인 | Pass |
| UT-19 | ErrDisplayCleanerError | CLEANER_ERROR 출력 형식이 정확한지 확인 | Pass |
| UT-20 | ErrDisplayUnknownError | UNKNOWN_ERROR 출력 형식이 정확한지 확인 | Pass |
| UT-21 | ErrDisplayNoneError | NONE 타입 에러도 정상 출력되는지 확인 (Negative) | Pass |

---

## 테스트 파일: `ErrorHandlerTest.cpp`

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-22 | ConstructWithNullDoesNotCrash | nullptr 전달 시 생성자가 예외 없이 정상 동작하는지 확인 | Pass |
| UT-23 | ConstructWithStubDoesNotCrash | Stub 전달 시 생성자가 예외 없이 정상 동작하는지 확인 | Pass |
| UT-24 | ErrorWithNullNotifiableDoesNotCrash | notifiable이 nullptr일 때 error() 호출 시 크래시 없이 안전하게 처리되는지 확인 | Pass |
| UT-25 | ErrorWithNullDoesNotCallNotify | notifiable이 nullptr일 때 notifyError가 호출되지 않는지 확인 | Pass |
| UT-26 | ErrorCallsNotifyOnStub | error() 호출 시 Stub의 notifyError가 실제로 호출되는지 확인 | Pass |
| UT-27 | ErrorPassesMotorErrorType | error() 호출 시 MOTOR_ERROR 타입이 정확하게 전달되는지 확인 | Pass |
| UT-28 | ErrorPassesSensorErrorType | error() 호출 시 SENSOR_ERROR 타입이 정확하게 전달되는지 확인 | Pass |
| UT-29 | ErrorPassesCleanerErrorType | error() 호출 시 CLEANER_ERROR 타입이 정확하게 전달되는지 확인 | Pass |
| UT-30 | ErrorDefaultTypeIsUnknown | 인자 없이 error() 호출 시 기본값 UNKNOWN_ERROR가 전달되는지 확인 | Pass |
| UT-31 | ErrorCalledOnceNotifyCalledOnce | error() 1회 호출 시 notifyError도 정확히 1회 호출되는지 확인 | Pass |
| UT-32 | ErrorCalledMultipleTimesNotifyCalledMultipleTimes | error() 2회 호출 시 notifyError도 2회 호출되는지 확인 | Pass |
| UT-33 | ErrorUpdatesLastErrorTypeOnRepeatCall | error() 반복 호출 시 마지막 에러 타입으로 갱신되는지 확인 | Pass |