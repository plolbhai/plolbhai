# Bilal Syed

Test and ML engineer at Apple. Electrical engineer by training.

Most of my job is turning noisy data (parametric, audio, images) into a decision: which unit to sample, which tester to trust, which piece of hardware we can stop building. On the side I do the same thing for stocks. A quant portfolio I built from scratch, checked the way I'd check a test program before it ships.

### What I work on

- **Test and measurement.** SMT/FATP test operations, GR&R, SPC, Cpk, FMEA, HIL/SIL validation.
- **ML on real signals.** CNN and U-Net models on image and acoustic data to denoise, catch outliers, and cut hardware out of the line.
- **Automation and controls.** PLC (Allen-Bradley, Siemens), Ignition HMI, Fanuc robots, servo motion control.
- **Quant research.** Walk-forward and CPCV evaluation, Deflated Sharpe, PBO, point-in-time universes.

### s7onks

Live at [s7onks.com](https://www.s7onks.com). A quant equity system I build solo. FastAPI research pipeline behind a published site.

- Evaluation before anything else. Walk-forward, Combinatorial Purged Cross-Validation, Deflated Sharpe, and Probability of Backtest Overfitting. If it can't survive that, it doesn't ship.
- No survivor bias. Point-in-time S&P 500 membership, embargoed folds so nothing leaks across the train/test line.
- Quantitative signals only. Momentum, regime, risk-controlled construction. No sentiment, no news.
- iOS companion app in Swift.

### Work

**Apple**, Test Engineer, Product Operations. 2022 to now.
- Trained a flare-detection model on an SFR image set. 99% detection at a 0.6% over-flag rate, which let us pull a dedicated test station off the line.
- Used a U-Net denoiser to lift low-noise-floor test capability and set a new sampling standard for sensitive AirPods measurements.
- Moved optical distortion calibration from per-unit to a single global method.

**Tesla**, Test / Equipment Engineer. 2019 to 2022.
- Kept 24/7 mass-production test systems running for Powerwall, Megapack, and vehicle boards at under 30% GR&R and over 1.33 Cpk.
- Wrote Python plus Siemens-API outlier detection to quarantine out-of-spec tooling and cut scrap.

### Stack

`Python` · `SQL` · `MATLAB` · `JMP` · `FastAPI` · `Swift` · PLC (AB / Siemens) · Ignition · Fanuc

### Reach me

- [bilalasyed@gmail.com](mailto:bilalasyed@gmail.com)
- [linkedin.com/in/bilalalisyed](https://linkedin.com/in/bilalalisyed)
