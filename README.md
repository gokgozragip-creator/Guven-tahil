# GÜVEN-TAHIL v10
## Physics-Based Grain Storage Volume and Mass Balance Demonstration Model

**GÜVEN-TAHIL** is an open, auditable and testable demonstration model developed to examine volume calculations and mass balance in grain storage systems.

### Current capabilities

- Cylindrical and rectangular storage geometries
- Flat-surface and conical-top grain pile configurations
- Grain pile volume calculations
- Average and peak height distinction
- Pile angle and moisture-density relationship
- Temperature and settlement/compaction effects
- Separation of wet mass, dry matter and water mass
- Initial stock, inflow and outflow accounting
- Physical boundary and invalid geometry checks

### Internal testing

The model's internal consistency is checked using **54 automated unit tests**.

### Model status and limitations

**UNCALIBRATED / SYNTHETIC_DEMO**

The model has not yet been calibrated against real storage facility data. Density, moisture-density coefficient, temperature multiplier and settlement coefficient are assumptions awaiting empirical calibration.

The current version does not include:

- Sensor integration
- Anomaly detection
- Economic loss estimation
- Dry matter loss modeling
- Measurement uncertainty, confidence intervals or error propagation

Dry matter loss is currently assumed to be 0 kg. Differences between geometric mass estimates and mass-balance results are reported as model inconsistencies; they are not automatically corrected and do not establish theft or confirmed product loss.

### Research and collaboration

GÜVEN-TAHIL v10 provides a foundation for pilot calibration studies using real storage facility data, including density, moisture, temperature, settlement and stock movement records.

Researchers, institutions and grain storage operators interested in pilot calibration and validation studies are welcome to collaborate.

### Version

- Version: 10
- Status: Demonstration model
- Calibration: Pending
- Test suite: 54 automated unit tests

---

**GÜVEN-TAHIL — Transparent physical modeling for grain storage calculations.**
