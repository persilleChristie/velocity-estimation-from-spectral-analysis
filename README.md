Velocity Estimation from Noisy Signals using Spectral Analysis

This project demonstrates how to estimate the velocity of a moving object from noisy time-series data using signal processing techniques.

Overview
- Simulates motion of a projectile
- Generates a time-varying signal using a Doppler-inspired model
- Applies Short-Time Fourier Transform (STFT)
- Extracts frequency over time
- Estimates velocity from spectral features

Key Concepts
- Time-frequency analysis (STFT)
- Frequency estimation from noisy data
- Resolution tradeoffs (time vs frequency)

Results
- The estimated velocity closely follows the ground truth, with small deviations due to noise and spectral resolution limits.

Takeaways
- Frequency resolution strongly affects estimation accuracy
- Simpler estimators can outperform more complex ones under noise
- Model scaling is important for observability