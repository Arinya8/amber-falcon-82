# Aerial Traffic Counter

> **Udbhav'26** (Coding Club, IIT Guwahati, hosted on Ovuge) - Computer Vision track. Submissions close Dec 6, 2026, 11:59 PM IST (repo + brief + demo video).
> This repo starts as README + datasets; the build happens here. Framing and dataset links come from the private workspace [Arinya8/udbhav-2026](https://github.com/Arinya8/udbhav-2026) (`computer-vision/ps2-aerial-traffic-counter`), collected Dec 4.


**Track:** Computer Vision  
**Official PDF:** [docs/Problem Statements for Udbhav-2026 hackathon.pdf](https://github.com/Arinya8/udbhav-2026/blob/main/docs/Problem%20Statements%20for%20Udbhav-2026%20hackathon.pdf)  

## Brief (official PDF)

upload one aerial image, pretrained detector finds cars, API returns boxes/scores/count, overlay, user removes false or adds missed detections; test one refinement (tiling or threshold) and compare mean absolute count error; document a missed car.  

## Problem framing (F = PDF fact, A = assumption)

AERIAL TRAFFIC COUNTER  
Actors: transport analyst (F).  
Trigger: need to compare how busy road sections are from still aerial images (F).  
Current workflow: manual counting or ground sensors (A).  
Failure mechanism: detector misses cars (occlusion, shadow, small size) or flags non-cars, worse in crowded scenes (F, "scene where it misses a car").  
Frequency: per image; crowded scenes worst (A).  
Consequence: wrong congestion comparison between roads (A).  
Constraints: one image in, pretrained detector, API returns boxes/scores/count, user edits boxes, test ONE refinement (F).  
Symptom: wrong count. Root cause: pretrained detector not tuned for top-down tiny objects (A).  
Problem statement: "For one aerial image, return a car count with boxes, and show that one refinement (tiling or threshold) lowers mean absolute count error on both a sparse and a crowded scene, with manual correction possible."  
Evidence: MAE before/after on the same two scenes (use 10+ images each if possible), one documented miss.  
Out of scope: trucks/bikes, video tracking, speed, road mapping, training from scratch.  

## Datasets (links verified Dec 4, ~12:40 AM IST)

PS2 Aerial cars  
- CARPK: drone view, 89,777 cars with boxes, 4 lots (page). Academic use. https://lafi.github.io/LPN/
- COWC (Cars Overhead With Context, LLNL): ~32k labelled cars, multiple cities (recall). https://gdo152.llnl.gov/cowc/
- VisDrone (drone images, car class, boxes): https://github.com/VisDrone/VisDrone-Dataset . DOTA (aerial, "small-vehicle" class): https://captain-whu.github.io/DOTA/

## Alternative datasets (links verified Dec 4, ~12:44 AM IST)

Aerial cars: VisDrone via Ultralytics config, auto-downloads for YOLO training https://github.com/ultralytics/ultralytics/blob/main/ultralytics/cfg/datasets/VisDrone.yaml . IEEE DFC2019 overhead imagery (urban scenes, not car labels) https://github.com/pubgeo/dfc2019 . Honest note: CARPK + COWC + VisDrone are the real car sets.  

## Phase-2 feature ideas (not in the PDF; keep core PDF requirements intact)

Aerial traffic  
- Tiled inference for big images (sliding window) with merged boxes
- Compare two road sections side by side with a busyness index
- Density heatmap overlay
- Export corrected annotations (COCO/YOLO) to fine-tune

