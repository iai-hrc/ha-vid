# [HA-ViD](https://iai-hrc.github.io/ha-vid): A Human Assembly Video Dataset for Comprehensive Assembly Knowledge Understanding

[Project website](https://iai-hrc.github.io/ha-vid) | [Paper (NeurIPS 2023)](https://proceedings.neurips.cc/paper_files/paper/2023/hash/d40e6e4b3ee6c24f2bf2cb72c2412f4b-Abstract-Datasets_and_Benchmarks.html) | [FAQ](FAQ.md)

HA-ViD is the first human assembly video dataset that features representative industrial assembly scenarios, a natural procedural knowledge acquisition process, and consistent human-robot shared annotations. It captures diverse collaboration patterns of real-world assembly, natural human behaviours and learning progression during assembly, and fine-grained action annotations covering subject, action verb, manipulated object, target object and tool.

- **3,222** multi-view, multi-modality videos (each video contains one assembly task)
- **1.5M** frames
- **96K** temporal labels and **2M** spatial labels
- **3 camera views** (side, front and top), each recorded with an Azure Kinect: RGB, depth and skeleton

## News

- **December 2026:**
  - The RGB videos are now available as 10 smaller zips (about 3 GB each) for more reliable downloading.
  - The bill of materials and build notes for the Generic Assembly Box (GAB) are now provided with the CAD files.
  - Every Dropbox folder now has a `readme.md`.
  - We have added an [FAQ](FAQ.md).

## About this repository

This repository describes how the HA-ViD data is organised and how to access it, and contains the code for our benchmarks on four tasks: action recognition, action segmentation, object detection and multi-object tracking.

## Getting the data

The data is hosted on Dropbox. To request access, read the Code of Conduct and follow the instructions on the [project website](https://iai-hrc.github.io/ha-vid). The [FAQ](FAQ.md#how-do-i-get-access-to-ha-vid) explains the process.

### Data structure

```
Data
├── havid_code_of_conduct_2023.pdf
├── readme.md
├── GAB                                   ← Generic Assembly Box replication files
│   ├── GAB Build Notes.pdf
│   ├── GAB_assembled.stp
│   ├── GAB_disassembled.stp
│   ├── GAB_BoM.pdf
│   ├── GAB_explodedView.pdf
│   └── readme.md
├── HAViD_data                            ← raw data and temporal annotations
│   ├── HAViD_rgb.zip
│   ├── HAViD_depth.zip
│   ├── HAViD_skeleton.zip
│   ├── HAViD_temporalAnnotation.zip
│   ├── HAViD_rgb (extracted files for viewing only)
│   ├── HAViD_rgb (partitioned zip for downloading)
│   ├── How to read the file names.txt
│   └── readme.md
├── ActionRecognition
│   └── mmskeleton
├── ActionSegmentation
│   └── data
│       ├── features
│       ├── view0_lh_aa
│       │   ├── groundTruth
│       │   ├── splits
│       │   └── mapping.txt
│       ├── view0_lh_pt
│       └── ...
├── ObjectDetection
│   ├── train
│   │   ├── annotations
│   │   └── images
│   └── val
│       ├── annotations
│       └── images
└── PretrainedCheckpoints
    ├── ActionRecognition
    │   ├── i3d_flow
    │   ├── i3d_rgb
    │   ├── mvit
    │   ├── st_gcn
    │   └── timesformer
    ├── ActionSegmentation
    │   ├── BCN
    │   │   ├── bcn_models
    │   │   └── bgm_models
    │   ├── DTGRM
    │   └── ms-tcn
    └── ObjectDetection
        ├── dino
        ├── faster_rcnn_r50
        ├── faster_rcnn_r101
        ├── faster_rcnn_x101
        ├── yolov5_l
        └── yolov5_s
```

| Folder | Contents |
| --- | --- |
| `GAB` | CAD models, bill of materials, build notes and exploded-view drawings for replicating the Generic Assembly Box. |
| `HAViD_data` | Raw RGB videos, depth videos and skeleton files, and the temporal annotations. |
| `ActionRecognition`, `ActionSegmentation`, `ObjectDetection` | Data prepared for each benchmark task. |
| `PretrainedCheckpoints` | Trained checkpoints for every benchmark model. |

Each folder in the Dropbox has a `readme.md` with more detail.

**Downloading the RGB videos:** `HAViD_rgb.zip` is almost 30 GB. We recommend downloading the 10 smaller zips in `HAViD_rgb (partitioned zip for downloading)` instead.

**File names:** every recording has a code such as `S01A01I01M0` (subject, attempt, instruction, camera view). The same code is used in every modality and annotation, so you can match files by name. See `How to read the file names.txt` in `HAViD_data`.

**Benchmark subsets:** the benchmark data is divided into 12 subsets, such as `view0_lh_aa`:

| Part | Values |
| --- | --- |
| Camera view | `view0` = side, `view1` = front, `view2` = top |
| Hand | `lh` = left hand, `rh` = right hand |
| Annotation level | `aa` = atomic action, `pt` = primitive task |

## Annotations

The temporal annotations follow the [Human-Robot Shared Assembly Taxonomy (HR-SAT)](https://iai-hrc.github.io/hr-sat). Each label describes the subject, action verb, manipulated object, target object and tool, along with collaboration status, pauses and errors. The spatial annotations are frame-by-frame bounding boxes for subjects, objects and tools, made in CVAT.

## Benchmarks

The code and instructions for each task are in the subfolders of this repository:

| Task | Models | Code |
| --- | --- | --- |
| Action recognition | I3D, TimeSformer, MViTv2 (MMAction2); ST-GCN (MMSkeleton); TSM | [ActionRecognition](ActionRecognition) |
| Action segmentation | MS-TCN, DTGRM, BCN | [ActionSegmentation](ActionSegmentation) |
| Object detection | Faster R-CNN, DINO (MMDetection); YOLOv5 (MMYOLO) | [ObjectDetection](ObjectDetection) |
| Multi-object tracking | SORT, ByteTrack | [MultiObjectTracking](MultiObjectTracking) |

Pretrained checkpoints are in the `PretrainedCheckpoints` folder in the Dropbox.

## FAQ

Common questions about access, downloading, file names, aligning modalities and the benchmarks are answered in the [FAQ](FAQ.md). For anything else, email [yuqian.lu@auckland.ac.nz](mailto:yuqian.lu@auckland.ac.nz).

## Citation

If you use HA-ViD or our code, please cite our paper:

```bibtex
@inproceedings{NEURIPS2023_d40e6e4b,
 author = {Zheng, Hao and Lee, Regina and Lu, Yuqian},
 booktitle = {Advances in Neural Information Processing Systems},
 doi = {10.52202/075280-2930},
 editor = {A. Oh and T. Naumann and A. Globerson and K. Saenko and M. Hardt and S. Levine},
 pages = {67069--67081},
 publisher = {Curran Associates, Inc.},
 title = {HA-ViD: A Human Assembly Video Dataset for Comprehensive Assembly Knowledge Understanding},
 url = {https://proceedings.neurips.cc/paper_files/paper/2023/file/d40e6e4b3ee6c24f2bf2cb72c2412f4b-Paper-Datasets_and_Benchmarks.pdf},
 volume = {36},
 year = {2023}
}
```

## Acknowledgement

This work was supported by The University of Auckland FRDF New Staff Research Fund (No. 3720540).

## Licence

HA-ViD is licensed under the [Creative Commons Attribution-NonCommercial 4.0 International Licence (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). The terms are:

- **Attribution:** you must give appropriate credit, provide a link to the licence, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use.
- **NonCommercial:** you may not use the material for commercial purposes.

## Code of Conduct

Use of HA-ViD is subject to the HA-ViD Code of Conduct, which is available on the [project website](https://iai-hrc.github.io/ha-vid) and at the top level of the Dropbox (`havid_code_of_conduct_2023.pdf`).
