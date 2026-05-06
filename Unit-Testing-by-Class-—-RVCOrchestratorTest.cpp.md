## 테스트 파일: `RVCOrchestratorTest.cpp`

### UC1: powerOn()

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-01 | UC1_PowerOn_ExactOutputFormat | powerOn() 출력 형식이 "[RVC] 시스템 준비 완료!\n"인지 확인 | Pass |
| UT-02 | UC1_PowerOn_MotorHardwareNotCalled | powerOn() 시 motor 하드웨어가 호출되지 않는지 확인 | Pass |
| UT-03 | UC1_PowerOn_CleanerHardwareNotCalled | powerOn() 시 cleaner 하드웨어가 호출되지 않는지 확인 | Pass |
| UT-04 | UC1_PowerOn_NoErrorOutput | powerOn() 시 에러 출력이 발생하지 않는지 확인 | Pass |

### UC2: performCleaning()

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-05 | UC2_PerformCleaning_StartsCleaningAndMovesForward | performCleaning() 호출 시 startCleaning과 moveForward가 호출되는지 확인 | Pass |
| UT-06 | UC2_PerformCleaning_DoesNotImmediatelyStopMotor | performCleaning() 호출 시 stopMoving이 즉시 호출되지 않는지 확인 | Pass |
| UT-07 | UC2_PerformCleaning_DoesNotImmediatelyStopCleaning | performCleaning() 호출 시 stopCleaning이 즉시 호출되지 않는지 확인 | Pass |

### UC3: detectObstacle()

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-08 | UC3_DetectObstacle_LeftFree_StopsAndTurnsLeft | 왼쪽 비어 있을 때 stopCleaning·stopMoving·turnLeft가 모두 호출되는지 확인 | Pass |
| UT-09 | UC3_DetectObstacle_LeftBlocked_TurnsRightNotLeft | 왼쪽 막힘·오른쪽 비어 있을 때 turnRight가 호출되고 turnLeft는 미호출인지 확인 | Pass |
| UT-10 | UC3_DetectObstacle_BothBlocked_BackwardOnlyNoTurn | 양쪽 모두 막혔을 때 backward만 호출되고 turn은 호출되지 않는지 확인 | Pass |
| UT-11 | UC3_DetectObstacle_ProducesNoDisplayOutput | detectObstacle() 호출 시 display 출력이 없는지 확인 | Pass |

### UC4: turnLeft()

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-12 | UC4_TurnLeft_CallsMotorTurnLeft | turnLeft() 호출 시 motor.turnLeft가 호출되는지 확인 | Pass |
| UT-13 | UC4_TurnLeft_DoesNotCallTurnRight | turnLeft() 호출 시 turnRight는 호출되지 않는지 확인 | Pass |
| UT-14 | UC4_TurnLeft_DoesNotCallBackward | turnLeft() 호출 시 backward는 호출되지 않는지 확인 | Pass |
| UT-15 | UC4_TurnLeft_DoesNotCallStopMoving | turnLeft() 호출 시 stopMoving은 호출되지 않는지 확인 | Pass |

### UC5: turnRight()

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-16 | UC5_TurnRight_CallsMotorTurnRight | turnRight() 호출 시 motor.turnRight가 호출되는지 확인 | Pass |
| UT-17 | UC5_TurnRight_DoesNotCallTurnLeft | turnRight() 호출 시 turnLeft는 호출되지 않는지 확인 | Pass |
| UT-18 | UC5_TurnRight_DoesNotCallBackward | turnRight() 호출 시 backward는 호출되지 않는지 확인 | Pass |
| UT-19 | UC5_TurnRight_DoesNotCallStopMoving | turnRight() 호출 시 stopMoving은 호출되지 않는지 확인 | Pass |

### UC6: backwardAndTurn()

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-20 | UC6_BackwardAndTurn_LeftFree_BackwardThenTurnLeft | 왼쪽 비어 있을 때 backward·turnLeft 순서로 호출되고 callCount가 2인지 확인 | Pass |
| UT-21 | UC6_BackwardAndTurn_LeftBlocked_CallsBackwardThenTurnRight | 왼쪽 막힘·오른쪽 비어 있을 때 backward·turnRight가 호출되는지 확인 | Pass |
| UT-22 | UC6_BackwardAndTurn_BothBlocked_OnlyBackwardCalled | 양쪽 모두 막혔을 때 backward만 호출되고 turn은 미호출인지 확인 (fail-safe) | Pass |
| UT-23 | UC6_BackwardAndTurn_CleanerNotCalled | backwardAndTurn() 호출 시 cleaner가 호출되지 않는지 확인 | Pass |
| UT-24 | UC6_BackwardAndTurn_ProducesNoDisplayOutput | backwardAndTurn() 호출 시 display 출력이 없는지 확인 | Pass |

### UC7: performBoostCleaning()

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-25 | UC7_PerformBoostCleaning_NormalState_CallsPowerUp | NORMAL 상태에서 performBoostCleaning() 호출 시 powerUp이 호출되는지 확인 | Pass |
| UT-26 | UC7_PerformBoostCleaning_DoesNotCallStopCleaning | performBoostCleaning() 호출 시 stopCleaning이 호출되지 않는지 확인 | Pass |
| UT-27 | UC7_PerformBoostCleaning_DoesNotMoveMotor | performBoostCleaning() 호출 시 motor 동작이 발생하지 않는지 확인 | Pass |

### UC8: powerOff()

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-28 | UC8_PowerOff_ExactOutputFormat | powerOff() 출력 형식이 "[RVC] 시스템 종료 중...\n"인지 확인 | Pass |
| UT-29 | UC8_PowerOff_CallsStopMoving | powerOff() 호출 시 motor.stopMoving이 호출되는지 확인 | Pass |
| UT-30 | UC8_PowerOff_CallsStopCleaning | powerOff() 호출 시 cleaner.stopCleaning이 호출되는지 확인 | Pass |
| UT-31 | UC8_PowerOff_DoesNotCallStartCleaning | powerOff() 호출 시 startCleaning은 호출되지 않는지 확인 | Pass |

### UC9: notifyError()

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-32 | UC9_NotifyError_MotorError_ExactOutput | MOTOR_ERROR 전달 시 출력 형식이 "[ERROR] MOTOR_ERROR\n"인지 확인 | Pass |
| UT-33 | UC9_NotifyError_CallsStopMoving | notifyError() 호출 시 motor.stopMoving이 호출되는지 확인 | Pass |
| UT-34 | UC9_NotifyError_CallsStopCleaning | notifyError() 호출 시 cleaner.stopCleaning이 호출되는지 확인 | Pass |
| UT-35 | UC9_NotifyError_OutputDoesNotContainRVCPrefix | notifyError() 출력에 "[RVC]" 접두사가 포함되지 않는지 확인 | Pass |
| UT-36 | UC9_NotifyError_DoesNotCallStartCleaning | notifyError() 호출 시 startCleaning은 호출되지 않는지 확인 | Pass |