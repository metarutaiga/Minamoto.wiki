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
|        |Texture  |RO|4 / 1 |4 / 2 (RW)|4 / 2 (RW)|4 / 3 (RW)|6 / 1 |8 / 1 |
# Pixel Shader Instruction
* TEXCOORD
> Converts the iterated texture coordinate assigned to this stage to a color for use in blending.
> Allows use of that texture coordinate as an additional gouraud iterated (guaranteed perspective correct) color.
```
texcoord t0		; Declare register 0 as a color from it's texcoords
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
tex r0			; Declare register 0 as color from
			; the texture currently set at stage 0.
```
* TEXBEM
> Takes color defined by the input argument register as DuDv perturbation data.
> It transforms its U and V components by the 2D bumpenvmat matrix, adds them to the current stage's texture coordinates and samples the current stage's texture there.
```
tex  t0			; read texture t0 as DuDv bumpmap
			; computes	u = u1 + mat00*t0.r + mat01*t0g
texbem t1, t0		;		v = v1 + mat10*t0.r + mat11*t0g
			; and then samples at u,v    t0.b is ignored
```
> This operation always interprets Du and Dv as signed quantities, so that the input modifier _sgn is not required to be specified on the input argument. 
> Applications: This instruction can be used for a variety of techniques based on address perturbation, including per-pixel environment mapping, diffuse lighting (bump mapping), environment matting, etc. 
* TEXBEML
> Takes color sampled by the preceding stage as DuDvL perturbation data with luminance information.
> ie transforms it's red and green components by the 2D bumpenvmat matrix, and adds them to the current stage's texture coordinates and samples this texture at the resulting 2D address.
> Then it applies a luminance correction using L, and the API-specified LUMINANCE and BIAS texture stage values.
```
tex     t0		; define t0 to get a 3-tuple DuDvL
			; computes	u’ = u + mat00*t0.r + mat01*t0.g
texbeml t1, t0		;		v’ = v + mat10*t0.r + mat11*t0.g
			; and then samples at u’,v’  t0.b is ignored
			; then applies luminance correction
```
* TEXBRDF
> Takes as input the results from the two previous texture stages (t0,t1).
> Treating both 32-bit results as two unsigned 16-bit numbers on 0.0 .. 1.0,  (h0,l0, h1,l1), perform a 3D texture lookup using texture coordinates ( h0, h1, (signed)(l0 - l1) ).
> When the two previous texture stages contain angular coordinates of the eye and normal vectors, this mode can be used to calculate Isotropic BRDF’s.
* TEXREG2AR
> Samples this stage's texture at the 2-D coordinates specified by the alpha and red components of the specified input color.
> Can be used for color space remapping operations.
* TEXREG2GB
> Samples this stage's texture at the 2-D coordinates specified by the green and blue components of the specified input color.
> Can be used for color space remapping operations.
* TEXM3x2PAD / TEXM3x2TEX
> Performs a 2x3 matrix multiply on an input color vector.
> Takes the specified input color (r0), and dot products it with that stage's texcoords (u,v,w) in (r1) to produce a u coordinate.
> Takes that same input color (r0) dot products it again by the texture coordinates of this stage (r2) to compute v.
> Then this stage's texture is sampled at (u,v) to produce the final color.
> No texture is sampled (or need be set at) the preceding stage (r1), and any operator assigned to it is overridden by this one.
```
tex t0			; Define t0 as a std 3-vector for later use
texm3x2pad t1, t0	; perform 1st row of matrix multiply
texm3x2tex t2, t0	; perform 2nd row of matrix mult. to get a
 			; 2-vector to sample texture 2 with.
```
> A bump (normal) map should be set on stage 0, and a standard 2-D texture should be set on stage 2.
> Any texture set at stage 1 is ignored.
> For example, in the following shader, a base texture is lit by modulating with a diffuse bump map, and adding an exponentiated specular.
> Stage0 gets the base texture set, stage1 gets the normal map, stage 2 gets the normal map again.
```
 			; texture map	texcoords	op
tex     t0		; base texture	map coords
texm3x2 t1, t0_sgn	; n map		L-vector	n.L
texm3x2 t2, t0_sgn	; n map		H-vector	n.H
tex2rg  t3, t2		; 1-D exp map	none		lookup
```
* TEXM3x3PAD
> Texm3x3pad is used in combination with other texture address op declarations to perform matrix multiples.
> It is used to represent stages where only the texture coordinate is used.
> These corresponding stages have no textures bound, and no sampling will occur.
> The input argument t0 should still be specified.
> The following cases show examples of the use of this instruction.  
* TEXM3x3TEX
> Texm3x3tex Is used in combination with PAD ops to perform very basic matrix multiplies.
> It is used as the last of the 3 steps comprising the multiply, and accesses the texture bound at the 4th stage using the 3-D result.
```
tex t0			; Define t0 as a std 3-vector for later use.
texm3x3pad t1, t0_sgn	; 1st row of matrix multiply
texm3x3pad t2, t0_sgn	; 2nd row of matrix multiply
texm3x3tex t3, t0_sgn	; 3rd row of matrix multiply
			; and then sample texture using 3-D result
mov r0, t3		; emit result dir.
```
* TEXM3x3DIFF
* TEXM3x3SPEC
> texm3x3spec is for specular reflection/environment mapping.
> It takes the resulting post-transformed vector, and uses it as the normal to reflect an eye-ray vector.
> [This eye-ray vector is always constant color c0.]
> It then uses the result as an address to look up in a cube map texture set at that stage, which should contain a specular environment map.
> In this case, any textures set at stages 1 or 2 are ignored.
```
tex t0			; Define t0 as a std 3-vector for later use.
texm3x3pad t1, t0	; 1st row of matrix multiply
texm3x3pad t2, t0	; 2nd row of matrix multiply
texm3x3spec t3, t0, c0	; 3rd row of matrix multiply, do reflection
			; calculation, and sample texture 3
mov r0, t3		; copy final result to output color
```
* TEXM3x3VSPEC
> TEXM3x3VSPEC is for specular reflection/environment mapping where the eye-vector is not constant.
> It works just as TEXM3x3SPEC, except that the eye-ray is taken from the w-components of the 3 sets of texture coordinates used as rows of the matrix, instead of from a special register.
```
tex t0			; Define t0 as a std 3-vector for later use.
texm3x3pad t1, t0	; 1st row of matrix multiply
texm3x3diff t2, t0	; 2nd row of matrix multiply 
texm3x3vspec t3, t0	; 3rd row of matrix multiply and sample
			; texture2, then do reflection calculation
			; using eye ray using eye-ray in w’s
			; and sample texture 3 specular map
mov r0.rgb, t3		; put specular color into result
mov r0.a,   t2		; put diffuse color into alpha channel
			; use with SRCBLEND = ONE, DESTBLEND = SRCALPHA
			; on diffuse texture applied in preceding pass
			; to modulate by the monochrome diffuse and add the specular
```
* TEXREG2RGB
> Samples this stage's texture at the 3-D coordinates specified by the RGB components of the specified input color.
> Can be used for color space remapping operations using cube maps or volume textures.
* TEXDP3TEX
* TEXM3x2DEPTH
* TEXDP3
> Computes the dot product between the input color argument, and the texture coordinate vector of this stage.
> Replicates scalar result to all four color channels.  This can be used for per-pixel lighting computations as shown:
```
tex t0			; Define t0 as a std 3-vector,  ie a normal
texdp3_sat t1, t0_sgn	; Define t1 to be dot of t0 and t1's texcoords
```
* TEXM3x3
* TEXDEPTH
> Operates as above, but instead of using the resulting u,v values to perform a read of the texture, it divides to compute u/v, which can be interpreted as z/w = perspective correct depth, and then stores that value as z the coordinate for the pixel.
> This is used for image-based rendering operations.
> It returns opaque black (0,0,0,1) as the result color (t1 and t2 below), but applications should not rely on this (ie should consider this result “undefined”).
> The texture coordinates used at stages 1 and 2 should be the transform applied to the displacement value.
> These are used to transform the displacement from tex t0 into eye-space z/w to perturb the z-buffer to obtain realistic intersections between bump-mapped surfaces.
```
tex t0			; Define t0 as a std 3-vector for later use
texm3x2pad t1, t0	; perform 1st row of matrix multiply = Z
texdepth   t2, t0	; perform 2nd row of matrix multiply = W
 			; divide 1st row by 2nd row (Z/W). 
			; Use result as depth for this pixel. 
			; clear t1,t2
```