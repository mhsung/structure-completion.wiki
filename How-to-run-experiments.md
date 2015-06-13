## Preparing a new dataset

### 1. Create a mesh and label file directory for the new dataset

`($shape2pose)/data/1_input/($dataset_name)`

This directory should have both `off` and `gt` directories, which are mesh(.off) and label(.gt) file directories, respectively.

### 2. Create a information file directory for the new dataset

`($shape2pose)/data/0_body/($dataset_name)`

This directory should have following files:

* `regions.txt`: This file is for both *shape2pose* code and *cuboid-prediction* code.<br>
Each line shows part `(part_name) pnts 1`<br>
The first line part corresponds to label number 0, the next line corresponds to label number 1, and so on.

* `regions_symmetry.txt`: This file is for both *shape2pose* code and *cuboid-prediction* code.<br>
Each line shows a set of symmetric parts `(part_name_1) (part_name_2) ... (part_name_k)`<br>
All part names should appear in `regions.txt` file.<br>
If a part has no symmetric parts, it should also be written in a line without any other part name.

* `symmetry_groups.txt`: This file is only for *cuboid-prediction* code.<br>
In contrast to `regions_symmetry.txt` file which has symmetric part information for learning local classifiers,<br>
`symmetry_groups.txt` file has information of symmetric parts in terms of the part structure.<br>
For example, all legs of chairs are considered as symmetric each other when training local classifiers, but the front legs and rear legs are considered as separate symmetric groups in the part structure. <br>

Each symmetry group should be recorded in the following format:<br>
```
symmetry_group (rotation/reflection) (axis_index:[0,1,2])
single_label_indices (label_number_0 label_number_1 ... label_number_k)
pair_label_indices (label_number_pair_a_0 label_number_pair_b_0 ... label_number_pair_a_k label_number_pair_b_k)
```
A symmetry group can be either rotation group or reflection group.<br>
Axis index means part local axis index ([x, y, z] &rarr; [0, 1, 2]) of reflection plane normal or rotation axis.<br>
Single label indices indicate single parts which are symmetric in terms of the symmetry axis.<br>
Pair label indices indicate pair of parts which are symmetric in terms of the symmetry axis.<br>
Each pair of successive label numbers `label_number_pair_a_i label_number_pair_b_i` shows a (i-th) pair.<br>
A rotation symmetry group *MUST NOT* has pair label indices (currently not supported),<br>
and also a reflection symmetry group *MAY NOT* have pair label indices (optional).<br>

Ex)
```
symmetry_group reflection 0
single_label_indices 0
pair_label_indices 1 2 3 4
```
Let [+, +, +] indicates that a cuboid corner of part, which has position<br>
(center_x + 0.5 * size_x, center_y + 0.5 * size_y, center_z + 0.5 * size_z)<br>
The [-, +, +] corner of part with label 1 is symmetric with the [+, +, +] corner of part with label 2.<br>


## Training/testing local point classifiers

Make sure that all files are prepared as mentioned above.

1. **[IMPORTANT]** Copy `regions.txt` and `regions_symmetry.txt` files in `($shape2pose)/data/0_body/($dataset_name)` to `($shape2pose)/data/0_body`.<br>
Double check these files.

2. Make a `($dataset_name)_all.txt` file in `($shape2pose)/script/examples`.<br>
This file should have all mesh file names (without extension).<br>
If you train a subset of files, make the name list file with the subset.

3. **[IMPORTANT]** If you do cross-validation, copy `trainRegions_cv.py` and `predictRegions_cv.py` files to `trainRegions.py` and `predictRegions.py` in `($shape2pose)/script/scriptlibs`, respectively. <br> 
If you run for the subset of meshes and don't do cross-validation, copy `trainRegions_origin.py` and `predictRegions_origin.py` files to `trainRegions.py` and `predictRegions.py` in `($shape2pose)/script/scriptlibs`, respectively. <br>

4. For training, run the following command in `($shape2pose)/script`:
```
./train.py ($dataset_name) exp1_($dataset_name) examples/($dataset_name)_all.txt
```
5. For testing, run the following command in `($shape2pose)/script`:
```
./test.py ($dataset_name) exp1_($dataset_name) examples/($dataset_name)_all.txt
```