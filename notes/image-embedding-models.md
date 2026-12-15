---
title: "Image embedding models"
type: comparison
line: "Models that turn an image patch into numbers, to find similar regions. Template matching, DINOv2, DINOv3 or a field-specific model: which to pick when."
topic: "AI basics"
tags: [embeddings, vision, search, dino]
aliases: ["DINOv2", "DINOv3", "vision embeddings", "template matching"]
related: []
updated: 2026-10-27
---

# Image embedding models

_Models that turn an image patch into numbers, to find similar regions. Template matching, DINOv2, DINOv3 or a field-specific model: which to pick when._

A vision model turns an image patch into an embedding, and you find similar patches by their nearest neighbours ([Meta, Direct Use](https://huggingface.co/facebook/dinov3-vits16-pretrain-lvd1689m#:~:text=Direct%20Use)). [Embeddings and vector search](embeddings-and-vector-search.md) explains the idea for text. Here are four ways to search pictures. For ordinary photos, start with DINOv2 small, or DINOv3 if its licence suits you ([Meta, Direct Use](https://huggingface.co/facebook/dinov3-vits16-pretrain-lvd1689m#:~:text=Direct%20Use)).

## Template matching

No model. OpenCV slides your small template image over the larger one and scores how well each spot matches ([OpenCV, Theory](https://docs.opencv.org/4.x/d4/dc6/tutorial_py_template_matching.html#:~:text=Theory)). It is the plain baseline.

## DINOv2

A Meta vision model, trained on images without labels. Images go in as fixed-size patches, and the model ships with no fine-tuned heads, so you use it to extract features ([Meta, Model description](https://huggingface.co/facebook/dinov2-small#:~:text=Model%20description)). The small version has 22.1 million parameters ([Meta, BibTeX entry and citation info](https://huggingface.co/facebook/dinov2-small#:~:text=BibTeX%20entry%20and%20citation%20info)).

## DINOv3

Meta's next family. Its card says it makes high-quality dense features, meaning one vector per patch, and works on image retrieval by nearest neighbours without fine-tuning ([Meta, Model Card for DINOv3](https://huggingface.co/facebook/dinov3-vits16-pretrain-lvd1689m#:~:text=Model%20Card%20for%20DINOv3), [Direct Use](https://huggingface.co/facebook/dinov3-vits16-pretrain-lvd1689m#:~:text=Direct%20Use)). Patches are 16 pixels wide, and the licence is Meta's own "DINOv3 License" ([Meta, Model Details](https://huggingface.co/facebook/dinov3-vits16-pretrain-lvd1689m#:~:text=Model%20Details), [Model Description](https://huggingface.co/facebook/dinov3-vits16-pretrain-lvd1689m#:~:text=Model%20Description)). The page asks you to log in and agree before use ([Meta, You need to agree to share your Hugging Face information to access this model](https://huggingface.co/facebook/dinov3-vits16-pretrain-lvd1689m#:~:text=You%20need%20to%20agree%20to%20share%20your%20Hugging%20Face%20information%20to%20access%20this%20model)).

Researchers built a brain-section tool on it that a user trains with a few quick marks. They say it beat a model built from scratch ([arXiv authors, Title: An effective interactive brain cytoarchitectonic parcellation framework using pretrained foundation model](https://arxiv.org/abs/2601.10412#:~:text=Title%3A%20An%20effective%20interactive%20brain%20cytoarchitectonic%20parcellation%20framework%20using%20pretrained%20foundation%20model)).

## A model for your field

CytoNet was trained on 1 million image patches from over 4,000 stained brain sections ([arXiv authors, Title: CytoNet: A Foundation Model for the Human Cerebral Cortex at Cellular Resolution](https://arxiv.org/abs/2511.01870#:~:text=Title%3A%20CytoNet%3A%20A%20Foundation%20Model%20for%20the%20Human%20Cerebral%20Cortex%20at%20Cellular%20Resolution)). Its title says it works at cellular resolution, the scale of single cells.

## Which to pick when

- **A simple, exact lookup:** template matching, which only slides and scores ([OpenCV, Theory](https://docs.opencv.org/4.x/d4/dc6/tutorial_py_template_matching.html#:~:text=Theory)).
- **Ordinary photos:** DINOv2 small, then DINOv3 for dense patch features, if its licence suits you ([Meta, Direct Use](https://huggingface.co/facebook/dinov3-vits16-pretrain-lvd1689m#:~:text=Direct%20Use)).
- **Stained brain sections at cell level:** CytoNet ([arXiv authors, Title: CytoNet: A Foundation Model for the Human Cerebral Cortex at Cellular Resolution](https://arxiv.org/abs/2511.01870#:~:text=Title%3A%20CytoNet%3A%20A%20Foundation%20Model%20for%20the%20Human%20Cerebral%20Cortex%20at%20Cellular%20Resolution)).

The sources report no head-to-head test of region search, so try each on your own pairs.

## Sources

- [facebook/dinov3-vits16-pretrain-lvd1689m · Hugging Face](https://huggingface.co/facebook/dinov3-vits16-pretrain-lvd1689m), Meta, 2026-10-27
- [OpenCV: Template Matching](https://docs.opencv.org/4.x/d4/dc6/tutorial_py_template_matching.html), OpenCV, 2026-10-27
- [facebook/dinov2-small · Hugging Face](https://huggingface.co/facebook/dinov2-small), Meta, 2026-10-27
- [(2601.10412) An effective interactive brain cytoarchitectonic parcellation framework using pretrained foundation model](https://arxiv.org/abs/2601.10412), arXiv authors, 2026-10-27
- [(2511.01870) CytoNet: A Foundation Model for the Human Cerebral Cortex at Cellular Resolution](https://arxiv.org/abs/2511.01870), arXiv authors, 2026-10-27
