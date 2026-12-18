# Orthogonal Interaction Fine-Tuning (OIF)

**ICLR 2027** · When Debiasing Relocates Shortcuts: Orthogonal Interaction Fine-Tuning for 3D Large Multimodal Models

Xiangqi Li, Libo Huang, Jiarui Zhao, Weilun Feng, Chuanguang Yang, Zhulin An, Boyu Diao, Yongjun Xu

**Release status** · Training and evaluation code will be added here.

## Does the correction depend on the scene?

A 3D question-answering model can improve on a debiasing benchmark by changing how often it gives particular answers. One way to test what it learned is to remove the scene evidence and check which prediction changes persist. We call the shift from one shortcut to another **shortcut relocation**.

OIF uses a language-only model to identify questions at risk of shortcut use. It learns a correction through a centered bilinear interaction between the question context and the 3D scene. A policy-preservation loss limits changes on the remaining examples.

## Selected results

Chat-Scene backbone, seed 42. All values are percentages. The 3D-POPE scores pool the evaluation splits.

| Model | Real-3DQA EM | Real-3DQA EM-R | 3D-POPE precision | 3D-POPE F1 | 3D-POPE accuracy |
|:--|--:|--:|--:|--:|--:|
| Chat-Scene | 17.91 | 22.49 | 64.92 | 77.38 | 72.01 |
| Chat-Scene + OIF | 19.60 | 24.44 | 65.42 | 77.20 | 72.19 |

OIF improves exact match by 1.69 percentage points. On 3D-POPE, precision increases by 0.50 points while F1 decreases by 0.18 points.

## Citation

```bibtex
@inproceedings{li2027oif,
  title = {When Debiasing Relocates Shortcuts: Orthogonal Interaction Fine-Tuning for {3D} Large Multimodal Models},
  author = {Li, Xiangqi and Huang, Libo and Zhao, Jiarui and Feng, Weilun and Yang, Chuanguang and An, Zhulin and Diao, Boyu and Xu, Yongjun},
  booktitle = {International Conference on Learning Representations},
  year = {2027}
}
```
