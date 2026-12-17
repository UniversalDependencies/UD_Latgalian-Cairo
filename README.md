# Summary

UD_Latgalian-Cairo is an example treebank to provide minimal dataset for Latgalian based on the Cairo sample sentences. Created by [AI Lab](http://ailab.lv) at Institute of Mathematics and Computer Science, University of Latvia.


# Introduction

This treebank was developed as a proof-of-concept by the team developing Latvian UD Treebank (UD_Latvian-LVTB). It contains the 20 Cairo example sentences and as far as we know is the only Latgalian treebank in existance.


# Acknowledgments

This work was supported by the State Research Programme's project [Research on Modern Latvian Language and Development of Language Technology](http://www.digitalhumanities.lv/projects/vpp-late/) under the grant agreement No. VPP-LETONIKA-2021/1-0006.


## References

* Pretkalniņa L., Rituma L., Saulīte B. Deriving enhanced Universal Dependencies from a hybrid dependency-constituency treebank. Proceedings of the 21sh International Conference Text, Speech, and Dialogue, LNCS, Vol. 11107, Springer Link, 2018, pp. 95-105


# Changelog

* 2027-05-15 v2.20
  * Changes in XPOS from upstream treebank.
  * Bugfixes, including translation of the last sentence.
  * _tikt_ is an AUX.
  
* 2025-11-15 v2.17
  * _byut_ is an AUX.
  
* 2025-05-15 v2.16
  * Introduced `ExtPos` feature.
  
* 2024-11-15 v2.15
  * Introduced `advmod:neg` for negation particles and `advmod:emph` for various other particles.
  * DET/PRON distinction is now done by lexeme, not by syntax tree.
  * Most of comparison constructions considered secondary predicative components in Latgalian are now `advcl` or `acl` in UD.

* 2024-05-15 v2.14
  * Initial release in Universal Dependencies.


<pre>
=== Machine-readable metadata (DO NOT REMOVE!) ================================
Data available since: UD v2.14
License: CC BY-SA 4.0
Includes text: yes
Parallel: cairo
Genre: grammar-examples
Lemmas: manual native
UPOS: converted from manual
XPOS: manual native
Features: converted from manual
Relations: converted from manual
Contributors: Pretkalniņa, Lauma; Nešpore-Bērzkalne, Gunta
Contributing: elsewhere
Contact: lauma@ailab.lv
===============================================================================
</pre>
