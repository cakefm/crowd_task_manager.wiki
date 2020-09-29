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

The actual implementation is slightly different from the one presented on Wikipedia, since this one scores based on similarity, while we actually use a distance function instead. So our algorithm tries to minimize the "score" instead of maximizing it. In addition, the input in our algorithm gets padded with "gap" elements (see explanation later) to be the same length. Also, our algorithm trims potential gaps that may appear at the beginning and at the end, to ensure that the outputted sequences do not contain unnecessary elements. Finally, our algorithm also returns the final minimized distance between the two sequences, which is mainly useful for verification and testing purposes. Below is a short overview of how the Needleman-Wunsch algorithm works.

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
Since we can have multiple user submissions for a single, ideally more than just two, we have to support multiple alignment as well. Multiple alignment is known to be NP-hard if the number of participating sequences (or trees in our case) is unbounded, and can be prohibitively expensive to fully solve even with a limited number of trees, since all possible alignment combinations have to be checked. 

For now, a simple approximation scheme for multiple alignment has been implemented, adapted to our use case of trees, called [star alignment](http://user.ceng.metu.edu.tr/~tcan/ceng465/Spring2006/Schedule/week5_review.pdf). The gist is that we find the tree with the smallest distance to all other trees, call this the center, and then align the nearest trees one at a time to it, while propagating existing gaps over the new trees.

### Tree builder with node consensus voting
Once we have the aligned user submissions, we essentially know that all of them will have exact the same tree structure, with as good of a correspondence as possible with the given algorithms. This being the case, we can simply iterate over all the trees simultaneously and determine for each "row" of corresponding nodes which one we should pick for the final tree.

Deciding on which node to pick is slightly more complicated than just performing a majority vote, since we have to take into account that there could be minor differences between the nodes and their attributes that make the provided submissions nearly "correct", but not entirely. It would be unreasonable to expect that users will submit exact the same XML snippets; this is partially solved by the fact that we parse the XML, so things like order of attributes and other features of the data structure without any semantics will not really sit in the way. 

Still, we would like submissions with minor differences to contribute to the final result meaningfully, instead of completely discarding a portion of them right away, more so because we don't exactly know what the meaning of "correct" is beforehand; the point of our system is to converge to that, and obtaining as much information from the user submissions as possible makes this much easier.

We can achieve this by working with distances. We already have the methods to determine distances between nodes, since we needed such a notion of distance between nodes for the alignment algorithms. To pick the best node at some particular point in the tree, we would like to find the node that has the smallest overall distance to all other nodes. We can do this by summing up the distance to each other node for every node, and then picking the node with the smallest cumulative distance. 

Obviously, when the submissions are very divided, this will not yield a good result. So in addition, we need a way to determine the quality of our decision. In a sense, we want to know whether the nodes cluster around our chosen "best" node, or are rather spread out. For this, we can look around 1 standard deviation (std) around the best node, and count what portion of the total amount of nodes is within this range regarding their cumulative distance. The idea behind it works like this, and may be somewhat counter-intuitive: 
- The std depends on the distribution of the cumulative distances, and the cumulative distance is a measure of how close one node is to "the group". If they are all very similar, it means that the nodes are rather evenly spaced out, indicating that there is divisiveness. Thus, 1 std will cover a relatively small range, containing just few nodes.
- If the cumulative distances vary wildly, it means that the nodes are rather clustered. In this case, 1 std may cover a relativel larger range, and we may find that many nodes agree with the best node then.

Here are some arguments for why we should do it like this:
- This approach is scale-agnostic. We don't need to know anything about the absolute distances between the nodes and set arbitrary distance thresholds, we just need to set a ratio of what portion of the nodes we need to fall into this 1 std range, which is very similar to setting a threshold for a majority voting system.
- One could argue that the downside is that we rely on having "clustering" in the user submissions, but in all honesty this is indeed exactly what we are looking for. Even if it is just single pitch attribute of a node, we would not want 5 users to all disagree about the pitch of this note. We would like at least a couple of them to agree, and this is what the given scheme facilitates really well. In that sense, it's basically a majority vote system with some flexibility around the majority.
- On the "node level" it is also much more reasonable to expect identical entries than on the "tree level".

Regarding the threshold, we put this to `0.6` by default, which is slightly over half, but it can be adjusted in the system's configuration. This threshold however, is per node. When building the final tree, we repeat this thresholding procedure for every node. In the end, we'll have a tree of best nodes, and for each node we will know whether consensus was reached according to this threshold. The system will keep the task open and keep collecting user submissions until each and every node in the tree has reached consensus. Only then we consider the task to be finished, which means that the snippet of MEI is ready to be put back into the measure in the MEI of the score it came from.


## Example
Since this is a pretty big system with a lot of steps, it's nice to have some high level examples of use cases and what would happen in certain scenarios.

### Scenario 1: Tasks - Three user submissions
Say we have some arbitrary task for a single-measure slice of the full MEI, lets see what happens after three users manage to produce an output to this task. The following MEI snippet is what each user received:
```
<staff xml:id="staff-0000001493882169" n="1">
    <layer xml:id="layer-0000000065736864" n="1">
        <chord xml:id="chord-0000001651433660" dur="16" stem.dir="up">
            <artic xml:id="artic-0000001956355049" artic="stacc" />
            <note xml:id="note-0000000897104704" oct="4" pname="f" />
            <note xml:id="note-0000000788785289" oct="4" pname="a" />
        </chord>
        <rest xml:id="rest-0000000900453194" dur="16" />
        <rest xml:id="rest-0000000263239287" dur="8" />
    </layer>
</staff>
```

This piece of MEI corresponds to the first part of last measure of [this sheet](https://cdn.discordapp.com/attachments/656150376910815248/695200427490279424/IMSLP109835-PMLP30951-sibley.1802.1525.beethoven.andante.fmajor.pdf), to keep things small and readable. You can clearly see the tree structure of MEI in this, with several levels of nesting. Note that all non-descriptive attributes, such as ids (`xml:id` here), will be ignored by the system. Here is a picture of the part of the sheet it describes, for clarity:

![](https://i.imgur.com/EbHVCaw.png)

Now, lets see what our three users have submitted:


<table>
<tr>
<th>User 1</th>
<th>User 2</th>
<th>User 3</th>
</tr>
<tr>
<td>
<pre>
&lt;staff xml:id="staff-0000001493882169" n="1"&gt;
    &lt;layer xml:id="layer-0000000065736864" n="1"&gt;
        &lt;note xml:id="note-0000000897104705" oct="4" pname="f" /&gt;
        &lt;chord xml:id="chord-0000001651433660" dur="16" stem.dir="up"&gt;
            &lt;artic xml:id="artic-0000001956355049" artic="stacc" /&gt;
            &lt;note xml:id="note-0000000897104704" oct="4" pname="f" /&gt;
            &lt;note xml:id="note-0000000788785289" oct="4" pname="a" /&gt;
        &lt;/chord&gt;
        &lt;rest xml:id="rest-0000000900453194" dur="16" /&gt;
        &lt;rest xml:id="rest-0000000263239287" dur="8" /&gt;
        &lt;note xml:id="note-0000000897104706" dur="16" oct="4" pname="f" /&gt;
    &lt;/layer&gt;
&lt;/staff&gt;
</pre>
</td>
<td>
<pre>
&lt;staff xml:id="staff-0000001493882169" n="1"&gt;
    &lt;layer xml:id="layer-0000000065736864" n="1"&gt;
        &lt;chord xml:id="chord-0000001651433660" dur="16" stem.dir="up"&gt;
            &lt;artic xml:id="artic-0000001956355049" artic="stacc" /&gt;
            &lt;note xml:id="note-0000000897104704" oct="4" pname="f" /&gt;
            &lt;note xml:id="note-0000000788785289" oct="4" pname="a" /&gt;
        &lt;/chord&gt;
        &lt;rest xml:id="rest-0000000900453194" dur="16" /&gt;
        &lt;rest xml:id="rest-0000000263239287" dur="8" /&gt;
    &lt;/layer&gt;
&lt;/staff&gt;
</pre>
</td>
<td>
<pre>
&lt;staff xml:id="staff-0000001493882169" n="1"&gt;
    &lt;layer xml:id="layer-0000000065736864" n="1"&gt;
        &lt;chord xml:id="chord-0000001651433660" dur="16" stem.dir="up"&gt;
            &lt;artic xml:id="artic-0000001956355049" artic="stacc" /&gt;
            &lt;note xml:id="note-0000000897104704" oct="4" pname="g" /&gt;
            &lt;note xml:id="note-0000000788785289" oct="4" pname="a" /&gt;
        &lt;/chord&gt;
        &lt;rest xml:id="rest-0000000900453194" dur="16" /&gt;
        &lt;rest xml:id="rest-0000000263239287" dur="8" /&gt;
        &lt;note xml:id="note-0000000897104706" dur="16" oct="4" pname="f" /&gt;
    &lt;/layer&gt;
&lt;/staff&gt;
</pre>
</td>
</tr>
</table>

As we can see, user 1 chose to insert an extra note right before the chord. Slightly harder to see, user 3 decided to change the pitch of one of the chord notes from f to g. Whether this makes sense musically or not is irrelevant for now, as we want to look at the next steps of the algorithm. Two users, user 1 and user 3 added a note right after the two rests.

So to recap and clarify, we have three changes compared to the original:
- Note insertion before chord by user 1
- Note pitch change inside chord by user 3
- Note insertion after chord by user 1 and user 3

Indeed, user 2 did not make any changes and believes the initial snippet to be correct. Note how we don't have a good correspondence between the user submissions, we don't exactly know which line corresponds to which among them, because they consist of a different number of lines.

To solve that problem, the aligner will decide on a minimum cost alignment. It is smart enough to determine that moving the submissions of user 2 and user 3 down by one line at the point of insertion that user 1 made will produce an alignment with good correspondence. As a result, the submissions for user 2 and 3 will get receive a new "gap" element exactly at that spot. It will also make sure that user 2's submission is aligned to the other two, because user 2 did not insert a note after the two rests.

<table>
<tr>
<th>User 1</th>
<th>User 2</th>
<th>User 3</th>
</tr>
<tr>
<td>
<pre>
&lt;staff xml:id="staff-0000001493882169" n="1"&gt;
    &lt;layer xml:id="layer-0000000065736864" n="1"&gt;
        &lt;note xml:id="note-0000000897104705" dur="16" oct="4" pname="f" /&gt;
        &lt;chord xml:id="chord-0000001651433660" dur="16" stem.dir="up"&gt;
            &lt;artic xml:id="artic-0000001956355049" artic="stacc" /&gt;
            &lt;note xml:id="note-0000000897104704" oct="4" pname="f" /&gt;
            &lt;note xml:id="note-0000000788785289" oct="4" pname="a" /&gt;
        &lt;/chord&gt;
        &lt;rest xml:id="rest-0000000900453194" dur="16" /&gt;
        &lt;rest xml:id="rest-0000000263239287" dur="8" /&gt;
        &lt;note xml:id="note-0000000897104706" dur="16" oct="4" pname="f" /&gt;
    &lt;/layer&gt;
&lt;/staff&gt;
</pre>
</td>
<td>
<pre>
&lt;staff xml:id="staff-0000001493882169" n="1"&gt;
    &lt;layer xml:id="layer-0000000065736864" n="1"&gt;
        &lt;gap/&gt;
        &lt;chord xml:id="chord-0000001651433660" dur="16" stem.dir="up"&gt;
            &lt;artic xml:id="artic-0000001956355049" artic="stacc" /&gt;
            &lt;note xml:id="note-0000000897104704" oct="4" pname="f" /&gt;
            &lt;note xml:id="note-0000000788785289" oct="4" pname="a" /&gt;
        &lt;/chord&gt;
        &lt;rest xml:id="rest-0000000900453194" dur="16" /&gt;
        &lt;rest xml:id="rest-0000000263239287" dur="8" /&gt;
        &lt;gap/&gt;
    &lt;/layer&gt;
&lt;/staff&gt;
</pre>
</td>
<td>
<pre>
&lt;staff xml:id="staff-0000001493882169" n="1"&gt;
    &lt;layer xml:id="layer-0000000065736864" n="1"&gt;
        &lt;gap/&gt;
        &lt;chord xml:id="chord-0000001651433660" dur="16" stem.dir="up"&gt;
            &lt;artic xml:id="artic-0000001956355049" artic="stacc" /&gt;
            &lt;note xml:id="note-0000000897104704" oct="4" pname="g" /&gt;
            &lt;note xml:id="note-0000000788785289" oct="4" pname="a" /&gt;
        &lt;/chord&gt;
        &lt;rest xml:id="rest-0000000900453194" dur="16" /&gt;
        &lt;rest xml:id="rest-0000000263239287" dur="8" /&gt;
        &lt;note xml:id="note-0000000897104706" dur="16" oct="4" pname="f" /&gt;
    &lt;/layer&gt;
&lt;/staff&gt;
</pre>
</td>
</tr>
</table>

Note that even though user 3 decided to change a note in the chord, the aligner still managed to understand that regardless of that change, this particular alignment gives the best correspondence. A more technical description closer to how the aligner thinks: the cost of introducing new gaps to indicate that new elements should be added there is higher than just corresponding the mismatching notes with each other, since the difference between them is so small (just a single attribute is different). The same holds for the insertion after the two rests, where a gap element was created for user 2.

Now that we have a one-to-one correspondence between all the trees, we can start voting on options. For nearly all the notes, nothing will change at all. For the other cases:
- Insertion before chord: only the first user inserted an extra note, the other two users did not. The element that will be chosen in this case will be the gap. Gaps get filtered out at the very end, so this is equivalent to omitting that "wrongfully" inserted note.
- Pitch change: User 3 changed the pitch of one of the chord notes, however user 1 and 2 did not make that same change, which we know thanks to our alignment which gave use the best correspondence. This means that the system will choose not to change the pitch of that note in the final result.
- Insertion after chord: Since two users out of three indicated that this change was necessary, the change will actually be present in the final result.

Thus, we end up with this tree:
```
<staff xml:id="staff-0000001493882169" n="1">
    <layer xml:id="layer-0000000065736864" n="1">
        <gap/>
        <chord xml:id="chord-0000001651433660" dur="16" stem.dir="up">
            <artic xml:id="artic-0000001956355049" artic="stacc" />
            <note xml:id="note-0000000897104704" oct="4" pname="f" />
            <note xml:id="note-0000000788785289" oct="4" pname="a" />
        </chord>
        <rest xml:id="rest-0000000900453194" dur="16" />
        <rest xml:id="rest-0000000263239287" dur="8" />
        <note xml:id="note-0000000897104706" dur="16" oct="4" pname="f" />
    </layer>
</staff>
```

Which will be further trimmed down to this final result by removing the gaps:
```
<staff xml:id="staff-0000001493882169" n="1">
    <layer xml:id="layer-0000000065736864" n="1">
        <chord xml:id="chord-0000001651433660" dur="16" stem.dir="up">
            <artic xml:id="artic-0000001956355049" artic="stacc" />
            <note xml:id="note-0000000897104704" oct="4" pname="f" />
            <note xml:id="note-0000000788785289" oct="4" pname="a" />
        </chord>
        <rest xml:id="rest-0000000900453194" dur="16" />
        <rest xml:id="rest-0000000263239287" dur="8" />
        <note xml:id="note-0000000897104706" dur="16" oct="4" pname="f" />
    </layer>
</staff>
```

Which is equivalent to how we started aside from the insertion after the two rests. It follows that the performance of the system greatly depends on the amount of user submissions. The more submissions we get for a task, the better the algorithm knows how to build the final result, because most users will submit very similar XML snippets anyway, while the alignment will take care of accounting for the minor differences and maintaining correspondence, with the goal of being to determine the most "popular" changes, that are most likely to make sense. Note that for the sake of simplicity we pretended to use a majority voting scheme for choosing the right nodes here. The next example will show how our system will deal with divisiveness (e.g. what would happen if the note after the two rests has slightly different attributes between user 1 and user 3).

## Future Work
blabla