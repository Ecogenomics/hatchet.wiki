

# Pick one genome for a specified rank
hatchet pick --domain bac -r f --tree release89/pplacer/gtdb_r89_bac120.refpkg/bac120_r89_unroot.pplacer.tree --msa release89/pplacer/gtdb_r89_bac120.refpkg/bac120_msa_r89.faa --taxonomy release89/taxonomy/gtdb_taxonomy.tsv --output_dir output/

Regenerate RED values file for the new pruned tree.
hatchet recreate_red --raw_tree release89/pplacer/gtdb_r89_bac120.refpkg/bac120_r89_unroot.pplacer.tree --pruned_tree <pruned_tree_from_pick> --red_file release89/mrca_red/gtdbtk_r89_bac120.tsv --output new_red_file.tsv

# Split Reference tree into lower ranks subtrees
hatchet split --reference_tree release89/pplacer/gtdb_r89_bac120.refpkg/bac120_r89_unroot.pplacer.tree --gtdb_taxonomy release89/taxonomy/gtdb_taxonomy.tsv --rank_to_split o --msa_reference release89/pplacer/gtdb_r89_bac120.refpkg/bac120_msa_r89.faa --domain bac --output_dir split_trees

# Regenerate RED values file for the new low level trees.
hatchet red_low --split_trees_dir split_trees/ --reference_tree release89/pplacer/gtdb_r89_bac120.refpkg/bac120_r89_unroot.pplacer.tree --red_file release89/mrca_red/gtdbtk_r89_bac120.tsv
