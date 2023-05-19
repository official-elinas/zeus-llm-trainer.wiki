### Welcome to the alpaca-lora-optimized wiki. I will be posting some tests here to gauge how the trainer works.

## Group Length

Using randomized length dataset (50 tokens to 1024 tokens max)
* 3 epochs 
* 8 grad steps / 4 batch per dev
* Cutoff 1024
* Save 100 steps
* LoRA targets - [q_proj,v_proj] 
* Validation set to 200
* xformers enabled
* Steps: 753

Hardware: Single 3090

### Test 1 - Group by length (83.14% max VRAM) 

Mem usage: 20,197 MB

Total Time: 2h25m

Loss: 0.8079


### Test 2 - Not grouped (94.9% max VRAM usage)

Mem Usage: 23,075 MB

Total Time: 4h (nearly exact)

Loss: 0.9109

Savings by using `group_by_length`
 * 13.4% less VRAM usage
 * 56% faster
 * 12% lower loss 

**Based on these results, grouping by length should always be used.**


## xformers

