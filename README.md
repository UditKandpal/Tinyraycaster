# Tiny Raycaster

A software raycasting renderer written in C++ from scratch — no graphics libraries, no game engines. Produces a top-down 2D map view alongside a Wolfenstein-style 3D view, written out as image frames.

![Demo](output.gif)

## What it does

The renderer takes a 16×16 character-grid map and a player position/orientation, then:

1. Casts a fan of rays from the player across a 60° field of view
2. For each ray, marches forward step by step until it hits a wall
3. Draws each ray's path on the 2D map (the grey visibility cone)
4. Draws a vertical stripe in the 3D view whose height is inversely proportional to the wall distance — creating the illusion of depth
5. Applies cosine correction to remove fisheye distortion
6. Renders 360 frames with the player rotating, then stitches them into an animated GIF

No SDL, no OpenGL, no external graphics dependencies. Just `<vector>`, `<fstream>`, and math.

## Concepts used

- Packing RGBA color channels into a single `uint32_t` using bit shifts
- 1D array representing a 2D framebuffer (`index = x + y * width`)
- Coordinate-system conversion between map space and screen space
- Raycasting fundamentals: parametric ray equations, fixed-step marching, wall detection
- Perspective projection via the `height ∝ 1/distance` relationship
- Fisheye correction using `cos(angle - player_angle)`
- Writing the PPM (Portable Pixel Map) binary image format from scratch

## Build and run

```bash
g++ -std=c++11 -O2 tinyraycaster.cpp -o raycaster
./raycaster
```

This produces 360 PPM frames (`00000.ppm` through `00359.ppm`).

## Generate the animation

Requires [ffmpeg](https://ffmpeg.org).

```bash
ffmpeg -framerate 30 -i %05d.ppm -loop 0 output.gif
```

For an MP4 instead:

```bash
ffmpeg -framerate 30 -i %05d.ppm -c:v libx264 -pix_fmt yuv420p output.mp4
```

## What I learned

[- Learn the mathematics behind the basic raycasting.]
[- The biggest insight was that the "3D" is entirely fake — it's 2D math and a single division (`win_h / distance`) doing all the work.]
[- Debugging coordinate-system bugs (using map_w when I needed win_w, etc.) taught me to always ask "which array am I indexing into, and what's its true width?"]
[- The PPM format showed me that an image file is really just a header describing how to interpret raw bytes — there's no magic to file formats.]
[- The fisheye correction was a small but elegant example of the gap between "natural to compute" and "correct for perspective."]

## Credits

Based on the excellent walkthrough by Dmitry V. Sokolov: [ssloy/tinyraycaster](https://github.com/ssloy/tinyraycaster). I followed the wiki step by step and rebuilt each stage to understand the underlying math and implementation.

## Author

Udit Kandpal — kandpaludit0209@gmail.com