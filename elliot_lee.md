# Elliot Lee – NanoPitch Results

## Baseline (default settings)

### Offline
- VAD Acc: 86.6%
- RPA: 91.6%
- RCA: 92.0%
- Gross: 8.4%

### Realtime
- VAD Acc: 86.6%
- RPA: 89.7%
- RCA: 90.0%
- Gross: 10.3%

---

## Experiment 1 – augment_mel_batch

I implemented `augment_mel_batch` so training mixes clean vocals with noise using random SNR in log-mel space.

### Offline
- VAD Acc: 93.8%
- RPA: 94.0%
- RCA: 94.2%
- Gross: 6.0%

### Realtime
- VAD Acc: 93.8%
- RPA: 91.7%
- RCA: 92.0%
- Gross: 8.3%

---

## Experiment 2 – augment_mel_batch + wider SNR range (-10 to 30)

I expanded the SNR range to [-10, 30], exposing the model to both very noisy and very clean training conditions.

### Offline
- VAD Acc: 94.7%
- RPA: 94.2%
- RCA: 94.3%
- Gross: 5.8%

### Realtime
- VAD Acc: 94.7%
- RPA: 91.8%
- RCA: 92.2%
- Gross: 8.2%

---

## Summary

The baseline model performed reasonably well, but implementing `augment_mel_batch` significantly improved performance across all metrics. In particular, it greatly improved robustness in noisy conditions such as -5 dB, increasing pitch accuracy and reducing gross pitch error.

Expanding the SNR range to [-10, 30] further improved overall performance slightly, especially in offline metrics, while maintaining strong realtime performance. This suggests that exposing the model to a wider range of noise conditions can improve general robustness without harming accuracy.