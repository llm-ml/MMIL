# MMIL: Multimodal-aware Multi-intention Learning for Recommendation (ACM MM 2024)

**MMIL** is a multimodal-aware multi-intention learning framework for recommendation, designed to better capture users’ latent intentions from noisy multimodal signals.

- *Multimodal-aware Multi-intention Learning for Recommendation*

---

## Overview

Multimodal data (e.g., images and text) has become increasingly important for recommendation in real-world platforms such as e-commerce and short-video systems, yet simply treating multimodal features as side information often fails to handle noise and does not explicitly capture the high-level intentions that drive user behaviors. In practice, user actions like purchasing or watching are largely guided by personalized latent intentions, but neural models can struggle to extract such intention signals reliably from complex multimodal inputs. To investigate the benefits of latent intentions and leverage them effectively, we propose MMIL, a Multimodal-aware Multi-intention Learning method for recommendation. MMIL first constructs a multi-intention recommendation framework based on the probabilistic relationship between predicted objectives and intentions, while explicitly avoiding intention overfitting. It then introduces an intention representation learning module that learns multiple accurate intention representations using intention prototypes, and further designs a multimodal intention perceptron to derive multimodal intention representations. To improve cross-modal consistency, MMIL incorporates self-supervised intention-based and representation-based contrastive objectives that align multimodal representations. Experiments on three real-world datasets demonstrate that MMIL consistently outperforms advanced baselines, and comprehensive studies verify the effectiveness of both intention modeling and intention alignment.

---

## Data

Our datasets follow the same format as **MMRec**.  
Please download the datasets and place them under the `data/` directory, then you can run experiments directly.

---

## Running

Run the following script to start training and evaluation:

```bash
sh run_exp.sh
```

---

## Notes and Suggestions

- In principle, the absolute reproduction gap should not exceed **0.2%–0.3%**.
- For best performance, please fine-tune hyper-parameters as much as possible.

If your reproduction gap exceeds **0.3%**, or you encounter any issues, **please feel free to contact us** at: **weiyangvia@gmail.com**.  
If there is no response after one week, please contact the authors in reverse order as listed in the paper.

**For any questions or discussions, please contact us first. Thanks for your understanding and interest!**

---

## Citation

If you find this work helpful, please consider citing our paper:

```bibtex
@inproceedings{yang2024multimodal,
  title={Multimodal-aware Multi-intention Learning for Recommendation},
  author={Yang, Wei and Yang, Qingchen},
  booktitle={Proceedings of the 32nd ACM International Conference on Multimedia},
  pages={5663--5672},
  year={2024}
}
```

In addition, our implementation is built upon **MMRec**. Please also cite:

```bibtex
@inproceedings{zhou2023mmrec,
  title={Mmrec: Simplifying multimodal recommendation},
  author={Zhou, Xin},
  booktitle={Proceedings of the 5th ACM International Conference on Multimedia in Asia Workshops},
  pages={1--2},
  year={2023}
}
```
