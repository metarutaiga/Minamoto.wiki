# Vertex Shader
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
# Pixel Shader
|        |         |  |ps 1.0     |ps 1.1|ps 1.2|ps 1.3|ps 1.4|
|--------|---------|--|-----------|------|------|------|------|
|Operator|Texture  |  |4          |4     |4     |4     |6 x 2 |
|        |Blend    |  |8          |8     |8     |8     |8 x 2 |
|        |Total    |  |8          |12    |12    |12    |14 x 2|
|Register|Temporary|RW|2 / 2      |2 / 2 |2 / 2 |2 / 2 |6 / 3 |
|        |Input    |RO|2 / 1      |2 / 2 |2 / 2 |2 / 2 |2 / 2 |
|        |Constant |RO|8 / 2      |8 / 2 |8 / 2 |8 / 2 |8 / 2 |
|        |Texture  |RW|4 / 1 (RO) |4 / 2 |4 / 2 |4 / 3 |6 / 1 |
# Pixel Shader Instruction
* TEXCOORD
> Converts the iterated texture coordinate assigned to this stage to a color for use in blending.
> Allows use of that texture coordinate as an additional gouraud iterated (guaranteed perspective correct) color.
```
texcoord t0	; Declare register 0 as a color from it's texcoords
```
Since any quantity can be mapped by the vertex shader into a texture coordinate, this can be used to feed arbitrary data to the pixel shader.  Position, normal, light source direction, etc. are obvious examples.
* TEXKILL
> This instruction can be used to implement arbitrary clip planes in the rasterizer.
> When using vertex shaders, the application is responsible for applying the perspective transform.
> This can cause problems for the arbitrary clipping planes, since if it contains anisomorphic scale factors, the clip planes would need to be transformed as well.
> Therefore, it is best to provide an un-projected vertex position for use in the arbitrary clipper, which is the texture coordinate set identified by the TEXKILL operator.
* TEX
> This operator samples a color from the texture and copies it into the corresponding register.
```
tex r0		; Declare register 0 as color from
		; the texture currently set at stage 0.
```
* TEXBEM
> Takes color defined by the input argument register as DuDv perturbation data.
> It transforms its U and V components by the 2D bumpenvmat matrix, adds them to the current stage's texture coordinates and samples the current stage's texture there.
```
tex  t0		; read texture t0 as DuDv bumpmap
		; computes	u = u1 + mat00*t0.r + mat01*t0g
texbem t1, t0	;		v = v1 + mat10*t0.r + mat11*t0g
		; and then samples at u,v    t0.b is ignored
```
> This operation always interprets Du and Dv as signed quantities, so that the input modifier _sgn is not required to be specified on the input argument. 
> Applications: This instruction can be used for a variety of techniques based on address perturbation, including per-pixel environment mapping, diffuse lighting (bump mapping), environment matting, etc. 
* TEXBEML
> Takes color sampled by the preceding stage as DuDvL perturbation data with luminance information.
> ie transforms it's red and green components by the 2D bumpenvmat matrix, and adds them to the current stage's texture coordinates and samples this texture at the resulting 2D address.
> Then it applies a luminance correction using L, and the API-specified LUMINANCE and BIAS texture stage values.
```
tex     t0	; define t0 to get a 3-tuple DuDvL
		; computes	u’ = u + mat00*t0.r + mat01*t0.g
texbeml t1, t0	;		v’ = v + mat10*t0.r + mat11*t0.g
		; and then samples at u’,v’  t0.b is ignored
		; then applies luminance correction
```
* TEXBRDF
> Takes as input the results from the two previous texture stages (t0,t1).
> Treating both 32-bit results as two unsigned 16-bit numbers on 0.0 .. 1.0,  (h0,l0, h1,l1), perform a 3D texture lookup using texture coordinates ( h0, h1, (signed)(l0 - l1) ).
> When the two previous texture stages contain angular coordinates of the eye and normal vectors, this mode can be used to calculate Isotropic BRDF’s.
* TEXREG2AR
* TEXREG2GB
* TEXM3x2PAD
* TEXM3x2TEX
* TEXM3x3PAD
* TEXM3x3TEX
* TEXM3x3DIFF
* TEXM3x3SPEC
* TEXM3x3VSPEC
* TEXREG2RGB
* TEXDP3TEX
* TEXM3x2DEPTH
* TEXDP3
* TEXM3x3
* TEXDEPTH