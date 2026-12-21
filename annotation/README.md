# Multimodal Annotation Dataset

## Problem
Object tracking requires consistent identities and spatial labels across frames.
## Solution
Generate 12 synthetic frames containing a rectangle, ellipse and triangle with predictable motion. Record bounding boxes, categories and persistent track IDs.
## Results
Programmatic checks verified 36 boxes, 3 tracks and zero out-of-bounds coordinates. The annotations are generated ground truth; they do not prove manual CVAT skill or real-world annotation accuracy.
## Next validation
Import frames and annotations into a compatible annotation tool; visually check all frames and export a verified dataset.
