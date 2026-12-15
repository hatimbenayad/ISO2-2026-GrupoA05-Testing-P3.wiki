# ISO2-2026-GrupoA05-Testing-P3: Smart Greenhouse Irrigation (ET.02.04)

Welcome to the official documentation wiki for **Problem 3 (`ET.02.04`: Agricultural Greenhouse Smart Irrigation)** of Software Engineering II (Academic Year 2026/27, UCLM ESI).

This repository forms part of **Delivery 2 (Theoretical Exercise 2 & Testing Practicum)**, executed by Group **A.05** under the **Independent Verification Rule** (*"Developers responsible for writing the code should not perform the testing"*).

---

## Responsibility & Rotational Matrix

| Stage | Scope & Deliverable | Assigned Pair | Members | Branch | Status |
| :--- | :--- | :---: | :--- | :---: | :---: |
| **Step 1** | **Program Implementation**<br>Sensor model, priority irrigation engine, enum modes, CLI | **Pair 3** | Berke Taha Özdemir (`@berquepica`)<br>Beyza Nur Balota (`@beyzabalota1`) | `develop` | Completed |
| **Step 2** | **Test Case Design (TW.02.01)**<br>Theory report `ISO2-2026-GrupoA05-Testing-P3.pdf` (Q1–Q10 + PICT + mutation analysis) | **Pair 1** | Hatim Ben Ayad (`@hatimbenayad`)<br>Felipe Dionisio (`@Felipe-Dionisio`) | PDF Report | Completed |
| **Step 3** | **JUnit 5 & JaCoCo Implementation**<br>Sections 6–9 of the test design (Each Choice, Pairwise, Decision Coverage, MC/DC) achieving $\ge 80\%$ line coverage | **Pair 2** | Mina Özdoğan (`@minaOZ`)<br>Ayça Görgülü (`@aycagorgulu0`) | `hotfix` | **Completed (95 tests, 96.88% Line / 100% Branch)** |

---

## Problem Specification (`ET.02.04` & `develop` Priority Chain)

1. **Sensor Validations (`SensorReading`):**
   - `soilMoisturePercentage`: finite `double` in `[0.0, 100.0]`
   - `ambientTemperatureCelsius`: finite `double` in `[-40.0, 60.0]`
   - `timeOfDay`: non-null `LocalTime`
   - `rainForecastedWithin24Hours`, `imminentRainForecasted`: booleans
   - Invalid readings or `evaluate(null)` throw `InvalidSensorReadingException`.
2. **Implemented Controller Priority (`IrrigationController.evaluate` on `develop`):**
   - `ambientTemperatureCelsius < 5.0` → `EMERGENCY_DRAINAGE`
   - Peak solar window `[12:00, 16:00]`: `moisture < 10.0` → `CRITICAL_WATERING`, else `POSTPONED_SOLAR_RADIATION`
   - `imminentRainForecasted == true` → `DO_NOT_WATER`
   - `moisture < 30.0` → `HEAVY_WATERING`
   - `moisture < 60.0` → `LIGHT_WATERING`
   - Otherwise → `STANDBY`
   - *(Note: Differences between `ET.02.04` thresholds and the `develop` implementation are documented in Section 10.3.3 / Table 22 of the Theory PDF.)*
3. **Decoupled UI (`cli.GreenhouseCLI`):**
   - Console prompt parser (`main(String[])`) catching `IllegalArgumentException` (including `InvalidSensorReadingException`, `NumberFormatException`) and `DateTimeParseException`.

---

## Package Layout (`es.uclm.esi.iso2.greenhouse`)

* **Production (`develop`):**
  * `InvalidSensorReadingException.java`
  * `IrrigationMode.java`
  * `SensorReading.java`
  * `IrrigationController.java`
  * `cli/GreenhouseCLI.java`
* **Tests (`hotfix`):**
  * `IrrigationControllerTest.java` (17 tests — MC/DC `MC01–MC16` (§9) + `EV05` `-40.0`, killing 18/18 mutants from the P3 PDF) — Mina
  * `IrrigationControllerEachChoiceTest.java` (33 tests — Each Choice `EC01–EC12` (Table 5) and `EV01–EV22` (Table 6), §6; `EV05` stays in `IrrigationControllerTest`) — Mina
  * `IrrigationControllerPairwiseTest.java` (20 tests — Pairwise `PA01–PA20` built with the class algorithm, §7; `PW01–PW12` is only the PICT cross-check) — Ayça
  * `IrrigationControllerDecisionCoverageTest.java` (11 tests — Decision Coverage `DC01–DC11` (Table 12), §8.1) — Ayça
  * `SensorReadingTest.java` (8 tests — `EQ01–EQ02`, `EQ04–EQ09` `equals`/`hashCode` contract including `rainForecastedWithin24Hours`) — Ayça
  * `cli/GreenhouseCLITest.java` (6 tests — `CL1–CL5` redirected stdin/stdout/stderr cases + early-EOF `NoSuchElementException` defect test) — Ayça

---

## Step 2 Deliverable — Theory PDF

* **Report File:** [`docs/ISO2-2026-GrupoA05-Testing-P3.pdf`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3/blob/hotfix/docs/ISO2-2026-GrupoA05-Testing-P3.pdf)
* **Authors:** Pair 1 — Hatim Ben Ayad (Q1–Q5) & Felipe Dionisio (Q6–Q10) (verified against `develop` commit `ddab303`, 18 mutants analyzed, 18/18 killed by `MC01–MC16 + EV05`).

---

## Step 3 Verification Results (`hotfix` — Surefire & JaCoCo)

Executed via `mvn clean verify` on branch `hotfix` (commit `3b32e07`, JUnit Jupiter `5.10.2`, JaCoCo `0.8.12`, minimum line coverage gate `80%`):

* **Tests Run:** **95 tests** (`0` failures, `0` errors, `0` skipped)
* **Build Status:** **BUILD SUCCESS** (`All coverage checks have been met.`)

| Class | Instructions Covered | Branches Covered | Lines Covered | Methods Covered |
| :--- | :---: | :---: | :---: | :---: |
| `IrrigationController` | 71 / 71 (**100%**) | 18 / 18 (**100%**) | 20 / 20 (**100%**) | 4 / 4 (**100%**) |
| `GreenhouseCLI` | 110 / 110 (**100%**) | 4 / 4 (**100%**) | 30 / 30 (**100%**) | 4 / 4 (**100%**) |
| `SensorReading` | 150 / 166 (**90.36%**) | 28 / 28 (**100%**) | 26 / 28 (**92.86%**) | 7 / 9 (77.78%) |
| `IrrigationMode` | 86 / 89 (**96.63%**) | — | 15 / 16 (**93.75%**) | 4 / 5 (80.00%) |
| `InvalidSensorReadingException` | 4 / 4 (**100%**) | — | 2 / 2 (**100%**) | 1 / 1 (**100%**) |
| **Total Bundle** | **421 / 440 (95.68%)** | **50 / 50 (100%)** | **93 / 96 (96.88%)** | **20 / 23 (86.96%)** |

---

## Project Cross-Links

* **Main Group Repository:** [hatimbenayad/2026-ISO2-A.05](https://github.com/hatimbenayad/2026-ISO2-A.05)
* **Main Wiki (`Testing Part`):** [Group A.05 Testing Part](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Home#testing-part) · [Test Reports](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Test-Reports)
* **Sibling Repositories:** [Testing-P1 (Parking)](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P1) · [Testing-P2 (Scholarships)](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2)