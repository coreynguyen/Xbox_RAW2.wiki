# RAW2 on Xbox Wiki

Welcome to the wiki for *RAW2* (WWE Raw 2) on the Xbox. This wiki focuses on the game's file formats, particularly the archive format (FPK) and model format (FML). The term "Fool" appears frequently in file magics and extensions (e.g., Fool Package = FPK, Fool Model = FML), which may be an internal codename or engine reference, possibly tied to wrestling themes or the developer's tooling.

This wiki is derived from reverse-engineering efforts based on provided MaxScript code for importing/exporting models and unpacking archives. All structures are little-endian (as indicated by flags like 0x20000000 in FPK).

## Table of Contents
- [FPK File Format (Archives)](#fpk-file-format-archives)
- [FML File Format (Models)](#fml-file-format-models)
- [Additional Notes](#additional-notes)

## FPK File Format (Archives)

FPK files are archives used to store game assets, including models, textures, and other data. They support hierarchical directories and files. The format starts with a magic identifier and date/version stamp, followed by a header, directory entries, file entries, and then the raw data blob.

The overall structure:
- Header (fixed size)
- Directory entries (variable, based on num_dirs)
- File entries (variable, based on num_files)
- Data blob (starts immediately after entries; offsets are relative to this point)

### Main Header (FoolPackage_t + FoolPackageHeaderV2_t)

| Relative Address | Data Size | Variable Name | Comment |
|------------------|-----------|---------------|---------|
| 0x00 | uint32 (4 bytes) | fileID | Magic identifier. Always 0xF001FFFF (or -268304385 signed). Invalid if mismatched. |
| 0x04 | uint32 (4 bytes) | dateStamp | Date/version stamp. Version extracted as (dateStamp & 0x00FF0000) >> 16. Only version 2 supported. Example: 0x20030107 for 2003/01/07. |
| 0x08 | uint32 (4 bytes) | flag4 | Endian flag. 0x20000000 indicates little-endian. |
| 0x0C | uint32 (4 bytes) | num_dirs | Number of directories (including root). |
| 0x10 | uint32 (4 bytes) | num_files | Total number of files across all directories. |
| 0x14 | uint32[3] (12 bytes) | reserved | Always 0x00, 0x00, 0x00. Padding or unused. |

### Directory Entry (FoolPackageDir_t) - Repeated num_dirs times

Each directory entry is 28 bytes. Directories are hierarchical; subdirs are recursive.

| Relative Address | Data Size | Variable Name | Comment |
|------------------|-----------|---------------|---------|
| 0x00 | char[20] (20 bytes) | name | Null-terminated string (filename or dir name). Padded with 0x00. Root may be named "___RootDirectory___" internally. |
| 0x14 | uint16 (2 bytes) | num_subdirs | Number of subdirectories in this dir. |
| 0x16 | uint16 (2 bytes) | num_files | Number of files in this dir (not recursive). |
| 0x18 | uint32 (4 bytes) | subdir_ptr | Reserved for runtime memory pointers (ignored in file). |
| 0x1C | uint32 (4 bytes) | file_ptr | Reserved for runtime memory pointers (ignored in file). |

### File Entry (FoolPackageFile_t) - Repeated num_files times

Each file entry is 28 bytes. Files are listed in directory order.

| Relative Address | Data Size | Variable Name | Comment |
|------------------|-----------|---------------|---------|
| 0x00 | char[20] (20 bytes) | name | Null-terminated string (filename). Padded with 0x00. |
| 0x14 | uint32 (4 bytes) | offset | Offset to file data, relative to start of data blob (after all headers/entries). |
| 0x18 | uint32 (4 bytes) | length | Size of file data in bytes. |

### Data Blob
- Starts immediately after the last file entry.
- Raw binary data for all files, concatenated in the order of file entries.
- No compression or encryption observed.

## FML File Format (Models)

FML files contain 3D model data, including vertices, normals, UVs, faces, bones, materials, and textures. The format uses multiple buffers for efficient storage. Vertices and UVs share buffer3 (positions first, then UVs). Weights and bone IDs are in buffer1 (quartets). Indices point to maps rather than direct verts.

The overall structure:
- Header (28 bytes)
- Buffer1 (weights/colors, 4 bytes each)
- Buffer2 (normals, 6 bytes each)
- Faces (2 bytes each)
- Buffer3 (verts + UVs, 12 bytes each)
- Index maps (12 bytes each)
- Joint names (16 bytes each)
- Texture names (32 bytes each)
- Material names (30 bytes each)
- Meshes (18 bytes each)
- Objects (68 bytes each)

### Main Header (fml_t)

| Relative Address | Data Size | Variable Name | Comment |
|------------------|-----------|---------------|---------|
| 0x00 | int32 (4 bytes) | magic | Always -268304432 (0xF001FFD0). |
| 0x04 | uint32 (4 bytes) | date | Date stamp. Example: 0x20030107 (2003/01/07). |
| 0x08 | uint16 (2 bytes) | indexCount | Number of face indices (faces.count). |
| 0x0A | uint16 (2 bytes) | unk04 | Unknown (often 0). |
| 0x0C | uint16 (2 bytes) | buffer1Count | Number of entries in buffer1 (weights/colors). |
| 0x0E | uint16 (2 bytes) | buffer2Count | Number of entries in buffer2 (normals). |
| 0x10 | uint16 (2 bytes) | buffer3Count | Number of entries in buffer3 (verts + UVs). |
| 0x12 | uint16 (2 bytes) | boneCount | Number of objects/bones (objs.count). |
| 0x14 | uint16 (2 bytes) | unk07 | Number of meshes (meshes.count). |
| 0x16 | uint16 (2 bytes) | vertCount | Number of index maps (index.count). |
| 0x18 | uint8 (1 byte) | nameBlock0 | Number of joint names. |
| 0x19 | uint8 (1 byte) | nameBlock1 | Number of texture names. |
| 0x1A | uint8 (1 byte) | materialCnt | Number of materials. |
| 0x1B | uint8 (1 byte) | nameBlock3 | Number of joint names (redundant?). |

### Buffer1 Entries - Repeated buffer1Count times
Each entry is 4 bytes (uint8[4]). Used for weights (0-255) or colors (RGBA).

| Relative Address | Data Size | Variable Name | Comment |
|------------------|-----------|---------------|---------|
| 0x00 | uint8[4] (4 bytes) | data | Quartet: bone IDs or weights/colors. Bone IDs: -1 = none. Weights: normalized to /255.0. |

### Buffer2 Entries - Repeated buffer2Count times
Each entry is 6 bytes (int16[3]). Normals, scaled by /32767.0.

| Relative Address | Data Size | Variable Name | Comment |
|------------------|-----------|---------------|---------|
| 0x00 | int16[3] (6 bytes) | normal | X, Y, Z (normalized vector). |

### Faces - Repeated indexCount times
Each is uint16 (2 bytes). Indices into the index map (not direct verts).

| Relative Address | Data Size | Variable Name | Comment |
|------------------|-----------|---------------|---------|
| 0x00 | uint16 (2 bytes) | faceIndex | Pointer to fmlIndexMap_t (0-based). |

### Buffer3 Entries - Repeated buffer3Count times
Each entry is 12 bytes (float[3]). First block: positions. Second block: UVs (appended after positions).

| Relative Address | Data Size | Variable Name | Comment |
|------------------|-----------|---------------|---------|
| 0x00 | float[3] (12 bytes) | vector | X, Y, Z (position or UV; UVs have Z=0). |

### Index Map (fmlIndexMap_t) - Repeated vertCount times
Each is 12 bytes. Maps face indices to buffer offsets.

| Relative Address | Data Size | Variable Name | Comment |
|------------------|-----------|---------------|---------|
| 0x00 | uint16 (2 bytes) | vertex | Offset in buffer3 (positions). |
| 0x02 | uint16 (2 bytes) | normal | Offset in buffer2. |
| 0x04 | uint16 (2 bytes) | tvertex | Offset in buffer3 (UVs; after positions). |
| 0x06 | uint16 (2 bytes) | vcolor | Offset in buffer1 (colors). |
| 0x08 | uint16 (2 bytes) | boneid | Offset in buffer1 (bone IDs quartet). |
| 0x0A | uint16 (2 bytes) | weight | Offset in buffer1 (weights quartet). |

### Joint Names - Repeated nameBlock0 times
Each is char[16] (16 bytes, null-terminated).

| Relative Address | Data Size | Variable Name | Comment |
|------------------|-----------|---------------|---------|
| 0x00 | char[16] (16 bytes) | joint_name | Bone/joint name. |

### Texture Names (fmlTextureName_t) - Repeated nameBlock1 times
Each is 32 bytes.

| Relative Address | Data Size | Variable Name | Comment |
|------------------|-----------|---------------|---------|
| 0x00 | char[16] (16 bytes) | texture_name | Texture display name. |
| 0x10 | char[16] (16 bytes) | material_name | Filename (e.g., without .dds). |

### Material Names (fmlMaterialName_t) - Repeated materialCnt times
Each is 30 bytes.

| Relative Address | Data Size | Variable Name | Comment |
|------------------|-----------|---------------|---------|
| 0x00 | char[16] (16 bytes) | name | Material name. |
| 0x10 | uint8[14] (14 bytes) | unk08 | Properties: [1]=spec level (0-255), [2-4]=ambient RGB, [5-7]=diffuse RGB, [8-10]=specular RGB, [11]=texture index (0-based, -1=none), [12-14]=emissive RGB. |

### Meshes (fmlMesh_t) - Repeated unk07 times
Each is 18 bytes.

| Relative Address | Data Size | Variable Name | Comment |
|------------------|-----------|---------------|---------|
| 0x00 | uint8 (1 byte) | index | Material index (0-based). |
| 0x01 | int8[8] (8 bytes) | bone_palette | Bone IDs (up to 8; -1=unused). |
| 0x09 | uint8 (1 byte) | unk11 | Unknown (often 0). |
| 0x0A | uint16[4] (8 bytes) | num_faces | Face counts per weight layer: [1]=1-bone, [2]=2-bone, [3]=3-bone, [4]=4-bone. Values are vertex counts (div by 3 for tris). |

### Objects (fmlObject_t) - Repeated boneCount times
Each is 68 bytes. Represents hierarchy nodes (meshes or bones).

| Relative Address | Data Size | Variable Name | Comment |
|------------------|-----------|---------------|---------|
| 0x00 | char[16] (16 bytes) | name | Object name. |
| 0x10 | float[4][3] (48 bytes) | transform | Matrix rows: row1 (X axis), row2 (Y), row3 (Z), row4 (position). |
| 0x40 | uint8 (1 byte) | num_meshes | Number of sub-meshes. |
| 0x41 | uint8 (1 byte) | num_children | Number of child objects. |
| 0x42 | uint16 (2 bytes) | unk19 | Unknown (often 0). |

## Additional Notes
- **Coordinate System**: X=forward, Y=up, Z=right (swapped in import/export for Max: [x, -z, y]).
- **Scaling**: Default import scale ~3.93701 (likely inches to cm or game units).
- **Weights**: Normalized (sum to 1.0); up to 4 per vertex.
- **Textures**: Referenced as .tga or .dds; paths relative or internal.
- **Tools**: The provided MaxScript can import/export FML and unpack FPK. For packing, see `pack_fpk` function (incomplete in code).
- **Versioning**: Only FPK v2 and FML date 20030107 confirmed.
- **Credits**: Based on script by Corey Nguyen (mariokart64n).