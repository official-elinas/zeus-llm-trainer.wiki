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

### Test 1 - Group by length 

Mem usage: 20,197 MB (83.14% base / 89.79% max VRAM) 

Total Time: 2h25m

Loss: 0.8079

[wandb run](https://wandb.ai/officialelinas/tests/runs/x3k4enhd/overview?workspace=user-officialelinas)

### Test 2 - Not grouped 

Mem Usage: 23,075 MB (95.71% base / 96.27% max VRAM usage)

Total Time: 4h

Loss: 0.9109

[wandb run](https://wandb.ai/officialelinas/tests/runs/fub8hohe/overview?workspace=user-officialelinas)

Savings by using `group_by_length`
 * 13.4% less VRAM usage
 * 56% faster
 * 12% lower loss 

**Based on these results, grouping by length should always be used.**


## xformers

Same variables as above

More info to come.


