## Background Information

The structure of our main module is based on a pixel shader, an abstraction used on modern GPUs. This abstraction is typically represented as a function that takes some input coordinates, accesses some memory, and then writes out information corresponding to the color and other related information at that pixel.

As this is a core building block of modern computer graphics systems, we decided to replicate this in order to not reinvent the wheel. Our module takes in an input of a position and some random bits, and then does all of the processing required for one pixel to be rendered. More specifically it calculates a hit and miss color and then decides which one to use based on whether or not that pixel intersects with a circle

## File Descriptions
- pixel_shader.v
    - Fixed point (Q16.16) helper modules
        - Addition
        - Subtraction
        - Multiplication
        - Absolute value
    - Circle Intersection module
        - Inputs:
            - Circle center
            - Circle Radius
            - Point on screen to test for
        - Output:
            - Hit result

    - Pixel Shader module
        - Broken down into phases
        - Correct x and y inputs into {x, y}1616 
        - Intersect with circles
        - Hit test
        - Write result as color
- random.v
    - Linear feedback shift register
- vga_driver_memory_double_buf.v
    - VGA driver given by Dr. Jamieson
    - Pixel shader and random number generator instantiated at lines 343 - 353
    - At line 455, under the W2M_INC case, this allows the vga's pixel position as an input and the output color as the result. 
