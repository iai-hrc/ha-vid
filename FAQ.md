# HA-ViD Frequently Asked Questions

**Access and licence**
- [How do I get access to HA-ViD?](#how-do-i-get-access-to-ha-vid)
- [Where can I find the Code of Conduct?](#where-can-i-find-the-code-of-conduct)
- [Can I see some sample videos before requesting access?](#can-i-see-some-sample-videos-before-requesting-access)
- [Can I use HA-ViD for commercial purposes?](#can-i-use-ha-vid-for-commercial-purposes)
- [How do I cite HA-ViD?](#how-do-i-cite-ha-vid)

**Downloading**
- [My download of `HAViD_rgb.zip` fails or the file is corrupted. What should I do?](#my-download-of-havid_rgbzip-fails-or-the-file-is-corrupted-what-should-i-do)
- [Which files do I need?](#which-files-do-i-need)

**Understanding the data**
- [How do I read the file names?](#how-do-i-read-the-file-names)
- [What do `view0`, `lh`, `aa` and the other subset names mean?](#what-do-view0-lh-aa-and-the-other-subset-names-mean)
- [How do I align the RGB video clips and skeleton files for action recognition?](#how-do-i-align-the-rgb-video-clips-and-skeleton-files-for-action-recognition)
- [Why are there fewer skeleton files than RGB videos?](#why-are-there-fewer-skeleton-files-than-rgb-videos)
- [What do the action labels mean?](#what-do-the-action-labels-mean)

**Benchmarks**
- [How were the features for action segmentation generated?](#how-were-the-features-for-action-segmentation-generated)
- [Where are the pretrained checkpoints?](#where-are-the-pretrained-checkpoints)

**The Generic Assembly Box (GAB)**
- [Where can I find the GAB bill of materials and build instructions?](#where-can-i-find-the-gab-bill-of-materials-and-build-instructions)

**Other**
- [My question isn't answered here.](#my-question-isnt-answered-here)

---

## Access and licence

### How do I get access to HA-ViD?

The data is hosted on Dropbox. To get the download link:

1. Read the [HA-ViD Code of Conduct](https://iai-hrc.github.io/ha-vid).
2. Email [yuqian.lu@auckland.ac.nz](mailto:yuqian.lu@auckland.ac.nz) with:
   - your name
   - your email address
   - your affiliation
   - your research field
   - the statement: *"I agree to the Code of Conduct in using the HA-ViD dataset."*

We will reply with the dataset access link.

### Where can I find the Code of Conduct?

The Code of Conduct is linked from the [project website](https://iai-hrc.github.io/ha-vid). A copy (`havid_code_of_conduct_2023.pdf`) is also at the top level of the Dropbox. If the link on the website does not work, email [yuqian.lu@auckland.ac.nz](mailto:yuqian.lu@auckland.ac.nz) and we will send it to you.

### Can I see some sample videos before requesting access?

We do not send individual samples by email. Once you have access, you can browse and watch individual RGB videos in the `HAViD_data/HAViD_rgb (extracted files for viewing only)` folder in Dropbox without downloading anything. This is the quickest way to check whether the data suits your research.

### Can I use HA-ViD for commercial purposes?

No. HA-ViD is released under the [Creative Commons Attribution-NonCommercial 4.0 International Licence (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). You may share and adapt it for non-commercial purposes if you give appropriate credit.

### How do I cite HA-ViD?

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

---

## Downloading

### My download of `HAViD_rgb.zip` fails or the file is corrupted. What should I do?

`HAViD_rgb.zip` is almost 30 GB, so the download can easily be interrupted, which leaves an incomplete or corrupted file. Instead, download the RGB videos from the `HAViD_data/HAViD_rgb (partitioned zip for downloading)` folder. It splits the videos into smaller zips with 3 participants each, so you can download them one at a time and only re-download a zip if it fails.

If you still have problems:
- try a different browser;
- check you have enough free disk space for both the zip and the extracted files.

Download instructions are in the `readme.md` in the `HAViD_data` folder.

### Which files do I need?

It depends on what you are doing:

| If you want to… | Download |
| --- | --- |
| Work with the raw recordings | `HAViD_data`: the RGB, depth and skeleton zips, plus `HAViD_temporalAnnotation.zip` |
| Run the action recognition benchmark | `ActionRecognition` |
| Run the action segmentation benchmark | `ActionSegmentation` (features, ground truth and splits) |
| Run the object detection or tracking benchmarks | `ObjectDetection` |
| Use our trained models | `PretrainedCheckpoints` |
| Build your own GAB | `GAB` |

Each folder has a `readme.md` explaining its contents.

---

## Understanding the data

### How do I read the file names?

Every recording is named with a code such as `S01A01I01M0`:

| Part | Meaning |
| --- | --- |
| `S01` | Subject (participant) |
| `A01` | Attempt |
| `I01` | Instruction |
| `M0` | Camera view |

The full key is in `HAViD_data/How to read the file names.txt`. All modalities and annotations use the same code, so you can match an RGB video, depth video, skeleton file and annotation from the same recording by name.

### What do `view0`, `lh`, `aa` and the other subset names mean?

The benchmark data is split into 12 subsets, for example `view0_lh_aa`. Each name has three parts:

| Part | Values |
| --- | --- |
| Camera view | `view0` = side, `view1` = front, `view2` = top |
| Hand | `lh` = left hand, `rh` = right hand |
| Annotation level | `aa` = atomic action, `pt` = primitive task |

The view number matches the `M` number in the file names: for example, `view0` subsets contain files ending in `M0`.

### How do I align the RGB video clips and skeleton files for action recognition?

For action recognition, each original video was cut into clips, with one labelled action per clip. Both the RGB clips and the skeleton files are named after the original video, so you can match them by name.

**RGB clips**, e.g. `S25A16I23M0_1267.mp4`:

| Part | Meaning |
| --- | --- |
| `S25A16I23M0` | Original video ID |
| `_1267` | The clip starts at frame 1267 of the original video |

**Skeleton files**, e.g. `S21A12I21M0LA121F52.txt`:

| Part | Meaning |
| --- | --- |
| `S21A12I21M0` | Original video ID |
| `LA` | Left-hand Atomic action |
| `121` | Action label ID |
| `F52` | The clip starts at frame 52 of the original video |

To pair an RGB clip with its skeleton file, match the original video ID and the start frame.

### Why are there fewer skeleton files than RGB videos?

The Azure Kinect could not detect the participant's skeleton in some videos, particularly from the top view. No skeleton file exists for those clips, so the skeleton set is slightly smaller than the RGB set. For example, `view0_lh_aa` has 8,964 RGB training clips and 8,910 skeleton files.

The skeleton data used for action recognition contains only the upper 26 of the Azure Kinect's 32 joints, because the participants' lower bodies are hidden behind the workbench.

### What do the action labels mean?

The temporal annotations follow the [Human-Robot Shared Assembly Taxonomy (HR-SAT)](https://iai-hrc.github.io/hr-sat). Each label describes the subject, action verb, manipulated object, target object and tool. Definitions of the action verbs are on the HR-SAT website. For each benchmark subset, `mapping.txt` maps label IDs to label names.

---

## Benchmarks

### How were the features for action segmentation generated?

The action segmentation models use I3D features, which are in `ActionSegmentation/data/features` in the Dropbox. The model we used to extract them is available here: **[ADD LINK]**.

### Where are the pretrained checkpoints?

The checkpoints for every benchmark model are in the `PretrainedCheckpoints` folder in the Dropbox, organised by task (`ActionRecognition`, `ActionSegmentation`, `ObjectDetection`). See the README in each task folder of this repository for where to put them and how to use them.

---

## The Generic Assembly Box (GAB)

### Where can I find the GAB bill of materials and build instructions?

All GAB replication files are in the `GAB` folder in the Dropbox:

- `GAB_BoM.pdf`: the bill of materials;
- `GAB Build Notes.pdf`: instructions for building a replica;
- `GAB_explodedView.pdf`: each plate assembled and in exploded view;
- `GAB_disassembled.stp` and `GAB_assembled.stp`: CAD models of the GAB before and after the assembly task.

The `readme.md` in that folder explains how to use the files together.

---

## My question isn't answered here.

Email [yuqian.lu@auckland.ac.nz](mailto:yuqian.lu@auckland.ac.nz)
