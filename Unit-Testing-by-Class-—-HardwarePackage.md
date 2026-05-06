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

## 테스트 파일: `SensorTest.cpp`

| TestNum | TestName | TestDescription | Pass/Fail |
|---------|----------|-----------------|-----------|
| UT-01 | Constructor_DefaultIsDetectedFalse | 생성 직후 isDetected 기본값이 false인지 확인 | Pass |
| UT-02 | RequestStatus_ReturnsCurrentState | requestStatus()가 현재 상태를 반환하는지 확인 | Pass |
| UT-03 | RequestStatus_DoesNotModifyState | requestStatus() 호출 후 상태가 변경되지 않는지 확인 | Pass |
| UT-04 | GetIsDetected_ReturnsCurrentState | getIsDetected()가 현재 상태를 반환하는지 확인 | Pass |