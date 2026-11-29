# Can KL Regularization Prevent Reward Collapse?

Ali Kaazempur-Mofrad, Rui Yu, Cash Bowman

A Brier-only confidence reward, $R_{\mathrm{Brier}} = -(q-c)^2$, collapses: answering wrong on purpose with confidence 0 earns the maximum reward ([Damani et al., ICLR 2026](https://arxiv.org/abs/2507.16806), App. I). We test whether a KL penalty $\beta\,\mathrm{KL}(\pi_\theta \| \pi_{\mathrm{ref}})$ prevents this.

## Run

```bash
pip install torch matplotlib transformers
jupyter notebook Final_Project_KL_Collapse.ipynb
```

Results and figures are written to `results/` and `results_qwen_sft/`.
