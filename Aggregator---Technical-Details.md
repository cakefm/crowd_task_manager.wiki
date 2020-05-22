# Aggregator - Technical Details

This article is a write-up of the technical details of the aggregator modules, with a focus on the XML aggregator. In our system we have two independent aggregator modules: one for dealing with form output data, and one for dealing with XML output data. The former works via a simple consensus voting system among all submitted form responses with a threshold for maximum allowed divisiveness, while the latter consists of a multiple tree alignment algorithm + several related algorithms and a tree builder that uses a specialized form of consensus voting for choosing a final node and for determining the divisiveness per node in the submitted responses.

## Form Aggregator
blabla

## XML Aggregator
The XML aggregator is a culmination of multiple algorithms that work together to approximate the best possible XML tree given some responses. It consists of the following parts:
- Node distance function
- Pairwise sequence alignment algorithm
- Pairwise tree alignment algorithm
- Multiple tree alignment algorithm
- Tree builder with node consensus voting

We will go over these in order, but before doing that, a motivation on why we should use such a "complicated" solution.

### Motivation
Why do we need all these algorithms to merge some XML? Well, there are a couple of points that play a role here:
- XML is a data structure that exists for a long time now: many parsing solutions exist for it. The semantically correct way to parse XML is in the form of a tree. Doing this allows one to easily query the data and preserve the data structure's integrity while modifying it.
- This code will be used for merging user responses, but also for aligning partial MEI score information to an MEI skeleton, since the needs for these two features have significant overlap. In fact, the code will define a standard across the entire project for dealing with XML node/sequence/tree distances and XML sequence/tree alignments, which will prevent the need for specific solutions and make the project more maintainable.
- Being able to align multiple XML trees and sequences is necessary in order to reasonably be able to compare user submissions, since we need a good enough correspondence between every node, as the responses may not always have the same length, or exact the same contents. 
- The child nodes of some node form a sequence, meaning that the order of the XML nodes (representing musical elements) is of importance, which makes sequence alignment a very suitable approach. Another big benefit of using a sequence alignment algorithm is that it naturally defines the distance between two sequences, which gives us a more precise definition of the distance between two sequences, namely the distance between their aligned counterparts
- Since we parse the underlying structure correctly, these algorithms allow us to build a final tree node-by-node, which allows us to consider different parts of multiple alignment candidates (e.g. user submissions) individually.
- Finally, this approach is modular: we can use different distance functions to change what is prioritized for alignment, different consensus methods to change how the final tree is built up, and perhaps even different alignment methods to increase performance.



### Node distance function
The node distance function sits at the very bottom of the dependency chain: it is used in all of the other algorithms to determine the distance (not the similarity!) between two XML nodes. The implementation of this function can vary, and the default function to use can be overridden in the other algorithms, which is useful for testing. The default implementation scores the distance between two nodes based on differences in: tag name, attribute names, attribute values. A differing tag name will yield the biggest penalty (10). For the attributes, it will take the symmetric difference **D** between the sets of attribute names of both nodes and add a penalty based on the size of this set (4 * |**D**|). For the attributes in the intersection **I** of the two sets, it will compare the values and add a penalty if the value mismatches (2). These values may be subject to change based on the performance of the algorithms that use it.


### Pairwise sequence alignment algorithm
Next up in the dependency chain, we have the sequence alignment algorithm, which is directly and indirectly used by the two tree alignment algorithms. For the pairwise sequence alignment, several popular algorithms exist, mostly thanks to the need for pairwise sequence alignment in the bioinformatics industry for protein alignment. Regardless of this, one of the simplest algorithms was chosen for now to create a functioning proof of concept, namely the [Needleman-Wunsch](https://en.wikipedia.org/wiki/Needleman%E2%80%93Wunsch_algorithm) algorithm. For long sequences this algorithm is generally quite inefficient, but we will see in a bit that this does not really matter too much for our particular use case.

The actual implementation is slightly different from the one presented on Wikipedia, since this one scores based on similarity, while we actually use a distance function instead. So our algorithm tries to minimize the "score" instead of maximizing it. In addition, the input in our algorithm gets padded with "gap" elements (see explanation later) to be the same length. Also, our algorithm trims potential gaps that may appear at the beginning and at the end, to ensure that the outputted sequence has length max(|A|, |B|), with A and B being the input sequences. Finally, our algorithm also returns the final minimized distance between the two sequences, which is mainly useful for verification and testing purposes. Below is a short overview of how the Needleman-Wunsch algorithm works.

#### Needleman-Wunsch overview
Needleman-Wunsch is an exact dynamic programming algorithm that aligns two sequences by checking the possible different alignments and scoring them based on a similarity (or distance) function. The way such an alignment works, is by introducing gaps in either sequences (since we are dealing with a sequence of XML nodes, such a gap is represented by a `<gap/>` in our case). In order to find the best alignment, it needs to find all possible "shifts" of the sequences compared to one another, but naturally this will create many alignments solutions, and this is where the "dynamic programming" part comes in, as it makes use of a table to store already determined alignment distances. The algorithm identifies three possible events as it visits the nodes in both sequences:
- **Match**: the distance between the two nodes is 0
- **Insertion**: the distance between the two nodes is non-zero, a gap is introduced in sequence `B`
- **Deletion**: the distance between the two nodes is non-zero, a gap is introduced in sequence `A`

Naturally, the last two events are quite similar. Introducing a gap has a cost associated with it. The algorithm considers a trade-off between the cost of a mismatch (a non-zero node distance) and the cost of inserting a gap, and the dynamic programming table is built with this in mind. The two axis represent sequence `A` and sequence `B`, hence the table has shape `(|A|, |B|)`. Each `i, j` entry in the table corresponds to a minimum distance event choice at that point in the two sequences. If you consider the leftmost column or top row, they both represent a full shift of one sequence compared to the other, with the `i` respectively `j` value determining the amount of shift of `A` respectively `B`. Thinking about it, this makes sense, because these row and column represent a gap at the beginning of the sequences, and they are initialized as such, with `index * gap cost`. After this, the entries are filled as above.

When rebuilding the optimally aligned sequences, the algorithm starts at the bottom right of the table. It then either moves left, left+up, or up, depending on which of insertion, match or deletion generated the lowest additional distance. It has to recalculate the choices at that point for this, and then decides based on which choice was the best. Usually it stays rather close to the diagonal, due to the assumption that sequences that are being aligned do have some similarity in structure. The rebuilding process is done when the algorithm arrives at the top left, at `i=0`, `j=0`. This means that when it moves left at some point, it will also have to move up at some other point. It also means that building the alignment can have more iterations than the length of the two sequences. For two identical sequences, it should always choose up-left as the optimal choice, thus only traversing the diagonal.

### Pairwise tree alignment algorithm
Since we are dealing with trees instead of sequences, we will need more than just a sequence alignment algorithm. The tree alignment algorithm performs the sequence alignment recursively on every group of child nodes, starting at the root. The XML data is a tree in essence, but the order of the children matters as well, so every group of children of some node in the tree is a sequence. The algorithm takes as input (the roots of) two XML trees `tA` and `tB`, and operates as follows:
1. Take the child sequence of both roots and align these
2. Replace the original children by the newly aligned child sequences for both `tA` and `tB`
3. For every pair of children in the aligned sequences perform 1. again recursively
4. Return the distance

This is the part that will turn it into an approximation rather than a global optimum, because a misalignment further down the tree will not propagate back to decisions made earlier in the tree.

### Multiple tree alignment algorithm

### Tree builder with node consensus voting

## Future Work
blabla