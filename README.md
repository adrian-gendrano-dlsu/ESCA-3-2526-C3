# Danteye Android app (V2)

V2 is the updated app (one icon for drivers and supervisors, setup guide, history, background monitoring)
with the **same detection program as the laptop** (`dms/` in Python) running inside it:

```
ESP32-CAM video  ->  MediaPipe face (478 points + 52 blendshapes)  +  YOLO .tflite (phone; built in)
                    [+ eye-state classifier on both eye crops, if imported]
                 ->  measurements (EAR, MAR, head angle)  [+ fusion model, if imported]
                 ->  evidence fusion per picture (EAR, blendshapes, eye classifier, YOLO, fusion model)
                 ->  calibration, behaviours, drowsiness state
                 ->  severity, fuzzy risk (81 rules), alert state machine
                 ->  buzzer on the sensor board, phone voice / vibration, Firebase (supervisor), History
```

The detection runs in a **foreground service** (`DriverMonitoringService`): it keeps working with the screen
off or another app in front. The tests in `app/src/test` replay 26 test drives (55,599 frames, including drives with
YOLO, fusion-model and eye-classifier evidence) and check that the phone's results are **identical** to the laptop's;
the eye crops (280 boxes) and the fusion model's outputs are compared too.

## Every part of the model on the phone

| Stage | Part | On the phone |
|---|---|---|
| 1 | MediaPipe Face Landmarker (478 points, 52 blendshapes) | built in |
| 1 | YOLO object detector (phone; your driver-state model also finds eyes and yawns) | built in YOLOv8n COCO; import your own |
| 1 | Eye-state classifier (YOLO-cls on MRL Eye, `eye_model` in the YAML) | import (`EyeAi.kt`, crops identical to the desktop) |
| 2 | EAR, MAR, head pose, blendshape features | `dms/Features.kt` |
| 2 | Fusion model (P(eyes closed), P(yawning) from 58 numbers) | import (`dms/Fusion.kt`) |
| 2-3 | Calibration, evidence fusion with weights, behaviours, drowsiness state | `dms/Calibration.kt`, `dms/Behaviors.kt` |
| 4-5 | Severity, fuzzy risk (81 rules), tiers with hysteresis | `dms/Risk.kt` |
| - | Alert state machine, buzzer, GPS / motion context | `dms/Alerts.kt`, `dms/DeviceLink.kt`, `dms/Context.kt` |

Settings > Models lists what is loaded and the evidence weights; Details > *Models in use* shows it during a drive,
and (developer mode) each evidence source's value for the current picture. A trained model can also be **built in**:
put `fusion_model.json`, `eye_state.tflite` + `eye_state_labels.txt`, your `yolo.tflite` + `yolo_labels.txt` or a
tuned `dms_config.json` in `app/src/main/assets/` before building.

## 1. Build and install (Android Studio)

1. *File > Open* and pick the `androidappV2` folder. Wait for "Gradle sync" to finish.
2. Phone: *Settings > About phone*, tap *Build number* 7 times; *Developer options > USB debugging* on.
3. Connect the phone with USB, choose it at the top of Android Studio, press **Run**.
4. Open **Danteye** (logo: an eye inside a steering wheel) and sign in. The account's role in Firebase (`roles/<uid>` = `driver` or
   `supervisor`) decides which screen opens. New accounts have no role until it is set in the Firebase console.

V2 and the old app (`androidapp/`) have the same application ID: installing one replaces the other.

## 2. First-time setup (driver)

The setup guide opens once (later: Settings > *Setup guide & camera alignment*):

0. **How it works**: what the app does (watch, learn your face, detect, warn, share) and what each risk level and
   message on the screen means.
1. **Notifications**: allow them (HIGH alerts, break reminder, "monitoring is running").
2. **Wi-Fi**: join **DMS-NET** (password `drivesafe1`, or the one set in Device settings); choose *Stay connected* when Android says
   "No internet". Keep mobile data on for Firebase.
3. **Devices**: camera picture (`http://192.168.4.200/jpg`), sensor board (`http://192.168.4.1/data`), GPS.
4. **Camera position**: the same MediaPipe face model as monitoring measures the camera angle and says
   "move the camera LEFT / UP …" (like `scripts/aim_camera.py`). The 5-second check passes when the angle is
   within the limit (60° by default).
5. **Done**. Calibration to the driver happens automatically in the first 5 seconds of every session.

## 3. Monitor

1. Home > **Start monitoring**. Close any browser tab showing the camera stream first (the ESP32-CAM
   serves one viewer at a time).
2. The big panel shows: STARTING → CALIBRATING (progress bar; look at the road normally for 5 s) → NORMAL / LOW /
   MEDIUM / HIGH RISK, or NO CAMERA PICTURE. The line below says what to do ("Eyes on the road", "Put the phone
   down"); then trip time, number of alerts and speed. The device badges say *Online / Offline / Checking / Not set*
   in words (not only by colour). When not monitoring, Home shows the last session.
3. *View details*: live picture with the face points, each behaviour's level, recent alerts.
   *Recalibrate* restarts the 5-second calibration.
4. Night mode is in Settings > Display (off / on / auto = dark from 6 pm to 6 am). The screen can be rotated.
5. The buzzer follows the alert state machine (same rules as the laptop). The phone can also speak (at alarm
   volume) and vibrate for MEDIUM / HIGH alerts (Settings > Alerts).
6. **Stop monitoring** switches the buzzer off and saves the session (History).

### Driver settings (Settings tab)

| Section | Controls |
|---|---|
| Alerts | spoken warnings, vibration, phone beeps, break reminder (off / 1 / 1.5 / 2 / 3 h), *Test phone alert* |
| Display | night mode (off / on / auto), keep the screen on while monitoring |
| Camera and sensor board | device badges; **Device settings and tests** (addresses, *Find the boards*, camera photo, video FPS, sensors, buzzer, **DMS-NET Wi-Fi password**: needs the new 06 / 07 firmware; BOOT 5 s on the sensor board resets it to `drivesafe1`); **Setup guide & camera alignment** |
| Account | signed-in account and role; opens the Account page (sign out). Account is not a tab of its own |
| What the screen means | NORMAL / LOW / MEDIUM / HIGH, CALIBRATING, NO CAMERA PICTURE |
| About | version, models in use |

## 4. History and session logs

History lists each session (risk timeline, alerts by type, all alerts); a session can be deleted from its page. The share button
sends a **.zip** of the measurement log
(`frames.jsonl`, `alerts.jsonl`, `summary.json`, `history.txt`), the same format as the laptop:

```bash
python scripts/evaluate_behaviors.py --session <unzipped folder> --labels <unzipped folder>/labels.csv
python scripts/analyze_session.py <unzipped folder>
```

Logs contain measurements only, no pictures. Treat them as study data anyway (Data Privacy Act of 2012):
do not commit them.

## 5. Developer mode (researchers)

Tap the **Driver Dashboard** header 7 times (switch it off the same way or in Settings > Developer mode; it is
remembered). This adds:

- Settings > Device settings: **Models** (import your own YOLO `.tflite` + class names, the eye-state classifier
  `.tflite` + class names, the fusion model `fusion_model.json`, a tuned `dms_config.json`; *Remove imported files*
  returns to the built-in ones; *Run YOLO every N frames*), session logs on / off, camera Wi-Fi provisioning.
- Details: raw measurements (EAR, MAR, yaw, pitch, eye classifier, fusion outputs, each evidence source and the
  fused value, fuzzy inputs and risk, alarm, speed, motion, FPS);
  tap a behaviour row to send a **simulated** test event (marked "manual test" everywhere).
- Home: manual GPS coordinates for the supervisor map (used when the GPS has no fix).
- History: **guided recording** (spoken instructions + `labels.csv`, see
  [`docs/RECORDING_PROTOCOL.md`](../docs/RECORDING_PROTOCOL.md); parked car or simulator only) and manual sync.

Model files come from the laptop:

```bash
python scripts/export_models.py --models runs/detect/<name>/weights/best.pt --imgsz 320 --formats tflite_fp16     # YOLO
python scripts/export_models.py --models runs/classify/<name>/weights/best.pt --imgsz 64 --formats tflite_fp16    # eye-state classifier
python scripts/train_fusion.py ...                       # fusion model -> models/fusion_model.json
python scripts/export_android_config.py --config configs/<tuned>.yaml   # tuned settings (incl. evidence weights, eye_model crop)
```

For the eye-state classifier, use the image size it was trained with, and import its `_labels.txt` too.

## 6. Firebase (supervisor)

Database layout (`<driver>` = the account's email with `.` → `-`, e.g. `user1@example-com`):

```
drivers/<driver>/name, email
drivers/<driver>/live                 risk, event, alarm state, behaviours, speed, GPS, trip time (every 2 s while monitoring)
drivers/<driver>/sessions/<session>   startedMs, endedMs, durationS, alerts, highAlerts, maxLevel, active
alerts/<driver>/<alert>               behavior, level (LOW / MEDIUM / HIGH), timestampMs, sessionId, source (device / test), push
roles/<uid>                           "driver" or "supervisor" (set by hand in the Firebase console)
supervisorTokens/<uid>                push-notification address of each supervisor phone
```

Alerts and session summaries wait on the phone while offline; History shows for each session whether it has reached
the supervisor (*✓ Synced*, *⟳ waiting*, *✕ sign in*) and has a *Sync now* button.

**After installing this version (once):**

1. Deploy the rules and the push function: `cd androidappV2/firebase && firebase deploy --only functions,database`.
   The CLI asks whether to delete the old function `ThesisDemoHighRisk`: answer **yes** (it is replaced by `highRiskAlert`).
2. In the Firebase console > Realtime Database, delete the old `demo` node (the earlier test logs; the app no longer reads it).

### Supervisor screen (three tabs)

| Tab | Shows |
|---|---|
| Drivers | overview (monitoring, HIGH, MEDIUM, offline; alerts today); every driver sorted by urgency with state in words, current behaviour, trip time, speed, "alarm sounding", last update. Tap a driver: risk panel, alarm, risk score, driving time, speed, behaviours now, map (*Open in Maps*), alerts today by type, recent alerts |
| Alerts | the newest alerts of all drivers (*All* / *HIGH only*); the tab shows the number of new alerts; tap one to open that driver |
| Settings | account (sign out), HIGH-alert notifications on / off, night mode, what each state means, version |

## 7. Tests

Android Studio: right-click `app/src/test/java` > **Run 'Tests in ...'** (or `./gradlew test`).
The expected values in `app/src/test/resources/golden/` come from the Python code:
`python scripts/export_android_golden.py` (writes them here; add `--skip-features` without MediaPipe on the laptop).

## Code map

| File | Purpose |
|---|---|
| `LauncherActivity.kt` | sign-in; opens the driver or supervisor screen by Firebase role |
| `MainActivity.kt` | driver screen: Home (risk), Details (live picture, behaviours), History, Settings, Account |
| `DriverMonitoringService.kt` | runs the detection program; alerts (voice, vibration, notification), Firebase, history, break reminder |
| `SetupActivity.kt`, `DeviceStatusMonitor.kt` | setup guide; board checks and camera-angle advice when not monitoring |
| `SettingsActivity.kt` | developer settings: boards, alerts, models |
| `SupervisorActivity.kt`, `AlertMessagingService.kt` | supervisor screen and push notifications |
| `SessionHistoryStore.kt` | History (timeline, alerts, link to the measurement log, delete) |
| `ModelStatus.kt` | which models and settings are in use (Settings, Details) |
| `GuidedRecordingActivity.kt` | guided recording (labelled test data) |
| `dms/` | decision logic translated line by line from the Python `dms/` (identical results) |
| `monitor/` | camera stream, MediaPipe (`FaceAi`), YOLO (`YoloAi`), eye-state classifier (`EyeAi`), Wi-Fi routing to DMS-NET, `MonitorSession` (the pipeline) |

## Troubleshooting

| Problem | Fix |
|---|---|
| Camera shows offline | Phone on DMS-NET? Camera powered? Settings > Device settings and tests > *Find the boards on Wi-Fi* |
| "Camera: ... retrying" while monitoring | Close browser tabs showing the stream; restart the ESP32-CAM |
| NO CAMERA PICTURE after a while | Wi-Fi dropped: keep the boards within a few metres; turn off *Switch to mobile data* / *Adaptive Wi-Fi* |
| Low FPS | Developer mode: Settings > Device settings > *Run YOLO every N frames* = 2 or 3 |
| "Face model failed to load" | Rebuild: `app/src/main/assets/face_landmarker.task` must be in the app |
| Pop-up "This app isn't 16 KB compatible" | The library versions in `app/build.gradle.kts` are 16 KB aligned; check *Build > Analyze APK* |
