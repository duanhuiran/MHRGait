<div align="center">

<h1><img src="assets/mhrgait/logo.svg" height="48" align="absmiddle" alt="MHRGait logo">&nbsp;[AAAI-27&nbsp;Oral] MHRGait:<br>Gait Recognition from&nbsp;Momentum Human&nbsp;Rig&nbsp;Pose</h1>

<p>
<a href="https://aaai.org/conference/aaai/aaai-27/"><img src="https://img.shields.io/badge/AAAI_2027-Oral_Presentation-e8590c?style=for-the-badge&amp;labelColor=05070b&amp;logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAACAAAAAdCAQAAABhl6YMAAAACXBIWXMAAAAAAAAAAQCEeRdzAAAECElEQVR42pWUbUxbVRjHH6ClHZvWibRUJTqYYQaGzoiJ2pg4xvSLZh82tMPF4Qc%2FuBoZk2XObDo1G1t02VwVp%2Fsyk6UlTsTJVDQi4EBF3RqEAW0ZgqN0pZa9UNaXe%2B%2Ff59w7Ml9GVk7T3J7T5%2Fk95zz%2F%2F7lEs4wMovQSGnGPukr4VzrNcaQxIZ1aV4JHa7mYpc0NwPXTVlHspAxJiXkq5krgWN3N5KkCpISCyx1PcL5uTvWZUDVPHpEhS5A%2FeYBoHlNT7gMH6grIt43rx4HwETNV3tZut6pdSa0%2Bx%2B204rysyDKi795lIe92JHfmpEgQ9Yto8KBWv3ePgd64FSEJA%2B8X8T8pENJZgCNLkZQkWUGwNjuHvO%2BBp1AOLUvBEJydYaPxZoX7D5x8aQEdLkFclhk28ebt1wWkqXK1lQNyUgZOr9Hl04UmDdazMZsspLu%2BfR6jy79yShL4anUWNa%2FQYMrgGl0eDdWUzVejZrfPTfTjs5wi7NO2lB6k5E8Kz4Cf7SY6auPnuoUcNYspxfoGI%2F5Q7aM02kzUvk6DTZ%2B4jx6iRAcfy%2B8wzEIQ8lmp91Uhn4KIK4%2B9CL8KwxePLqBvnobai96t1mvLKUxSl4tJzT4HC7Po9y1XYEfzaX0mBrkTSVZjss5yDUuJ%2BoU0UK%2Bl9L1tph1WhFVY7KMiPXk2QW2sJClsqcL%2F70Ho6y5GQlX8XO0tRvIe0GCD%2B%2FNoew5CvI7kCPcESLiK%2FuMIYZ9SmjymKX5qo4k%2BKEZMhYU3WfTk3cvZGPnsSWp%2FhbGY%2FLyUMzL%2BbZ%2BWMrFJPmf%2Fan0%2BXfxUk8%2B%2FOZf2LUGU68q77iR6imID4i3Vslx39R0j7LOS4t2cwqfsrDBR03KOl1gBn93IsAYgHoDsXkG03oywEuB5dzlnZczYZyF1zSjecS8rnuzS6v9SeQM12KBc7HtRX1864XqcfnutxfEMnXMB39qzNEOIr8OAM5p9mh65kVorNVi06356mBLfA8PHXkh3LYu841%2F7V73btmO%2BjzWB15F5hWChnhnFG%2B6gKgN8mn2Ol2XRlxWAosSjl1qV2A%2BbT2xt23BhSPZMn1G4qz1b2BDidtWZEVEVn%2F7wbiP11Gqv0mBjAT2nRz%2B3VUjAnPbqj59vrpoaVmdghSK7zZy%2BmPqdWv3Te630ugUTssL9izmLiTqrOVAW4VK009H3VvfaoT3fVZ73KcwU6%2F3OxWyfJax4kqehl80G8u7j4BjgO7CItmVjnNd5C%2BJK%2BxtDx2vJt3uoaSoo9gPVpe5CGmsR1gA8NSZy3gM1A5Ga3Ezy71d9949x6tBU%2BOpMnGzsawq4EJDHpU67sYAuORGUhxEcrbbSrny%2Bi2dxFmPaRxlFAFGE%2BDmz8ifGA66%2FAR%2FxCtWhyqLlAAAAAElFTkSuQmCC" alt="AAAI 2027, Oral Presentation"></a>
<a href="https://arxiv.org/abs/2607.29083"><img src="https://img.shields.io/badge/arXiv-2607.29083-b31b1b?style=for-the-badge&amp;labelColor=05070b&amp;logo=arxiv&amp;logoColor=white" alt="arXiv 2607.29083"></a>
<a href="https://duanhuiran.github.io/MHRGait-Project/"><img src="https://img.shields.io/badge/Project-Page-3d8bff?style=for-the-badge&amp;labelColor=05070b&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAzMiAzMiI%2BPHBhdGggZD0iTTE2IDQuNmExMS40IDExLjQgMCAxIDEtMTAuNiA3LjIiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzNkOGJmZiIgc3Ryb2tlLXdpZHRoPSIyLjYiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0zLjIgOS40bDIuNCAyLjkgMy4yLTEuOSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjM2Q4YmZmIiBzdHJva2Utd2lkdGg9IjIuNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPGNpcmNsZSBjeD0iMTYiIGN5PSIxNiIgcj0iNSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmY3YTJlIiBzdHJva2Utd2lkdGg9IjIuNCIvPjxjaXJjbGUgY3g9IjE2IiBjeT0iMTYiIHI9IjEuOCIgZmlsbD0iI2VlZjJmNyIvPjwvc3ZnPg%3D%3D" alt="Project page"></a>
<a href="#-citation"><img src="https://img.shields.io/badge/BibTeX-Cite-1f4d97?style=for-the-badge&amp;labelColor=05070b" alt="BibTeX"></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/mhrgait/hero_dark.webp">
  <img src="assets/mhrgait/hero_light.webp" width="100%" alt="Five SUSTech1K walkers decoded from MHR parameters, shown in turn as the decoded mesh and as the articulated rig">
</picture>

</div>

<br>

Official implementation of **MHRGait** for MHR-based gait recognition and
**MHRGait++** for end-to-end silhouette and MHR recognition, built with
[OpenGait](https://github.com/ShiqiYu/OpenGait).

## 📢 News

- 🎤 **[Dec 2026]** MHRGait is selected for an **oral presentation** at **AAAI 2027**.
- 🎉 **[Dec 2026]** MHRGait is accepted to **AAAI 2027** (Main Technical Track).
- 🌐 **[Dec 2026]** The [project page](https://duanhuiran.github.io/MHRGait-Project/) is online.

## 🚶 Overview

Gait recognition is shaped by its input representation. Silhouettes encode
projected body shape, skeletons encode sparse joint coordinates, and 3D meshes
encode dense surface geometry. We introduce
[Momentum Human Rig](https://github.com/facebookresearch/MHR) (MHR) pose as a
gait representation: each frame is described by 76 body and 108 hand parameters
estimated from monocular video. **MHRGait** recognizes people from these
articulated controls, and **MHRGait++** combines them with silhouettes.

### MHR pose as a gait representation

<table>
  <tr>
    <th></th>
    <th align="center">Silhouette</th>
    <th align="center">Skeleton</th>
    <th align="center">3D mesh</th>
    <th align="center">MHR pose</th>
  </tr>
  <tr>
    <td></td>
    <td align="center"><img src="assets/mhrgait/rep_silhouette.webp" width="150" alt="Silhouette"></td>
    <td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/mhrgait/rep_skeleton_dark.webp"><img src="assets/mhrgait/rep_skeleton_light.webp" width="150" alt="Skeleton"></picture></td>
    <td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/mhrgait/rep_mesh_dark.webp"><img src="assets/mhrgait/rep_mesh_light.webp" width="150" alt="3D mesh"></picture></td>
    <td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/mhrgait/rep_mhr_dark.webp"><img src="assets/mhrgait/rep_mhr_light.webp" width="150" alt="MHR pose"></picture></td>
  </tr>
  <tr>
    <td><b>Format</b></td>
    <td align="center">Binary mask</td>
    <td align="center">Joint coordinates</td>
    <td align="center">Vertex coordinates</td>
    <td align="center">Rig parameters</td>
  </tr>
  <tr>
    <td><b>Kinematics</b></td>
    <td align="center">Shape-coupled</td>
    <td align="center">Scale-coupled</td>
    <td align="center">Surface-coupled</td>
    <td align="center"><b>Decoupled</b></td>
  </tr>
  <tr>
    <td><b>Size</b></td>
    <td align="center">64 × 44</td>
    <td align="center">17 × 2</td>
    <td align="center">18439 × 3</td>
    <td align="center">76 + 108</td>
  </tr>
</table>

<sub>One gait cycle of SUSTech1K subject 0757. Silhouette: official aligned
silhouette. Skeleton: 2D joints estimated by SAM 3D Body. Mesh and MHR pose:
decoded from the recovered MHR parameters and lightly smoothed over time for
display; blue arrows mark body controls and orange arrows hand controls.</sub>

### Offline construction of MHR pose

Following [SAM-Body4D](https://arxiv.org/abs/2512.08406), a frozen
[SAM 3](https://github.com/facebookresearch/sam3) video tracker maintains the
target identity across frames and supplies a target mask for each frame, and a
frozen [SAM 3D Body](https://github.com/facebookresearch/sam-3d-body) model
estimates MHR parameters from the masked frames. The resulting MHR pose
trajectory is the sole input to MHRGait.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/mhrgait/pipeline_dark.jpg">
  <img src="assets/mhrgait/pipeline_light.jpg" width="100%" alt="RGB frame, SAM 3 target mask, and MHR pose decoded from SAM 3D Body">
</picture>

<sub>Left to right: RGB frame, SAM 3 target mask, MHR pose estimated by SAM 3D
Body (decoded here for display). SUSTech1K subject 0369, as in Fig. 2 of the
paper. Faces are blurred.</sub>

## 📊 Results

All values are percentages. MHRGait++ uses original silhouettes, joint
training from scratch, and modality-balanced retrieval.

| Dataset | Method | Results |
| --- | --- | --- |
| SUSTech1K | MHRGait | Rank-1 **67.81**, Rank-5 **86.89** |
| SUSTech1K | MHRGait++ | Rank-1 **90.58**, Rank-5 **96.63** |
| CCPG | MHRGait | Gait Rank-1 mean **68.19**, ReID Rank-1 mean **83.47** |
| CCPG | MHRGait++ | Gait Rank-1 mean **90.01**, ReID Rank-1 mean **96.22** |
| CCGR-MINI | MHRGait | Rank-1 **10.86**, Rank-5 **24.86**, mAP **11.75**, mINP **4.77** |
| CCGR-MINI | MHRGait++ | Rank-1 **41.61**, Rank-5 **64.00**, mAP **37.99**, mINP **23.90** |
| CASIA-B* | MHRGait | NM **97.24**, BG **84.31**, CL **81.01**, Mean **87.52** |
| CASIA-B* | MHRGait++ | NM **98.68**, BG **95.56**, CL **89.35**, Mean **94.53** |

### Representation comparison under compound covariates

<div align="center">
<img src="assets/mhrgait/covariate_night.webp" alt="RGB, official silhouette and decoded MHR pose of SUSTech1K subject 0639, carrying at night">
</div>

<sub>SUSTech1K subject 0639, carrying at night. Left to right: RGB, official
silhouette, MHR pose decoded from the same frames. Faces are blurred.</sub>

Low illumination severely fragments the official silhouette, while the MHR pose
decoded from the same frames retains the articulated body configuration. On
SUSTech1K night sequences, MHRGait++ reaches 57.2% Rank-1, compared with 28.8%
for its DeepGaitV2 silhouette backbone.

## 🔧 Installation

Set up OpenGait, then install the additional requirements:

```bash
pip install -r requirements_mhrgait.txt
```

## 📂 Data Preparation

Convert raw SAM-3D-Body MHR dictionaries to `[T, 389]` arrays:

```bash
python datasets/MHRGait/prepare_mhr389.py \
  --input-root /path/to/raw_mhr_root \
  --output-root /path/to/mhr389-pkl \
  --workers 8
```

The script concatenates `global_rot`, `body_pose_params`, `hand_pose_params`,
`scale_params`, `shape_params`, and `expr_params` in this order. Use the
generated root directly for MHRGait.

### MHR dimensions and semantic grouping

Each extracted frame stores the complete **389-D MHR vector**. MHRGait does
not encode all 389 values: it selects **184 dimensions**, consisting of
76 body-pose dimensions and 108 hand-pose dimensions. MHRGait++ uses the
same selection in its MHR branch.

The selected parameters are organized into six body groups and two hand
groups. The indices below refer to the original 389-D vector and use Python's
half-open `range(start, end)` convention:

```python
BODY76_PARTS = (
    ("torso_head", tuple(range(3, 27))),
    ("right_arm", tuple(range(27, 37))),
    ("left_arm", tuple(range(37, 47))),
    ("right_leg_foot", tuple(range(47, 56)) + tuple(range(123, 127))),
    ("left_leg_foot", tuple(range(56, 65)) + tuple(range(119, 123))),
    ("body_flexibility", tuple(range(127, 133))),
)
HAND_PARTS = (
    ("left_hand", tuple(range(136, 190))),
    ("right_hand", tuple(range(190, 244))),
)
```

For MHRGait++, pair the original silhouettes with MHR389:

```bash
python datasets/MHRGait/build_multimodal_root.py \
  --silhouette-root /path/to/original-silhouette-pkl \
  --mhr-root /path/to/mhr389-pkl \
  --output-root /path/to/silhouette-mhr389-pkl
```

Both roots must follow `<subject>/<sequence>/<view>/*.pkl`. The script checks
sequence and frame-count consistency and creates symbolic links without
duplicating the data.

## 🚀 Training and Evaluation

Set `data_cfg.dataset_root` in a config under `configs/mhrgait/` or
`configs/mhrgaitpp/`, then run:

```bash
# Train
CUDA_VISIBLE_DEVICES=0,1,2,3 \
torchrun --standalone --nproc_per_node=4 opengait/main.py \
  --cfgs <CONFIG> --phase train --log_to_file

# Evaluate
CUDA_VISIBLE_DEVICES=0,1,2,3 \
torchrun --standalone --nproc_per_node=4 opengait/main.py \
  --cfgs <CONFIG> --phase test --iter <CHECKPOINT_ITERATION> --log_to_file
```

The GPU count must match `evaluator_cfg.sampler.batch_size`.

## 🙏 Acknowledgement

This code is based on [OpenGait](https://github.com/ShiqiYu/OpenGait) and is
intended for academic research.

## 📝 Citation

```bibtex
@inproceedings{duan2027mhrgait,
  title     = {MHRGait: Gait Recognition from Momentum Human Rig Pose},
  author    = {Duan, Huiran and Zhou, Qian and Guo, Xianda and Zou, Hua and Zhao, Guoying and Wang, Zhongyuan and Tian, Yingli},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
