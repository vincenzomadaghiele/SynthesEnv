# SynthesEnv

A reinforcement-learning environment for sound synthesizer control. SynthesEnv is compatible with [Gymnasium](https://gymnasium.farama.org/), including continuous and discrete action spaces, and it integrates sound synthesis during training using [Signalflow](https://signalflow.dev/). The provided training examples use [Stable Baselines 3](https://stable-baselines3.readthedocs.io/en/master/). 

## Corpus target
This environment trains RL agents on dynamic sound matching using a corpus of audio files as input reference. The agent controls the parameters of a user-defined synthesizer to matching dynamically changing live sound. 
```
python3 corpus-target/train.py
```

## Synthesizer target
This environment trains RL agents on dynamic sound matching using another synthesizer as input reference. The agent controls the parameters of a user-defined synthesizer to matching dynamically changing live sound. For in-domain sound matching set the same target and controlled synthesizer.
```
python3 synth-target/train.py
```

## Cite
```
@inproceedings{nime2026_89,
author = {Vincenzo Madaghiele and Stefano Fasciani and Tejaswinee Kelkar and Çağrı Erdem},
title = {Autonomous Listening-Based Synthesizer Control with Reinforcement Learning for Live Sound Matching},
pages = {751--758},
numpages = {8},
booktitle = {Proceedings of the International Conference on New Interfaces for Musical Expression},
editor = {Benedict Gaster and João Tragtenberg and Anna Xambó and Tom Mitchell},
year = {2026},
month = {June},
address = {London, United Kingdom},
issn = {2220-4806},
articleno = {89},
track = {paper},
doi = {10.5281/zenodo.20784273},
url = {https://nime.org/proceedings/2026/nime2026_89.pdf}
}
```