Some of us have started digging into Mamba (and it's predecessors (and successors))

BeeGass has started on a series of presentations on the Discord.

See https://github.com/sap-ient-ai/ssm


Below is summarized by GPT4. I don't like it and will manually redo at some point. (pi)


# Mamba: Innovations and Historical Pathway in Sequence Modeling

Mamba represents a significant advancement in sequence modeling by utilizing structured state spaces. It provides remarkable efficiency and performance improvements. The development of Mamba has been through a historical pathway of innovations, each contributing to its current capabilities. Below is an organized structure of Mamba's development, key innovations, and useful resources.

## Introduction to Mamba

Mamba is a cutting-edge model in the field of sequence modeling, known for its linear-time processing and efficiency. Special thanks to BeeGass from the Discord community who specializes in SSM-related projects and has provided a simplified version of Mamba.

- **Repository**: Minimal HiPPO: https://github.com/sap-ient-ai/ssm
  - **Features**: With fewer than 300 weights, it precompiles in 7 minutes on an A6000 and produces good output in 10 epochs (3 minutes) when trained on TinyShakespeare.

## Historical Development

The development of Mamba is built upon several key innovations in sequence modeling:

- **Based**: The initial foundation, specifics not found.
- **Mamba (S6)**: Current version, emphasizing linear-time processing and efficiency.
- **S4 (Structured State Space Sequences)**: Predecessor to Mamba, focusing on structured state spaces for sequence modeling.
- **HHH (Hungry Hungry Hippos)**: A significant step towards advanced language modeling with state space models.
  - [Paper Link](https://arxiv.org/abs/2212.14052)
- **HiPPO**: Fundamental theory for continuous-time sequence modeling.
  - [Paper Link](https://arxiv.org/abs/2008.07669)
- **LMU (Legendre Memory Units)**: Improved efficiency and scaling compared to traditional models.
  - [Paper Link](https://arxiv.org/pdf/2110.02402.pdf)
- **Voelker's Contributions**: Early work on improving spiking dynamical networks and introducing higher-order synapses.
  - [Publication Link](http://compneuro.uwaterloo.ca/files/publications/voelker.2018.pdf)

## Key Innovations and Their Contributions

### Mamba: Linear-Time Sequence Modeling with Selective State Spaces

- **Contribution**: Mamba introduces a linear-time algorithm for sequence modeling, significantly outperforming previous models in efficiency and scalability.
- [Mamba on Arxiv](https://arxiv.org/abs/2312.00752)
- [GitHub Repository](https://github.com/state-spaces/mamba)
- [Training Code](https://github.com/havenhq/mamba-chat)

### S4 and Its Relevance to Mamba

S4 stands as a direct precursor to Mamba, introducing the concept of structured state spaces.

- **Contribution**: S4's structured approach allows for more efficient and effective sequence modeling, directly influencing Mamba's development.
- [Annotated S4](https://srush.github.io/annotated-s4/)
- [S4 GitHub Repository](https://github.com/state-spaces/s4)
- [Gu's Dissertation on S4](https://stacks.stanford.edu/file/druid:mb976vf9362/gu_dissertation-augmented.pdf)

## Additional Resources and Further Reading

### Videos and Blogs

- [Mamba: Better than Transformers?](https://www.youtube.com/watch?v=VtbtC3TNWdI&ab_channel=code_your_own_AI)
- [Sam Albenie's Take on Mamba](https://www.youtube.com/watch?v=ouF-H35atOY&ab_channel=SamuelAlbanie)
- [S4 Simplification](https://hazyresearch.stanford.edu/blog/2022-06-11-simplifying-s4)

### Research and Further Exploration

- [Beyond Attention: Interconnects in LLMS](https://www.interconnects.ai/p/llms-beyond-attention)
- [Do We Need Attention?](https://github.com/srush/do-we-need-attention/blob/main/DoWeNeedAttention.pdf)

## TODO

- Review and summarize the key points from the "Beyond Attention" and "Mamba AI" videos for a deeper understanding of the current state and future potential of sequence modeling technologies.

