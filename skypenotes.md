# Cryptic notes from Skype call, Sept 8, 2016

why are column colors of rasters the same?

want: scatterplot of 

story: using only ripple data, we're able to detect replay

==> learned thing is structured (a la chen), which we can visualize using auxilliary position data
==> in the absence of everything else, we can detect replay

fig 1: Bayesian decoding matrix? with position...

need: statistics about replay data, and how they compare (fig 2)

K needs to try interatively re-training (bootstrap) 

focus-of-attention operator to electively identify replay

Q. do we do better when we remove 'noise'?
Q. do we find new structure if we remove structured data?


Kamran: Q how well do population bursts correspond to ripples? Another figure? See Csiscvari paper for some characterization... What percentage of pyramidal cells fire during ripples? That's what we get during Calcium imaging... Caleb says he has seen some of those numbers... 

In the direction of understanding non-significant (almost significant?) events, we can go clusterless decoding. Did Deng quantify overlap between clusterless replay and traditional analysis?

Is something going on with non-significant events, or are they simply due to fewer pyramidal cells, etc.?

Current significance test does not take co-firing into account!!?

Cell ID shuffling might cause spurious significance results

E: how many structures can we identify by iteratively pruning away significant / consistent events?

Kourosh removed book-ended zero events, and split events when two consecutive bins had zero.

======================

reverse signatures; when training on BVR, we have to test for these somehow. When training on ripple data, we can try a hierarchical switch approach

QQ. Why are Kourosh's position bins overrepresented at only one of the reward wells? I think I had about equal representation at both, but I was not very careful about place cell directionality

Cool: for cells clustered in sleep boxes (Kamran's sleep data), HMMs might give structured replay where Bayesian decoding failed.



