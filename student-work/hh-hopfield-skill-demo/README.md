# Skill Demonstration 2: Hodgkin–Huxley neurons on a Hopfield-style associative memory

Team: Ivan-Alexander Kroumov, Bohan Chen, and Aryana Ramos-Vazquez

**Source:** Bartolini et al., *"Remembering like a Brain"* (SSRN preprint 5404832).

**Summary:** A Hopfield network stores memories as fixed points of an abstract network. This demonstration builds the same idea from spiking Hodgkin–Huxley neurons. Each unit is a block of five conductance-based neurons (input IB, RSA1, RSA2, fast-spiking FS, and an output RSA). Blocks are wired with a Willshaw rule: excitatory RSA–RSA synapses between blocks that are active in the same memory, and FS inhibition between blocks that are not.

**Activity explanation:** `HH_clusters.ipynb` stores 70 sparse memories in 100 blocks (10 active blocks per memory) and runs four experiments:

1. A brief cue to one memory drives that memory into persistent firing.
2. A cue to a second memory recruits a different set of blocks.
3. A second, stronger cue 150 ms after the first tests how the network responds to new input while it holds a memory.
4. Two simultaneous cues produce a mixed attractor. The notebook counts which blocks drop out or get recruited by cross-talk, and decodes the mixed state against all stored memories with a sparse (Lasso) fit.

The last section ("Debug Area") records the voltage of the four cells inside one active block, to show how the signal passes from input to output.
