(https://discord.com/channels/1177617801561776158/1181574123357478922/1184979236281405541)

```
HiPPO
└── S4
    ├── SGConv
    │   ├── CCNN
    │   └── S4ND
    │       └── Hyena Hierarchy 
    │           ├── Laughing Hyena
    │           │   ├── GateLoop
    │           │   │   └── Mamba
    │           │   └── FlashFFTConv
    │           └── HyenaDNA
    ├── SaShiMi
    ├── S4D
    │   └── Mega
    │       └── H3
    │           ├── Hyena Hierarchy 
    │           ├── Laughing Hyena
    │           │   ├── GateLoop
    │           │   │   └── Mamba
    │           │   └── FlashFFTConv
    │           └── HyenaDNA
    ├── DSS
    │   ├── Mega
    │   │   └── H3
    │   │       ├── Hyena Hierarchy 
    │   │       ├── Laughing Hyena
    │   │       │   ├── GateLoop
    │   │       │   │   └── Mamba
    │   │       │   └── FlashFFTConv
    │   │       └── HyenaDNA
    │   ├── GSS
    │   │   └── Mega
    │   │       └── H3
    │   │           ├── Hyena Hierarchy 
    │   │           ├── Laughing Hyena
    │   │           │   ├── GateLoop
    │   │           │   │   └── Mamba
    │   │           │   └── FlashFFTConv
    │   │           └── HyenaDNA
    │   └── DLR
    │       └── RWKV
    │           ├── HGRN
    │           └── LRU
    │               ├── LRU2
    │               ├── HGRN
    │               └── RetNet
    │                   ├── RMT
    │                   └── GateLoop 
    │                       └── Mamba
    ├── S5
    │   └── DLR
    │       ├── RWKV
    │       │   └── HGRN
    │       └── LRU
    │           ├── LRU2
    │           ├── HGRN
    │           └── RetNet
    │               ├── RMT
    │               └── GateLoop 
    │                   └── Mamba
    ├── Liquid-S4
    └── Spacetime
```


(https://discord.com/channels/1177617801561776158/1181574123357478922/1184700720897863760)

## Readings

### Papers

**Background Papers:**
- [Parallelizing Linear Recurrent Neural Nets Over Sequence Length](https://arxiv.org/abs/1709.04057)

**HiPPO:**

- [HiPPO: Recurrent Memory with Optimal Polynomial Projections](https://arxiv.org/abs/2008.07669.pdf) - HiPPO
- [How to Train Your HiPPO: State Space Models with Generalized Orthogonal Basis Projections](https://arxiv.org/abs/2206.12037.pdf) - Updated HiPPO

**DSS:**

- [Diagonal State Spaces are as Effective as Structured State Spaces](https://arxiv.org/abs/2203.14343.pdf) - DSS
- [Long Range Language Modeling via Gated State Spaces](https://arxiv.org/abs/2206.13947.pdf) - GSS
- [Simplifying and Understanding State Space Models with Diagonal Linear RNNs](https://arxiv.org/abs/2212.00768) - DLR

**S4:**

- [Efficiently Modeling Long Sequences with Structured State Spaces](https://arxiv.org/abs/2111.00396.pdf) - S4
- [On the Parameterization and Initialization of Diagonal State Space Models](https://arxiv.org/abs/2206.11893.pdf) - S4D
- [Towards a General Purpose CNN for Long Range Dependencies in N-D](https://arxiv.org/abs/2206.03398?s=09) - CCNN
- [Simplified State Space Layers for Sequence Modeling](https://arxiv.org/abs/2208.04933) - S5
- [Mega: Moving Average Equipped Gated Attention](https://arxiv.org/abs/2209.10655) - Mega
- [Liquid Structural State-Space Models](https://arxiv.org/abs/2209.12951) - Liquid-S4
- [Hungry Hungry HiPPOs](https://arxiv.org/abs/2212.14052) - H3 (S4 LLM)
- [S4ND](https://arxiv.org/abs/2210.06583) - S4ND
- [Efficient Long Sequence Modeling via State Space Augmented Transformer](https://arxiv.org/abs/2212.08136) S4 augmented transformer
- [What Makes Convolutional Models Great on Long Sequence Modeling?](https://arxiv.org/abs/2210.09298) - SGConv
- [Hyena Hierarchy: Towards Larger Convolutional Language Models](https://arxiv.org/abs/2302.10866) - Hyena
  - [HyenaDNA](https://arxiv.org/abs/2306.15794.pdf) 
  - [Laughing Hyena Distillery: Extracting Compact Recurrences From Convolutions](https://arxiv.org/abs/2310.18780) - Laughing Hyena
- [SpaceTime](https://arxiv.org/abs/2303.09489) - Spacetime
- [Resurrecting Recurrent Neural Networks for Long Sequences](https://arxiv.org/abs/2303.06349) - LRU
	- [LRU Analysis](https://arxiv.org/abs/2305.15947)
- [On the Universality of Linear Recurrences Followed by Nonlinear Projections](https://arxiv.org/abs/2307.11888)- LRU2
- [Retentive Network: A Successor to Transformer for Large Language Models](https://arxiv.org/abs/2307.08621) - RetNet
	- [RMT: Retentive Networks Meet Vision Transformers](https://arxiv.org/abs/2309.11523)
- [Hierarchically Gated Recurrent Neural Network for Sequence Modeling](https://arxiv.org/abs/2311.04823) - HGRN
- [GateLoop](https://arxiv.org/abs/2311.01927) - GateLoop
- [Mamba: Linear-Time Sequence Modeling with Selective State Spaces](https://openreview.net/forum?id=AL1fq05o7H) - Mamba
- [Gated Linear Attention Transformers with Hardware-Efficient Training](https://arxiv.org/abs/2312.06635) - GLAT
- [Zoology: Measuring and Improving Recall in Efficient Language Models](https://arxiv.org/abs/2312.04927) - Zoology

**Applied SSMs:**

- [It's Raw! Audio Generation with State-Space Models](https://arxiv.org/abs/2202.09729.pdf) - SaShiMi
- [Long Movie Clip Classification with State-Space Video Models](https://arxiv.org/abs/2204.01692.pdf)
- [Diffusion-based Time Series Imputation and Forecasting with Structured State Space Models](https://arxiv.org/abs/2208.09399) - SSSD
- [State Spaces Aren’t Enough](https://arxiv.org/abs/2304.12776)
- [Modeling Multivariate Biosignals With Graph Neural Networks and Structured State Space Models](https://arxiv.org/abs/2211.11176)- Graph S4mer
- [FlashFFTConv](https://arxiv.org/abs/2311.05908)

**Non-SSM/RNN:**
- [Linformer: Self-Attention with Linear Complexity](https://arxiv.org/abs/2006.04768v3)
	- [The Devil in Linear Transformer](https://arxiv.org/abs/2210.10340)
- [RWKV: Reinventing RNNs for the Transformer Era](https://arxiv.org/abs/2305.13048) - RWKV
- [gMLP](https://arxiv.org/abs/2105.08050) - gMLP

### Blogs
- [HiPPO: Recurrent Memory with Optimal Polynomial Projections · Hazy Research](https://hazyresearch.stanford.edu/blog/2020-12-05-hippo)
- [The Annotated S4](https://srush.github.io/annotated-s4/#addressing-long-range-dependencies-with-hippo)
- [Simplifying S4 · Hazy Research](https://hazyresearch.stanford.edu/blog/2022-06-11-simplifying-s4)
- [FlashAttention: Fast Transformer Training with Long Sequences · Hazy Research](https://hazyresearch.stanford.edu/blog/2023-01-12-flashattention-long-sequences)
- [H3: Language Modeling with State Space Models and (Almost) No Attention · Hazy Research](https://hazyresearch.stanford.edu/blog/2023-01-20-h3)
- [Simple Long Convolutions for Sequence Modeling · Hazy Research](https://hazyresearch.stanford.edu/blog/2023-02-15-long-convs)
- [Hyena Hierarchy: Towards Larger Convolutional Language Models · Hazy Research](https://hazyresearch.stanford.edu/blog/2023-03-07-hyena)
	- [The Annotated Hyena. An introduction to an exciting new… | by Jonathan Skowera | May, 2023 | Medium](https://medium.com/@jskowera/the-annotated-hyena-3e50e0aa372a)
	- [The Safari of Deep Signal Processing: Hyena and Beyond · Hazy Research](https://hazyresearch.stanford.edu/blog/2023-06-08-hyena-safari)
	- [HyenaDNA: learning from DNA with 1 Million token context · Hazy Research](https://hazyresearch.stanford.edu/blog/2023-06-29-hyena-dna)
- [Linear Recurrent Units and attention - by Heikki Arponen](https://heikkiarponen.substack.com/p/linear-recurrent-units-and-attention?r=8u5xp&utm_campaign=post&utm_medium=web) 
- [FlashFFTConv: Efficient Convolutions for Long Sequences with Tensor Cores](https://hazyresearch.stanford.edu/blog/2023-11-13-flashfftconv)
- [Zoology (Blogpost 2): Simple, Input-Dependent, and Sub-Quadratic Sequence Mixers](https://hazyresearch.stanford.edu/blog/2023-12-11-zoology2-based)

### Videos

- [JAX Talk: Generating Extremely Long Sequences with S4 - YouTube](https://www.youtube.com/watch?v=GqwhkbrWDOI)
- [MedAI #41: Efficiently Modeling Long Sequences with Structured State Spaces | Albert Gu - YouTube](https://www.youtube.com/watch?v=luCBXCErkCs)
- [Efficiently Modeling Long Sequences with Structured State Spaces - Albert Gu | Stanford MLSys #46 - YouTube](https://www.youtube.com/watch?v=EvQ3ncuriCM)
