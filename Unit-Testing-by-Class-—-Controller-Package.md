## 테스트 파일: `RVCPowerControllerTest.cpp`

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-01 | InitialStateIsInactive | 생성 직후 isActive가 false(비활성)인지 확인 | Pass |
| UT-02 | InitializeActivatesSystem | initialize() 호출 후 isActive가 true로 전환되는지 확인 (UC1) | Pass |
| UT-03 | InitializeCalledTwiceRemainsActive | initialize()를 2회 연속 호출해도 active 상태가 유지되는지 확인 | Pass |
| UT-04 | InitializeAfterShutdownReactivates | shutdown 후 initialize() 재호출 시 active 상태로 복귀하는지 확인 | Pass |
| UT-05 | ShutdownDeactivatesSystem | initialize() 후 shutdown() 호출 시 isActive가 false로 전환되는지 확인 (UC8, UC9) | Pass |
| UT-06 | ShutdownWithoutInitializeRemainsInactive | initialize() 없이 shutdown() 호출해도 크래시 없이 inactive 상태를 유지하는지 확인 | Pass |
| UT-07 | ShutdownCalledTwiceRemainsInactive | shutdown()을 2회 연속 호출해도 inactive 상태가 유지되는지 확인 | Pass |
| UT-08 | InitializeThenShutdownCycleUC1ToUC8 | UC1 → UC8 순서로 initialize → shutdown 시 상태가 올바르게 전환되는지 확인 | Pass |
| UT-09 | MultipleOnOffCycles | initialize → shutdown 사이클을 반복해도 매 사이클마다 상태가 정확한지 확인 | Pass |

---

## 테스트 파일: `CleanerControllerTest.cpp`

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-01 | RequestStartCleaningCallsHardware | requestStartCleaning() 호출 시 하드웨어 startCleaning이 호출되는지 확인 | Pass |
| UT-02 | StartCleaningDoesNotCallStop | requestStartCleaning() 호출 시 stopCleaning은 호출되지 않는지 확인 | Pass |
| UT-03 | StartCleaningDoesNotCallPowerUp | requestStartCleaning() 호출 시 powerUp은 호출되지 않는지 확인 | Pass |
| UT-04 | StartCleaningCallCountIsOne | requestStartCleaning() 1회 호출 시 callCount가 정확히 1인지 확인 | Pass |
| UT-05 | StartCleaningCalledTwiceCountIsTwo | requestStartCleaning() 2회 호출 시 callCount가 누적되어 2인지 확인 | Pass |
| UT-06 | RequestStopCleaningCallsHardware | requestStopCleaning() 호출 시 하드웨어 stopCleaning이 호출되는지 확인 | Pass |
| UT-07 | StopCleaningDoesNotCallStart | requestStopCleaning() 호출 시 startCleaning은 호출되지 않는지 확인 | Pass |
| UT-08 | StopCleaningDoesNotCallPowerUp | requestStopCleaning() 호출 시 powerUp은 호출되지 않는지 확인 | Pass |
| UT-09 | StopCleaningCallCountIsOne | requestStopCleaning() 1회 호출 시 callCount가 정확히 1인지 확인 | Pass |
| UT-10 | RequestPowerUpCallsHardware | requestPowerUp() 호출 시 하드웨어 powerUp이 호출되는지 확인 | Pass |
| UT-11 | PowerUpDoesNotCallStart | requestPowerUp() 호출 시 startCleaning은 호출되지 않는지 확인 | Pass |
| UT-12 | PowerUpDoesNotCallStop | requestPowerUp() 호출 시 stopCleaning은 호출되지 않는지 확인 | Pass |
| UT-13 | PowerUpCallCountIsOne | requestPowerUp() 1회 호출 시 callCount가 정확히 1인지 확인 | Pass |
| UT-14 | InitializeDoesNotCallAnyHardware | initialize() 호출 시 하드웨어 메서드가 일체 호출되지 않는지 확인 | Pass |
| UT-15 | StopAfterStartBothCalled | start → stop 순서 호출 시 두 메서드 모두 호출되고 callCount가 2인지 확인 | Pass |
| UT-16 | StartAfterStopBothCalled | stop → start 순서 호출 시 두 메서드 모두 호출되고 callCount가 2인지 확인 | Pass |
| UT-17 | PowerUpThenStartBothCalled | powerUp → start 순서 호출 시 두 메서드 모두 호출되고 callCount가 2인지 확인 | Pass |
| UT-18 | StopCleaningCalledThreeTimesCountIsThree | requestStopCleaning() 3회 반복 호출 시 callCount가 3인지 확인 | Pass |
| UT-19 | StartThenResetThenStopOnlyStopCalled | reset() 이후 stop만 호출 시 start는 미호출이고 stop만 기록되는지 확인 | Pass |
| UT-20 | AllMethodsAccumulateCallCount | start / stop / powerUp 각각 1회 호출 시 callCount 합계가 3인지 확인 | Pass |

---

## 테스트 파일: `MotorControllerTest.cpp` — SD04: Turn Left

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-01 | TurnLeftCallsTurnLeft | move(LEFT) 호출 시 하드웨어 turnLeft가 호출되는지 확인 | Pass |
| UT-02 | TurnLeftDoesNotCallMoveForward | move(LEFT) 호출 시 moveForward는 호출되지 않는지 확인 | Pass |
| UT-03 | TurnLeftLogHasOneEntry | move(LEFT) 1회 호출 시 callLog 크기가 1인지 확인 | Pass |
| UT-04 | TurnLeftLogFirstEntryIsTurnLeft | callLog 첫 번째 항목이 "turnLeft"인지 확인 | Pass |
| UT-05 | TurnLeftTotalCallCountIsOne | move(LEFT) 1회 호출 시 callCount가 1인지 확인 | Pass |
| UT-06 | TurnLeftDoesNotCallTurnRight | move(LEFT) 호출 시 turnRight는 호출되지 않는지 확인 | Pass |
| UT-07 | TurnLeftDoesNotCallMoveBackward | move(LEFT) 호출 시 moveBackward는 호출되지 않는지 확인 | Pass |
| UT-08 | TurnLeftDoesNotCallStopMoving | move(LEFT) 호출 시 stopMoving은 호출되지 않는지 확인 | Pass |
| UT-09 | TurnLeftCalledTwiceCallCountIsTwo | move(LEFT) 2회 호출 시 callCount가 2인지 확인 | Pass |
| UT-10 | StopMovingCallsHardwareStop | requestStopMoving() 호출 시 하드웨어 stop이 호출되는지 확인 | Pass |
| UT-11 | StopMovingDoesNotCallTurnLeft | requestStopMoving() 호출 시 turnLeft는 호출되지 않는지 확인 | Pass |
| UT-12 | StopMovingDoesNotCallMoveForward | requestStopMoving() 호출 시 moveForward는 호출되지 않는지 확인 | Pass |
| UT-13 | StopMovingCallCountIsOne | requestStopMoving() 1회 호출 시 callCount가 1인지 확인 | Pass |
| UT-14 | InitializeDoesNotCallAnyHardware | initialize() 호출 시 하드웨어 메서드가 호출되지 않는지 확인 | Pass |
| UT-15 | TurnLeftStateBecomesRotating | initialize() 후 move(LEFT) 호출 시 turnLeft가 호출되는지 확인 | Pass |
| UT-16 | TurnLeftAfterStopResetsLog | stop 후 reset, 다시 move(LEFT) 시 callLog 첫 항목이 "turnLeft"인지 확인 | Pass |
| UT-17 | TurnLeftOnlyCallsTurnLeft | move(LEFT) 호출 시 callLog 첫 항목이 오직 "turnLeft"인지 확인 | Pass |
| UT-18 | MultipleMovesAccumulateCallLog | move(LEFT) 2회 호출 시 callLog 크기가 2인지 확인 | Pass |
| UT-19 | TurnLeftRequestStatusNotCalledOnMotor | move(LEFT) 호출 시 backward/stop/right가 모두 미호출인지 확인 | Pass |
| UT-20 | ForwardMoveDoesNotCallTurnLeft | move(FORWARD) 호출 시 turnLeft는 호출되지 않는지 확인 | Pass |

## 테스트 파일: `MotorControllerTest.cpp` — SD05: Turn Right

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-01 | TurnRightCallsTurnRight | move(RIGHT) 호출 시 하드웨어 turnRight가 호출되는지 확인 | Pass |
| UT-02 | TurnRightDoesNotCallMoveForward | move(RIGHT) 호출 시 moveForward는 호출되지 않는지 확인 | Pass |
| UT-03 | TurnRightLogHasOneEntry | move(RIGHT) 1회 호출 시 callLog 크기가 1인지 확인 | Pass |
| UT-04 | TurnRightLogFirstEntryIsTurnRight | callLog 첫 번째 항목이 "turnRight"인지 확인 | Pass |
| UT-05 | TurnRightTotalCallCountIsOne | move(RIGHT) 1회 호출 시 callCount가 1인지 확인 | Pass |
| UT-06 | TurnRightDoesNotCallTurnLeft | move(RIGHT) 호출 시 turnLeft는 호출되지 않는지 확인 | Pass |
| UT-07 | TurnRightDoesNotCallMoveBackward | move(RIGHT) 호출 시 moveBackward는 호출되지 않는지 확인 | Pass |
| UT-08 | TurnRightDoesNotCallStopMoving | move(RIGHT) 호출 시 stopMoving은 호출되지 않는지 확인 | Pass |
| UT-09 | TurnRightCalledTwiceCallCountIsTwo | move(RIGHT) 2회 호출 시 callCount가 2인지 확인 | Pass |
| UT-10 | StopMovingCallsHardwareStop | requestStopMoving() 호출 시 하드웨어 stop이 호출되는지 확인 | Pass |
| UT-11 | StopMovingDoesNotCallTurnRight | requestStopMoving() 호출 시 turnRight는 호출되지 않는지 확인 | Pass |
| UT-12 | StopMovingDoesNotCallMoveForward | requestStopMoving() 호출 시 moveForward는 호출되지 않는지 확인 | Pass |
| UT-13 | StopMovingCallCountIsOne | requestStopMoving() 1회 호출 시 callCount가 1인지 확인 | Pass |
| UT-14 | InitializeDoesNotCallAnyHardware | initialize() 호출 시 하드웨어 메서드가 호출되지 않는지 확인 | Pass |
| UT-15 | TurnRightStateBecomesRotating | initialize() 후 move(RIGHT) 호출 시 turnRight가 호출되는지 확인 | Pass |
| UT-16 | TurnRightAfterStopResetsLog | stop 후 reset, 다시 move(RIGHT) 시 callLog 첫 항목이 "turnRight"인지 확인 | Pass |
| UT-17 | TurnRightOnlyCallsTurnRight | move(RIGHT) 호출 시 callLog 첫 항목이 오직 "turnRight"인지 확인 | Pass |
| UT-18 | MultipleMovesAccumulateCallLog | move(RIGHT) 2회 호출 시 callLog 크기가 2인지 확인 | Pass |
| UT-19 | ForwardMoveDoesNotCallTurnRight | move(FORWARD) 호출 시 turnRight는 호출되지 않는지 확인 | Pass |
| UT-20 | LeftMoveDoesNotCallTurnRight | move(LEFT) 호출 시 turnRight는 호출되지 않는지 확인 | Pass |

## 테스트 파일: `MotorControllerTest.cpp` — SD06: Backward

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-01 | MoveBackwardCallsHardwareBackward | move(BACKWARD) 호출 시 하드웨어 backward가 호출되는지 확인 | Pass |
| UT-02 | MoveBackwardCallCountIsOne | move(BACKWARD) 1회 호출 시 callCount가 1인지 확인 | Pass |
| UT-03 | MoveBackwardLogHasOneEntry | move(BACKWARD) 시 callLog 크기가 1이고 항목이 "backward"인지 확인 | Pass |
| UT-04 | BackwardCalledBeforeAnyTurn | callLog 첫 항목이 "backward"인지 확인 | Pass |
| UT-05 | BackwardThenLeftSequenceIsCorrect | backward → reset → move(LEFT) 시 callLog 첫 항목이 "turnLeft"인지 확인 | Pass |
| UT-06 | MoveBackwardDoesNotCallMoveForward | move(BACKWARD) 호출 시 moveForward는 호출되지 않는지 확인 | Pass |
| UT-07 | MoveBackwardDoesNotCallTurnLeft | move(BACKWARD) 호출 시 turnLeft는 호출되지 않는지 확인 | Pass |
| UT-08 | MoveBackwardDoesNotCallTurnRight | move(BACKWARD) 호출 시 turnRight는 호출되지 않는지 확인 | Pass |
| UT-09 | MoveBackwardDoesNotCallStopMoving | move(BACKWARD) 호출 시 stopMoving은 호출되지 않는지 확인 | Pass |
| UT-10 | BackwardCalledTwiceCallCountIsTwo | move(BACKWARD) 2회 호출 시 callCount가 2인지 확인 | Pass |
| UT-11 | BackwardAfterTurnRightDoesNotAccumulateTurn | turnRight → reset → backward 시 turnRight가 미호출인지 확인 | Pass |
| UT-12 | BackwardAfterTurnLeftDoesNotAccumulateTurn | turnLeft → reset → backward 시 turnLeft가 미호출인지 확인 | Pass |
| UT-13 | ForwardMoveDoesNotCallBackward | move(FORWARD) 호출 시 backward는 호출되지 않는지 확인 | Pass |
| UT-14 | LeftMoveDoesNotCallBackward | move(LEFT) 호출 시 backward는 호출되지 않는지 확인 | Pass |
| UT-15 | RightMoveDoesNotCallBackward | move(RIGHT) 호출 시 backward는 호출되지 않는지 확인 | Pass |
| UT-16 | StopMovingAfterBackwardWorks | backward 후 requestStopMoving() 호출 시 stop만 1회 기록되는지 확인 | Pass |
| UT-17 | BackwardThenRightSequenceIsCorrect | backward → reset → move(RIGHT) 시 callLog 첫 항목이 "turnRight"인지 확인 | Pass |
| UT-18 | InitializeBeforeBackwardDoesNotCallHardware | initialize() 후 callCount 0, move(BACKWARD) 후 1인지 확인 | Pass |
| UT-19 | BackwardThreeTimesCallCountIsThree | move(BACKWARD) 3회 호출 시 callCount가 3인지 확인 | Pass |

---

## 테스트 파일: `MovementPolicyControllerTest.cpp`

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-01 | NoObstacleReturnsFalse | 전방 센서 미감지 시 checkObstacle()이 false를 반환하는지 확인 | Pass |
| UT-02 | ObstacleDetectedReturnsTrue | 전방 센서 감지 시 checkObstacle()이 true를 반환하는지 확인 | Pass |
| UT-03 | CheckObstacleCallsFrontSensorOnce | checkObstacle() 1회 호출 시 frontSensor callCount가 1인지 확인 | Pass |
| UT-04 | CheckObstacleDoesNotCallLeftSensor | checkObstacle() 호출 시 leftSensor는 호출되지 않는지 확인 | Pass |
| UT-05 | CheckObstacleDoesNotCallRightSensor | checkObstacle() 호출 시 rightSensor는 호출되지 않는지 확인 | Pass |
| UT-06 | LeftFreeReturnsLeft | left 미감지 시 checkMovementPolicy()가 LEFT를 반환하는지 확인 | Pass |
| UT-07 | LeftBlockedRightFreeReturnsRight | left 감지 + right 미감지 시 RIGHT를 반환하는지 확인 | Pass |
| UT-08 | BothBlockedReturnsBackward | left/right 모두 감지 시 BACKWARD를 반환하는지 확인 | Pass |
| UT-09 | LeftFreeShortCircuitsRightSensor | left 미감지 시 rightSensor를 호출하지 않는지 확인 (short-circuit) | Pass |
| UT-10 | RightCalledOnlyWhenLeftBlocked | left 감지 시에만 rightSensor가 호출되는지 확인 | Pass |
| UT-11 | CheckObstacleCalledTwiceCountIsTwo | checkObstacle() 2회 호출 시 frontSensor callCount가 2인지 확인 | Pass |
| UT-12 | PolicyCalledIndependentlyAfterReset | reset 후 센서 상태 변경 시 새 상태로 올바른 방향을 반환하는지 확인 | Pass |
| UT-13 | PolicyReturnedIsExactlyLeft | LEFT 반환 시 RIGHT, BACKWARD와 다름을 확인 | Pass |
| UT-14 | PolicyReturnedIsExactlyRight | RIGHT 반환 시 LEFT, BACKWARD와 다름을 확인 | Pass |
| UT-15 | PolicyReturnedIsExactlyBackward | BACKWARD 반환 시 LEFT, RIGHT와 다름을 확인 | Pass |
| UT-16 | NoObstacleCheckObstacleStillReturnsCorrectly | 장애물 없을 때 front callCount 1, left callCount 0인지 확인 | Pass |
| UT-17 | ObstacleLeadsToPolicyLeftPath | 전방 장애물 + left 미감지 시 policy가 LEFT를 반환하는지 확인 | Pass |
| UT-18 | ObstacleLeadsToPolicyRightPath | 전방 장애물 + left 감지 + right 미감지 시 RIGHT를 반환하는지 확인 | Pass |
| UT-19 | ObstacleLeadsToPolicyBackwardPath | 전방 장애물 + left/right 모두 감지 시 BACKWARD를 반환하는지 확인 | Pass |
| UT-20 | CheckMovementPolicyCalledThreeTimesCallsLeftThreeTimes | checkMovementPolicy() 3회 호출 시 leftSensor callCount가 3인지 확인 | Pass |

---

## 테스트 파일: `CleaningPolicyControllerTest.cpp`

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-01 | InitialState_IsNormal | 초기 상태가 NORMAL인지 확인 (UC7) | Pass |
| UT-02 | ChangeToBoost_SetsBoostState | changeToBoost() 호출 후 checkingState()가 BOOST인지 확인 (UC7) | Pass |
| UT-03 | ChangeToNormal_AfterBoost_SetsNormalState | BOOST 상태에서 changeToNormal() 호출 후 NORMAL로 전환되는지 확인 | Pass |
| UT-04 | CheckingState_MultipleCallsDoNotModifyState_WhenNormal | NORMAL 상태에서 checkingState() 반복 호출 시 상태가 변하지 않는지 확인 | Pass |
| UT-05 | CheckingState_MultipleCallsDoNotModifyState_WhenBoost | BOOST 상태에서 checkingState() 반복 호출 시 상태가 변하지 않는지 확인 | Pass |
| UT-06 | ChangeToNormal_WhenAlreadyNormal_IsIdempotent | 이미 NORMAL 상태에서 changeToNormal() 호출해도 NORMAL을 유지하는지 확인 | Pass |
| UT-07 | ChangeToBoost_Twice_IsIdempotent | BOOST 상태에서 changeToBoost() 재호출 시 BOOST를 유지하는지 확인 | Pass |
| UT-08 | ChangeToNormal_Multiple_IsIdempotent | changeToNormal() 연속 호출해도 NORMAL을 유지하는지 확인 | Pass |
| UT-09 | StateTransition_NormalBoostNormalBoost_IsCorrect | NORMAL → BOOST → NORMAL → BOOST 상태 전이가 올바르게 동작하는지 확인 | Pass |

---

## 테스트 파일: `CleanerTest.cpp`

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-01 | StartCleaning_ActivatesCleaning | startCleaning() 호출 시 cleaningActive가 true인지 확인 (UC2) | Pass |
| UT-02 | PowerUp_ActivatesBoost | powerUp() 호출 시 boostActive가 true인지 확인 (UC7) | Pass |
| UT-03 | StopCleaning_WithoutStart_ShouldNotCrash | startCleaning 없이 stopCleaning() 호출 시 크래시가 발생하지 않는지 확인 | Pass |
| UT-04 | StopCleaning_AfterStart_ClearsCleaningActive | stopCleaning() 호출 후 cleaningActive가 false인지 확인 | Pass |
| UT-05 | StopCleaning_AlsoClearsBoostActive | stopCleaning() 호출 시 boostActive도 함께 해제되는지 확인 (UC7) | Pass |
| UT-06 | PowerDown_WithoutPowerUp_ShouldNotCrash | powerUp 없이 powerDown() 호출 시 크래시가 발생하지 않는지 확인 | Pass |
| UT-07 | StartCleaning_Twice_IsIdempotent | startCleaning() 2회 호출해도 cleaningActive가 유지되는지 확인 | Pass |
| UT-08 | StopCleaning_Twice_IsIdempotent | stopCleaning() 2회 호출해도 크래시 없고 cleaningActive가 false인지 확인 | Pass |
| UT-09 | PowerUp_DoesNotActivateCleaning | powerUp() 호출 시 cleaningActive는 활성화되지 않는지 확인 | Pass |
| UT-10 | PowerDown_AfterPowerUp_ClearsBoostActive | powerUp() 후 powerDown() 호출 시 boostActive가 false인지 확인 | Pass |