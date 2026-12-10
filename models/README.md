# PyTorch actual (12.2026) models

### yolov11m_aa24.pt - mainstream general torso components model
 
 0 - head   - anime pretty girl and not only <br>
 1 - bust   - torso part from collarbone center to pair of covered breasts <br>
 2 - boob   - bust with no bra, nipples mostly visible, generally NSFW <br>
 3 - shld   - shoulder and maybe one breast viewed mostly in profile, exactly rear view excluded <br>
 4 - sideb  - uncovered version of shld, with nipples or other NSFW visual marks <br>
 5 - belly  - from belly button to hips half (stocking line), knees below belly, mostly covered <br>
 6 - nopan  - no panty-like clothes on bikini area (regardless of censoring), evidently NSFW belly <br>
 7 - butt   - buttock area visible at least partially from behind, more or less covered, standing or sitting <br>
 8 - ass    - uncovered NSFW version of butt <br>
 9 - split  - sitting with legs open wide (90+ degrees), typically with at least one knee above belly <br>
10 - sprd   - strongly NSFW version of split <br>
11 - vsplt  - stand split or visually similar pose <br>
12 - vsprd  - strongly NSFW version of vsplit <br>
13 - hip    - full or almost full hip(-s) side view with knee(-s) above belly, usually when sitting or lying <br>
14 - wing   - mostly dragon or pony related <br>
15 - feral  - all-four non-human torso <br>
16 - hdrago - dragon style head <br>
17 - hpony  - pony style head <br>
18 - hfox   - cartoon fox / dog head - Zootopia Nick Wilde <br>
19 - hrabb  - cartoon rabbit head - Zootopia Judy Hopps or bunnygirl <br>
20 - hcat   - cartoon cat or anime catgirl head (less sharp muzzle compared to hfox) <br>
21 - hbear  - cartoon bear head <br>
22 - jacko  - memetic "Jack'O contest pose" with a head toward viewer <br>
23 - jackx  - jacko viewed from behind, sometimes strongly NSFW <br>
24 - hhorse - horse head first implemented in aa09 <br>
25 - hbird - bird head first implemented in aa09 <br>

Note: <br>
~ furry heads are cartoon/art styled (not real animals) and trained solely on art images <br>
~ non-head torso compopents usually (except hip and jack) have SFW/NSFW adjacent oblect pair <br>

**aa24 : 26 classes several finetune iterations from aa22** <br>
**aa22 : 26 classes 90 epoches from yolov11m** - mAP50(B) = 0.995   , mAP50-95(B) = **0.96035** outstanding result ! seems to be overtrained a little bit <br>
**aa11 : 26 classes 60 epoches from aa10**     - mAP50(B) = 0.99267 , mAP50-95(B) = 0.92463 <br>
**aa10 : 26 classes 60 epoches from aa09**     - mAP50(B) = 0.99241 , mAP50-95(B) = 0.91478 <br>
**aa09 : 26 classes 60 epoches from aa06**     - mAP50(B) = 0.9938  , mAP50-95(B) = 0.89652 <br>
**aa06 : 24 classes 90 epoches from yolov8s**  - mAP50(B) = 0.98724 , mAP50-95(B) = 0.88405 <br>

### Possible improvements

Planned classes: <br>
~ hrobot - robot mecha head, now often confused with hbird <br>

Planned dataset improvements: <br>
~ more head closeups incl. furry muzzles <br>
~ more obviously missed objects from BOORU CHARS <br>
~ careful feedback cleanup on each [workflow loop](../process/README.md#workflow-loop)

Training variations (... oh, resources, my headache ...): <br>
~ tune / finetune hyperparameters <br>

#### Various hints

**PP and MM models (undocumented) intended to use over NSFW images, try it on your own risk ;-)**

Inspect [Ultralitics platform](https://platform.ultralytics.com/alexpua) for several last iterations' parameters and results.

Search "BOORU YOLO" on Sukebei tracker (NSFW) to find training dataset snapshots and raw datasets.

### CHANGELOG

(12.2026) yolov11m_aa24.pt - several finetune iterations using [Ultralitics platform](https://platform.ultralytics.com/alexpua) <br>
(12.2024) yolov11m_aa22.pt - switch to actual YOLO version and Medium base model, maximum resources on training <br>
(01.2024) yolov8s_aa11.pt , spinoff yolov8m_as03.pt - training data improvements, maximum resources on training <br>
(12.2023) yolov8n_as01.pt and yolov8m_as02.pt - spinoffs started using (almost) SFW [training subset](https://hub.ultralytics.com/datasets/W1NNLLAb9HH7WvWj1nwP) <br>
(12.2023) yolov8s_aa10.pt - major training dataset update: much more HHORSE and HBIRD, heads with large hats fixed <br>
(10.2023) yolov8s_aa09.pt - HHORSE and HBIRD classes added <br>
(08.2023) yolov8s_aa06.pt - initial version for current reincarnation <br>
(12.2022) kicked off from KAGGLE because of TOS violation (NSFW) >> all public descriptions, PTs and run results lost <br>
