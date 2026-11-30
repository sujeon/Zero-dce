# Zero-DCE 개선 C안 (영상처리 기말 발표)

저조도 영상 개선 모델 **Zero-DCE** (Li et al., CVPR 2020)에 다음 두 가지 개선을 적용해 효과를 비교한 실험입니다.

- **C-1 데이터 증강**: 밝기/대비/감마/노이즈/크롭/flip
- **C-2 CBAM 어텐션**: DCE-Net 중간 층에 채널·공간 어텐션 삽입

## 폴더 구조

```
v1/   zero_dce_c_v1.ipynb      4개 실험 (baseline, c1, c2, c1c2), 시드 1개
      results/                 results_table.csv, results_per_run.csv, curves.png, compare/*.png
v2/   zero_dce_c_v2.ipynb      v1 결과를 바탕으로 원인 분리 + 3시드 통계 검증
      results/                 results_table.csv, results_per_run.csv, results_per_image.csv,
                               compare_delta_c2_sp3k_s0.csv, delta_psnr.png, curves.png, compare/
slides/ 발표용 결과 슬라이드 (v1, v2)
```

## 실험 조건 (공통)

| 항목 | 값 |
|---|---|
| 데이터 | LOL (our485 중 85장 검증, 나머지 학습 / eval15 테스트) |
| 학습 | 비지도(low 영상만 사용), 30 epoch, batch 8, Adam lr 1e-4, 입력 256x256 |
| 손실 | spa 1, exp 10, col 5, tv 200 (공식 Zero-DCE 가중치) |
| 지표 | PSNR, SSIM, NIQE, 파라미터 수, 추론 시간 |

## 결과 요약

**v1 (시드 0, 4개 실험)** — C-1, C-2 모두 PSNR 이득 없음

| 실험 | PSNR | SSIM | NIQE | Params | Time(ms) |
|---|---|---|---|---|---|
| baseline | 18.35 | 0.5709 | 7.877 | 79,416 | 15.9 |
| c1 | 17.61 | 0.5760 | 7.758 | 79,416 | 16.1 |
| c2 | 16.68 | 0.5460 | 7.914 | 80,718 | 40.7 |
| c1c2 | 16.51 | 0.5279 | 8.015 | 80,718 | 40.5 |

**v2 (시드 3개, 평균±표준편차, 마지막 5 epoch 가중치 평균으로 평가)**

| 실험 | PSNR | ΔPSNR (vs baseline) | p(시드) |
|---|---|---|---|
| baseline | 15.11 ± 0.28 | – | – |
| c1_mild | 13.77 ± 0.27 | -1.33 | 0.009 |
| c1_noise | 14.88 ± 0.20 | -0.23 | 0.048 |
| c1_geo | 14.98 ± 0.20 | -0.13 | 0.324 |
| c1_gamma | 14.46 ± 0.34 | -0.65 | 0.045 |
| c2_conv3 | 16.00 ± 0.41 | +0.89 | 0.151 |
| c2_ch | 15.74 ± 0.47 | +0.63 | 0.285 |
| c2_sp3k | 15.76 ± 0.41 | +0.65 | 0.231 |

- C-1 증강은 약하게 줄여도 PSNR이 오히려 떨어졌습니다 (Exposure 손실의 목표 밝기와 입력 분포 변화가 충돌했을 가능성).
- 경량 CBAM(C-2)은 PSNR이 +0.6~0.9 dB 오르는 경향이 있으나 시드 3개 기준 통계적으로 유의하지 않습니다(p > 0.05). 추론 시간은 15ms → 27~39ms로 늘었습니다.
- v1과 v2는 최종 모델 선택 규칙이 달라(v1: best 검증 epoch, v2: 마지막 5 epoch 평균) baseline PSNR(18.35 vs 15.11)을 직접 비교할 수 없습니다.

자세한 표는 각 `results/results_table.csv`를 참고하세요.

## Colab 실행 방법

1. [LOL 데이터셋](https://daooshee.github.io/BMVC2018website/)을 받아 아래 구조로 만든 뒤, 내 Drive의 `MyDrive/zero_dce_c/` 아래에 `LOL` 폴더(또는 `LOL.zip`)로 올립니다. (데이터셋은 저장소에 포함되어 있지 않습니다.)
   ```
   LOL/our485/{low,high}/*.png
   LOL/eval15/{low,high}/*.png
   ```
2. 노트북(`v1/zero_dce_c_v1.ipynb` 또는 `v2/zero_dce_c_v2.ipynb`)을 Colab에서 열고 **런타임 > 런타임 유형 변경 > T4 GPU**를 선택합니다.
3. 위 셀부터 순서대로 실행합니다. 세션이 끊겨도 같은 셀을 다시 실행하면 Drive의 체크포인트에서 이어서 학습합니다.
4. 결과는 Drive의 `results/`(v1), `results_v2/`(v2)에 저장됩니다.
