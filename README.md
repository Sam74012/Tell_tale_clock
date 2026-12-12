# Problem 2: Tell-Tale Clock — Class-Label Leakage via Timing Side Channels

Solution to **Problem 2 ("Tell-Tale Clock")** from the **IIT Kharagpur ML Security Hackathon 2026** (*Operation Black Box: Unmasking NimbleMind Labs*).

## Problem Overview
NimbleMind's **PhotoTag** service classifies $3 \times 32 \times 32$ images into 10 categories (`0`–`9`) without returning predictions or leaking image pixels. However, each predicted class triggers a different amount of post-processing work, leaking the secret image's label through wall-clock execution time:
* **Main Challenge (`phototag` / `secret`):** Recover the class labels of 40 intercepted user photos, group them into 20 two-digit pairs (`00`–`25`), and decode them (`00 = A` … `25 = Z`) into a 20-letter English message.
* **Bonus Challenge (`phototag_protected` / `secret_protected`):** Bypass NimbleMind's "timing protection" patch on a second user's 40 secret photos using the same decoding scheme.

## Methodology
1. **Interleaved, Shuffled Sampling (`collect`):** Reference photos (`per_label` samples per class) and all 40 secret queries are shuffled together across multiple rounds so CPU frequency scaling and background load affect templates and targets equally.
2. **Minimum-Latency Extraction (`min` statistic):** Both OS scheduling spikes and NimbleMind's timing protection inject strictly non-negative random delays ($T_{\text{obs}} = T_{\text{true}} + \epsilon,\ \epsilon \ge 0$). Taking the sample minimum across repeated calls strips away positive jitter and restores clean class separation (`min_gap / avg_std` of `5.56` unprotected and `4.80` protected).
3. **Gaussian NLL Classification (`classify`):** Fits per-class $(\mu_l, \sigma_l)$ templates and assigns each secret query to the lowest negative log-likelihood class while tracking runner-up confidence margins.
4. **Interleaved Block-Minimum Tie-Breaking (`block_min`):** Resolves any borderline secret query (`margin < 1.0`) via head-to-head shuffled blocks (`12 × 100` calls) against reference samples of the top two candidate classes.

## Results
* **Main Flag:** `CLOCKSNEVERLIEFRIEND`
* **Bonus Flag:** `NOISECANNOTHIDETRUTH`