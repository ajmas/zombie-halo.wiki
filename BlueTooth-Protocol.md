# Bluetooth Protocol

## Basics

## Speed

## Time

## Navigation

## Elapsed Time

## Distance

## Light

---

## Draft

| Command               | byte sequence  |
|-----------------------|--------|
| navOff                | 1, 3   |
| frontlight            | 1, 4   |
| progress              | 1, 5   |
| progressOff           | 1, 6   |
| notif                 | 1, 7   |
| notif_off             | 1, 8   |
| hb                    | 1, 9   |
| hbOff                 | 1, 10  |
| compass               | 1, 11  |
| compassOff            | 1, 12  |
| disconnect            | 1, 13  |
| animOff               | 1, 14  |
| setBrightness         | 1, 15  |
| frontlightSettings    | 1, 16  |
| navAngle              | 1, 17  |
| speedometer           | 1, 18  |
| speedometerOff        | 1, 19  |
| roundabout            | 1, 20  |
| lowBat                | 1, 21  |
| nav_pointer           | 1, 22  |
| nav_pointer_off       | 1, 23  |
| nav_pointer_standby   | 1, 24  |
| demo                  | 1, 25  |
| speedometer_intro     | 1, 26  |
| fitness_intro         | 1, 27  |
| clock                 | 1, 28  |
| clock_off             | 1, 29  |
| front_external_toggle | 1, 30  |
| show_state_of_charger | 1, 31  |
| turn_by_turn_intro    | 1, 32  |
| pointer_with_intro    | 1, 33  |
| roundabout_oled       | 1, 34  |
| carousel              | 1, 35  |
| carousel_position     | 1, 36  |
| touch_onboarding      | 1, 37  |
| play                  | 2, 0   |
| stop                  | 2, 1   |
| touch_sounds          | 2, 2   |
| report                | 3, 0   |
| getSeed               | 3, 1   |
| arm                   | 3, 2   |
| setConfig             | 3, 3   |
| enterBootloader       | 4, 0   |
| getState              | 4, 1   |
| setName               | 4, 2   |
| compassCalibrate      | 4, 3   |
| shutdown              | 4, 4   |
| getSerial             | 4, 5   |
| deviceStmDfuCrc       | 4, 7   |
| deviceStmDfuData      | 4, 8   |
| deviceStmDfuInstall   | 4, 9   |
| forceInstallGolden    | 4, 10  |
| localization          | 4, 6   |
| getVersions           | 0, 0   |
| getPeriphPubKey       | 0, 1   |
| setCentralPubKey      | 0, 2   |
| authenticate          | 0, 3   |
| setPassword           | 0, 4   |
| touchTest             | -14, 0 |

