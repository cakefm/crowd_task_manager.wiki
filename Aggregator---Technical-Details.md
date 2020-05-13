# Aggregator - Technical Details

This article is a write-up of the technical details of the aggregator modules, with a focus on the XML aggregator. In our system we have two independent aggregator modules: one for dealing with form output data, and one for dealing with XML output data. The former works via a simple consensus voting system among all submitted form responses with a threshold for maximum allowed divisiveness, while the latter consists of a multiple tree alignment algorithm and a tree builder that uses a specialized form of consensus voting for determining the divisiveness per node in the submitted responses.

## Form Aggregator
blabla

## XML Aggregator
The XML aggregator is a culmination of multiple algorithms that work together to build the best possible XML tree given some responses. It consists of the following parts:
- Node distance function
- Pairwise sequence alignment algorithm
- Pairwise tree alignment algorithm
- Multiple tree alignment algorithm
- Tree builder with node consensus voting

We will go over these in order.

### Node distance function
The node distance function sits at the very bottom of the dependency chain: it is used in all of the other algorithms to determine the distance (not the similarity!) between two XML nodes. The implementation of this function can vary, and the default function to use can be overridden in the other algorithms, which is useful for testing. The default implementation scores the distance between two nodes based on differences in: tag name, attribute names, attribute values. A differing tag name will yield the biggest penalty (10). For the attributes, it will take the symmetric difference **D** between the sets of attribute names of both nodes and add a penalty based on the size of this set (4 * |**D**|). For the attributes in the intersection **I** of the two sets, it will compare the values and add a penalty if the value mismatches (2). These values may be subject to change based on the performance of the algorithms that use it.


### Pairwise sequence alignment algorithm
Next up in the dependency chain, we have the sequence alignment algorithm, which is directly and indirectly used by the two tree alignment algorithms. For the pairwise sequence alignment, several popular algorithms exist, mostly thanks to the need for pairwise sequence alignment in the bioinformatics industry for protein alignment. Regardless of this, one of the simplest algorithms was chosen for now to create a functioning proof of concept, namely the [Needleman-Wunsch](https://en.wikipedia.org/wiki/Needleman%E2%80%93Wunsch_algorithm) algorithm. For long sequences this algorithm is generally quite inefficient, but we will see in a bit that this does not really matter too much for our particular use case.

The actual implementation is slightly different from the one presented on Wikipedia, since this one scores based on similarity, while we actually use a distance function instead. So our algorithm tries to minimize the "score" instead of maximizing it. In addition, our algorithm trims potential gaps that may appear at the beginning and at the end, to ensure that the outputted sequence has length max(|A|, |B|), with A and B being the input sequences. Finally, our algorithm also returns the final minimized distance between the two sequences, which is mainly useful for verification and testing purposes. Below is a short overview of how the Needleman-Wunsch algorithm works.

#### Needleman-Wunsch overview
Needleman-Wunsch is a dynamic programming algorithm that aligns two sequences by checking the possible different alignments and scoring them based on a similarity (or distance) function. The way such an alignment works, is by introducing gaps in either sequences. Since we are dealing with a sequence of XML nodes, such a gap is represented by a "gap node" (`<gap/>`) in our case.

## Future Work
blabla