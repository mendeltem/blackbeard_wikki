---
id: test-a-finished-tool-on-new-things-from-another-place
typ: befund
status: gemessen
thema: knowledge/agent_tooling
stand: 2026-12-27
herkunft: own build of a photo-to-3D pipeline, outline tests on public phone photos (NAVI), 2026-12-27
verweist_auf: [gpu-library-autotuning-breaks-repeatability]
---

# Two new things from another place found a fault that eleven test things had hidden; a second look before the repair kept the good cases good

## Aussage

A photo-to-3D pipeline had passed on eleven test things. Two things that nobody had looked at before were tried after the program had been called finished. One worked at once. The other, a toy lying on a bucket, was built together with the bucket: the cut-out network (BiRefNet) keeps everything that stands out and does not know which thing is meant. All earlier test things had stood on flat ground.

The first repair (a local vision-language model gives a box and points for the named thing, SAM draws the outline) raised the bad series from about 0.36 to 0.93 overlap with the true outline, but cut parts off things that had been right before. The second repair asks first: the model looks at the finished cut-out and says whether something foreign is in it. Only then SAM draws several outlines and the model picks one. On the 132 development photos the mean overlap rose from 0.812 to 0.941, bad outlines (below 0.8) fell from 35 to 5.

Final test, run once with the code frozen, on 90 other photos (partly the same toys in other places): 0.890 to 0.920, no photo worse, bad outlines 10 to 6. All 6 belong to one series, a toy on a bucket of nearly the same colour, which the model took for one toy. Naming the thing by hand solved it.

## Trägt

- True outlines come with the data set, so every photo was measured and not judged by eye.
- Three changes had a visible effect in the development runs: check before repair (no more damage to good cases), search all photos of a series once a foreign object is seen in one of them, and let the model describe every choice before it picks one. With the pick first, the stated reason contradicted the pick in two cases.
- Naming from up to four photos instead of one: with one photo the pedestal was named twice in twelve new series ("stool" instead of the dinosaur on it), with four photos not once in the 15 final series.

## Trägt nicht

- Only 3 of the 15 final series had a pedestal in the cut-out, so the success rate for pedestals rests on three cases.
- Toys only. People, hands and large things were not tested.
- The effect of each change alone was not measured in a separate run.

## Bruchindikator

A new set with at least ten pedestal series in which the check misses more than a third, or any series in which a good outline gets worse by more than 0.05.

## Ablesung

1. Before calling a tool finished, try it on two or more things from another place that nobody has looked at. Eleven things from the same kind of scene hide the same fault.
2. Measure a repair on the cases that were good before, not only on the broken one.
3. Put a cheap check in front of a repair that can do damage.
4. Ask a model for the description first and the choice last.
5. Keep one set that is measured once, with the code frozen (checksum), and report it even if it is less flattering.

## Quellen

- NAVI data set (Google), phone photos with true outlines and 3D scans: https://github.com/google/navi
- Zheng et al. 2024, BiRefNet, arXiv: https://arxiv.org/abs/2401.03407 ; weights: https://huggingface.co/ZhengPeng7/BiRefNet
- Kirillov et al. 2023, Segment Anything, arXiv: https://arxiv.org/abs/2304.02643 ; weights (Apache 2.0): https://huggingface.co/facebook/sam-vit-huge
- Own runs 2026-12-27.
