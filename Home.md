W.I.P

# TODO
## XDK based tests
We need various XDK compiled code to test different functionality
### Anti Aliasing Sample from XDK
This is required to fix the scaling issues related to Anti-Aliasing
### Vertex Transform Program / D3D State Shader test
I require state shader code so we can compare our shaders against the xbox shaders
### Vertex Transform Program / D3D Write Shader test
I have to test if writing to constants will change them accross the entire draw call or even hardware
### Memory + NV2A dumper
We should have a tool to dump the hardware state so we can replay a given scenario
### Shader constant test
We have to read back shader constants and see which are hardware controlled
### Texture format test
We have to upload garbage to the GPU in every available texture format to see if xqemu produces the same garbage
### Draw call and vertex attribubte testing
We have to upload various type of primitives using differet upload methods to see what's influenced
### Fog testing
We need examples for fog to test the fog combiner input and vertex output
### Video overlay test
we need a tool to test video overlay with various keycolor and scaling options
### Extract the startup animation from kernel
We should turn this animation into a seperate application so it can be modified / tested individually
### DSP tests
We should have a at least one simple DSP test to figure out the issue in RCT, Halo, Chihiro and possibly more