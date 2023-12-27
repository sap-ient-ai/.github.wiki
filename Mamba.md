# Mamba

We're lucky to have BeeGass on the Discord. He's specializing in SSM-related.

### https://github.com/sap-ient-ai/ssm
This is a "HelloHippo" -- with < 300 weights it precompiles (JAX/jit) in 7 mins on an A6000, and in 10 epochs (=3min) produces good output trained on TinyShakespeare.

Code is from BeeGass, simplified/distilled from his repo (linked)


### Useful links

- https://arxiv.org/abs/2312.00752 Mamba: Linear-Time Sequence Modeling with Selective State Spaces  

- https://www.youtube.com/watch?v=ouF-H35atOY&ab_channel=SamuelAlbanie  
(15 min) Sam Albenie  

- https://samuelalbanie.com/digests/2023-12-08-mamba/

- https://github.com/state-spaces/mamba  

- https://github.com/havenhq/mamba-chat <-- Training code here apparently  

Mamba builds on S4:

- https://srush.github.io/annotated-s4/
    - https://www.youtube.com/watch?v=dKJEpOtVgXc&ab_channel=SashaRush%F0%9F%A4%97 <-- srush again, good vid!
    - https://github.com/srush/do-we-need-attention/blob/main/DoWeNeedAttention.pdf <-- GOOD!

- https://hazyresearch.stanford.edu/blog <-- S4 in here
    - https://hazyresearch.stanford.edu/blog/2022-06-11-simplifying-s4 <-- here

- https://github.com/state-spaces/s4 <-- gu is behind the github repo
    - https://stacks.stanford.edu/file/druid:mb976vf9362/gu_dissertation-augmented.pdf Gu's dissertation -- huge read, but looks to be very thorough
    - https://arxiv.org/pdf/2111.00396.pdf Efficiently Modeling Long Sequences with Structured State Spaces (Gu, aug 2022)

### TODO: look thru these

- https://www.interconnects.ai/p/llms-beyond-attention
- https://www.youtube.com/watch?v=VtbtC3TNWdI&ab_channel=code_your_own_AI <-- MAMBA AI (S6): Better than Transformers?  Explains SSM stuff in 45 mins