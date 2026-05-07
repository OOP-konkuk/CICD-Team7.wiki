## Flow 1: Power Lifecycle (UC1 · UC8)

| TestNum | TestName | TestDescription | Type |
|---------|----------|-----------------|------|
| ST-01 | PressOn_ThenOff_MessagesInOrder | 전원 켜고 끄면 준비 완료 → 종료 메시지가 순서대로 출력되는지 확인 | Positive |
| ST-02 | PressOn_ThenOff_MotorIsStopped | 전원을 끄면 모터가 STOPPED 상태가 되는지 확인 | Positive |
| ST-03 | PressOn_ThenOff_CleanerIsIdle | 전원을 끄면 청소기가 IDLE 모드가 되는지 확인 | Positive |
| ST-04 | PressOn_Only_MotorRemainsStoped | 전원만 켜면 모터가 STOPPED 상태를 유지하는지 확인 | Negative |
| ST-05 | PressOn_Only_CleanerRemainsIdle | 전원만 켜면 청소기가 IDLE 모드를 유지하는지 확인 | Negative |
| ST-06 | PressOn_DoesNotOutputError | 전원을 켤 때 에러 메시지가 출력되지 않는지 확인 | Negative |
| ST-07 | PressOn_MotorDoesNotMoveForward | 전원을 켜는 것만으로 모터가 FORWARD 상태가 되지 않는지 확인 | Negative |
| ST-08 | PressOn_CleanerDoesNotEnterBoost | 전원을 켜는 것만으로 청소기가 BOOST 모드가 되지 않는지 확인 | Negative |
| ST-09 | PressOff_WithoutPressOn_NoCrash | pressOn 없이 pressOff를 호출해도 크래시가 없는지 확인 | Negative |
| ST-10 | PressOff_DoesNotOutputError | 정상 종료 시 에러 메시지가 출력되지 않는지 확인 | Negative |

---

## Flow 2: Cleaning Session (UC2)

| TestNum | TestName | TestDescription | Type |
|---------|----------|-----------------|------|
| ST-01 | Cleaning_CleanerEntersNormalMode | 청소 시작 시 청소기가 NORMAL 모드로 전환되는지 확인 | Positive |
| ST-02 | Cleaning_MotorEntersForwardState | 청소 시작 시 모터가 FORWARD 상태로 전환되는지 확인 | Positive |
| ST-03 | Cleaning_ThenPressOff_BothHardwareStopped | 청소 후 전원을 끄면 모터 STOPPED·청소기 IDLE 상태가 되는지 확인 | Positive |
| ST-04 | Cleaning_MotorIsNotStopped | 청소 중 모터가 STOPPED 상태가 아닌지 확인 | Negative |
| ST-05 | Cleaning_CleanerIsNotIdle | 청소 중 청소기가 IDLE 모드가 아닌지 확인 | Negative |
| ST-06 | Cleaning_CleanerDoesNotEnterBoost | 기본 청소 시작 시 청소기가 BOOST 모드가 되지 않는지 확인 | Negative |
| ST-07 | Cleaning_MotorDoesNotTurnLeft | 청소 중 모터가 TURN_LEFT 상태가 되지 않는지 확인 | Negative |
| ST-08 | Cleaning_MotorDoesNotTurnRight | 청소 중 모터가 TURN_RIGHT 상태가 되지 않는지 확인 | Negative |
| ST-09 | Cleaning_MotorDoesNotMoveBackward | 청소 중 모터가 BACKWARD 상태가 되지 않는지 확인 | Negative |
| ST-10 | Cleaning_DoesNotOutputError | 정상 청소 시작 시 에러 메시지가 출력되지 않는지 확인 | Negative |

---

## Flow 3: Obstacle Avoidance (UC3)

| TestNum | TestName | TestDescription | Type |
|---------|----------|-----------------|------|
| ST-01 | EnvLeftFree_MotorEntersTurnLeftState | 왼쪽 장애물 없음 환경에서 장애물 감지 시 모터가 TURN_LEFT 상태가 되는지 확인 | Positive |
| ST-02 | EnvRightFree_MotorEntersTurnRightState | 오른쪽만 열린 환경에서 장애물 감지 시 모터가 TURN_RIGHT 상태가 되는지 확인 | Positive |
| ST-03 | EnvBothBlocked_MotorEntersBackwardState | 양방향 막힌 환경에서 장애물 감지 시 모터가 BACKWARD 상태가 되는지 확인 | Positive |
| ST-04 | Cleaning_ThenObstacle_CleanerBecomesIdle | 청소 중 장애물 감지 시 청소기가 IDLE 모드로 전환되는지 확인 | Positive |
| ST-05 | Obstacle_ThenResumeCleaning_MotorReturnsForward | 장애물 회피 후 재청소 시 모터가 FORWARD 상태로 복귀하는지 확인 | Negative |
| ST-06 | EnvLeftFree_MotorDoesNotTurnRight | 왼쪽 열린 환경에서 장애물 감지 시 모터가 TURN_RIGHT 상태가 되지 않는지 확인 | Negative |
| ST-07 | EnvLeftFree_MotorDoesNotMoveBackward | 왼쪽 열린 환경에서 장애물 감지 시 모터가 BACKWARD 상태가 되지 않는지 확인 | Negative |
| ST-08 | EnvRightFree_MotorDoesNotTurnLeft | 오른쪽만 열린 환경에서 장애물 감지 시 모터가 TURN_LEFT 상태가 되지 않는지 확인 | Negative |
| ST-09 | EnvRightFree_MotorDoesNotMoveBackward | 오른쪽만 열린 환경에서 장애물 감지 시 모터가 BACKWARD 상태가 되지 않는지 확인 | Negative |
| ST-10 | EnvBothBlocked_MotorDoesNotTurnLeft | 양방향 막힌 환경에서 모터가 TURN_LEFT 상태가 되지 않는지 확인 | Negative |
| ST-11 | EnvBothBlocked_MotorDoesNotTurnRight | 양방향 막힌 환경에서 모터가 TURN_RIGHT 상태가 되지 않는지 확인 | Negative |
| ST-12 | Obstacle_CleanerDoesNotEnterBoost | 장애물 감지 시 청소기가 BOOST 모드로 전환되지 않는지 확인 | Negative |

---

## Flow 4: Backward And Turn (UC6)

| TestNum | TestName | TestDescription | Type |
|---------|----------|-----------------|------|
| ST-01 | EnvLeftFree_MotorFinalStateTurnLeft | 왼쪽 열린 환경에서 backwardAndTurn 후 모터가 TURN_LEFT 상태가 되는지 확인 | Positive |
| ST-02 | EnvRightFree_MotorFinalStateTurnRight | 오른쪽만 열린 환경에서 backwardAndTurn 후 모터가 TURN_RIGHT 상태가 되는지 확인 | Positive |
| ST-03 | AfterObstacle_BackwardAndTurn_MotorMovesBackward | 장애물 감지 후 backwardAndTurn 시 모터가 BACKWARD 상태를 거치는지 확인 | Positive |
| ST-04 | EnvBothBlocked_MotorStaysBackward_NoTurn | 양방향 막힌 환경에서 backwardAndTurn 후 회전 없이 BACKWARD 상태인지 확인 | Negative |
| ST-05 | BackwardAndTurn_CleanerModeUnchanged | backwardAndTurn은 청소기 모드를 변경하지 않는지 확인 | Negative |
| ST-06 | EnvLeftFree_MotorDoesNotTurnRight_AfterBackward | 왼쪽 열린 환경에서 backwardAndTurn 후 모터가 TURN_RIGHT가 되지 않는지 확인 | Negative |
| ST-07 | EnvRightFree_MotorDoesNotTurnLeft_AfterBackward | 오른쪽만 열린 환경에서 backwardAndTurn 후 모터가 TURN_LEFT가 되지 않는지 확인 | Negative |
| ST-08 | BackwardAndTurn_CleanerDoesNotEnterBoost | backwardAndTurn 호출 시 청소기가 BOOST 모드가 되지 않는지 확인 | Negative |
| ST-09 | BackwardAndTurn_CleanerDoesNotStartCleaning | backwardAndTurn 호출 시 청소기가 NORMAL 청소 모드로 전환되지 않는지 확인 | Negative |

---

## Flow 5: Boost Cleaning (UC7)

| TestNum | TestName | TestDescription | Type |
|---------|----------|-----------------|------|
| ST-01 | Boost_CleanerEntersBoostMode | 부스트 청소 요청 시 청소기가 BOOST 모드로 전환되는지 확인 | Positive |
| ST-02 | Cleaning_ThenBoost_CleanerUpgradesToBoost | NORMAL 청소 후 부스트 요청 시 청소기가 BOOST 모드로 업그레이드되는지 확인 | Positive |
| ST-03 | Boost_ThenPressOff_CleanerReturnsToIdle | 부스트 청소 후 전원을 끄면 청소기가 IDLE 모드로 복귀하는지 확인 | Positive |
| ST-04 | Boost_CleanerDoesNotBecomeIdle | 부스트 청소는 청소기를 IDLE로 전환하지 않는지 확인 | Negative |
| ST-05 | Boost_MotorDoesNotMoveForward | 부스트 청소 요청 시 모터가 FORWARD 상태가 되지 않는지 확인 | Negative |
| ST-06 | Boost_MotorDoesNotMoveBackward | 부스트 청소 요청 시 모터가 BACKWARD 상태가 되지 않는지 확인 | Negative |
| ST-07 | Boost_MotorDoesNotTurnLeft | 부스트 청소 요청 시 모터가 TURN_LEFT 상태가 되지 않는지 확인 | Negative |
| ST-08 | Boost_MotorDoesNotTurnRight | 부스트 청소 요청 시 모터가 TURN_RIGHT 상태가 되지 않는지 확인 | Negative |
| ST-09 | Boost_DoesNotOutputError | 부스트 청소 요청 시 에러 메시지가 출력되지 않는지 확인 | Negative |

---

## Flow 6: Error Handling (UC9)

| TestNum | TestName | TestDescription | Type |
|---------|----------|-----------------|------|
| ST-01 | Error_MotorEntersStoppedState | 오류 발생 시 모터가 STOPPED 상태로 전환되는지 확인 | Positive |
| ST-02 | Cleaning_ThenError_CleanerSafeStop | 청소 중 오류 발생 시 청소기가 IDLE 모드로 안전 정지하는지 확인 | Positive |
| ST-03 | Error_ThenPressOff_HardwareRemainsInSafeState | 오류 후 전원을 끄면 모터와 청소기가 안전 상태를 유지하는지 확인 | Positive |
| ST-04 | Error_CleanerDoesNotResumeCleaning | 오류 발생 후 청소기가 NORMAL 모드가 되지 않는지 확인 | Negative |
| ST-05 | Error_MotorDoesNotMoveForward | 오류 발생 후 모터가 FORWARD 상태가 되지 않는지 확인 | Negative |
| ST-06 | Error_CleanerDoesNotEnterBoost | 오류 발생 후 청소기가 BOOST 모드가 되지 않는지 확인 | Negative |
| ST-07 | Error_MotorDoesNotTurnLeft | 오류 발생 후 모터가 TURN_LEFT 상태가 되지 않는지 확인 | Negative |
| ST-08 | Error_MotorDoesNotTurnRight | 오류 발생 후 모터가 TURN_RIGHT 상태가 되지 않는지 확인 | Negative |
| ST-09 | Error_OutputDoesNotContainRVCPrefix | 에러 출력 메시지에 [RVC] 접두사가 포함되지 않는지 확인 | Negative |

---

## Flow 7: Complete Sessions (전체 UC 흐름)

| TestNum | TestName | TestDescription | Type |
|---------|----------|-----------------|------|
| ST-01 | UC1_Avoid_UC8_FinalSafeState | UC1→UC3→UC8: 전원 켜기→장애물 회피(좌회전)→전원 끄기 후 STOPPED/IDLE 상태인지 확인 | Positive |
| ST-02 | UC2_BackwardAvoid_UC2_MotorReturnsForward | UC2→UC6→UC2: 청소→후진 회피→재청소 시 모터가 FORWARD로 복귀하는지 확인 | Positive |
| ST-03 | UC1_Boost_UC8_FinalSafeState | UC1→UC7→UC8: 전원 켜기→부스트 청소→전원 끄기 후 STOPPED/IDLE 상태인지 확인 | Positive |
| ST-04 | UC9_ThenUC8_SafeShutdownMessageDisplayed | UC9→UC8: 오류 발생 후 전원 끄기 시 [ERROR]·종료 메시지가 모두 출력되는지 확인 | Negative |
| ST-05 | UC2_Obstacle_UC8_CleanerIsIdle | UC2→UC3→UC8: 청소→장애물 감지→전원 끄기 후 청소기가 IDLE 상태인지 확인 | Negative |
| ST-06 | UC1_UC2_UC8_NoErrorOutput | UC1→UC2→UC8: 정상 흐름에서 에러 메시지가 출력되지 않는지 확인 | Negative |
| ST-07 | UC9_MotorDoesNotResumeAfterError | UC9 이후 별도 재시작 없이 모터가 자동으로 FORWARD 상태가 되지 않는지 확인 | Negative |
| ST-08 | UC8_CleanerDoesNotAutoRestart | UC8 이후 청소기가 자동으로 재시작되지 않고 IDLE을 유지하는지 확인 | Negative |
| ST-09 | UC2_UC3_MotorNotForwardAfterObstacle | UC2→UC3: 청소 중 장애물 감지 후 모터가 FORWARD 상태가 되지 않는지 확인 | Negative |