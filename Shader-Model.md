# Vertex Shader
|        |         |  |vs 1.0|vs 1.1|vs 2.0 |
|--------|---------|--|------|------|-------|
|Operator|Total    |  |128   |128   |256    |
|Register|Temporary|RW|12 / 3|12 / 3|       |
|        |Input    |RO|16 / 1|16 / 1|       |
|        |Constant |RO|96 / 1|96 / 1|256 / 1|
|        |Address  |WO|0     |1     |       |
|        |Texture  |WO|8     |8     |       |
|        |Attribute|WO|2     |2     |       |
|        |Raster   |WO|3     |3     |       |
# Pixel Shader
|        |         |  |ps 1.0|ps 1.1    |ps 1.2    |ps 1.3    |ps 1.4|ps 2.0|
|--------|---------|--|------|----------|----------|----------|------|------|
|Operator|Texture  |  |4     |4         |4         |4         |6 x 2 |32    |
|        |Blend    |  |8     |8         |8         |8         |8 x 2 |64    |
|        |Total    |  |8     |12        |12        |12        |14 x 2|96    |
|Register|Temporary|RW|2 / 2 |2 / 2     |2 / 2     |2 / 2     |6 / 3 |12 / 3|
|        |Input    |RO|2 / 1 |2 / 2     |2 / 2     |2 / 2     |2 / 2 |2 / 1 |
|        |Constant |RO|8 / 2 |8 / 2     |8 / 2     |8 / 2     |8 / 2 |32 / 2|
|        |Texture  |RO|4 / 1 |4 / 2 (RW)|4 / 3 (RW)|4 / 3 (RW)|6 / 1 |8 / 1 |
# History
## ps 1.1
* the Input Register has 2 read port.
* the Texture Register has 2 read port and read-write.
* the Destination Register can be co-issued.
* the TEX depends Total operations.
* the TEXBEM reduce to 1 from 2 operations.
## ps 1.2
* the Texture Register has 3 read port and read-write.
* Added CMP / DP4 arithmetic instruction.
* Added TEXDP3 / TEXDP3TEX / TEXM3x3 / TEXREG2RGB texture instruction.
## ps 1.3
* Added TEXM3x2DEPTH texture instruction.
## ps 1.4
* the Texture Register has 1 read port and read only.
* Remove all texture instructions, except TEXCRD / TEXDEPTH / TEXKILL / TEXLD.
