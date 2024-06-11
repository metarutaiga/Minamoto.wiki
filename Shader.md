|Extension          |Year      |Card              |Reference|
|-------------------|----------|------------------|---------|
|Texture Environment|11/02/1999|NVIDIA RIVA TNT   |[Link](https://developer.download.nvidia.com/assets/gamedev/docs/combiners.pdf)|
|Register Combiner  |11/02/1999|NVIDIA GeForce 256|[Link](https://developer.download.nvidia.com/assets/gamedev/docs/combiners.pdf)|
|Vertex Array Range |03/08/2000|NVIDIA GeForce 256|[Link](https://developer.download.nvidia.com/assets/gamedev/docs/VAR_fence.pdf)|
|Vertex Program     |11/15/2000|NVIDIA GeForce 3  |         |
|Texture Shaders    |03/??/2001|NVIDIA GeForce 3  |         |

|Language|Year      |Company. |
|--------|----------|---------|
|nvparse |11/15/2001|NVIDIA   |
|Cg      |06/13/2002|NVIDIA   |
|HLSL    |12/12/2002|Microsoft|

|        |         |  |ps 1.0     |ps 1.1|ps 1.2|ps 1.3|ps 1.4|
|--------|---------|--|-----------|------|------|------|------|
|Operator|Texture  |  |4          |4     |4     |4     |6 x 2 |
|        |Blend    |  |8          |8     |8     |8     |8 x 2 |
|        |Total    |  |8          |12    |12    |12    |14 x 2|
|Register|Temporary|RW|2 / 2      |2 / 2 |2 / 2 |2 / 2 |6 / 3 |
|        |Input    |RO|2 / 1      |2 / 2 |2 / 2 |2 / 2 |2 / 2 |
|        |Constant |RO|8 / 2      |8 / 2 |8 / 2 |8 / 2 |8 / 2 |
|        |Texture  |RW|4 / 1 (RO) |4 / 2 |4 / 2 |4 / 3 |6 / 1 |

|        |         |  |vs 1.0|vs 1.1|
|--------|---------|--|------|------|
|Operator|Total    |  |128   |128   |
|Register|Temporary|RW|12 / 3|12 / 3|
|        |Input    |RO|16 / 1|16 / 1|
|        |Constant |RO|96 / 1|96 / 1|
|        |Address  |WO|0     |1     |
|        |Texture  |WO|8     |8     |
|        |Attribute|WO|2     |2     |
|        |Raster   |WO|3     |3     |
