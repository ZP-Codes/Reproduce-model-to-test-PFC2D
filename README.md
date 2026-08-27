# Hughes_basic_model_1200x30.dat

This script is a PFC2D 6.0 data file that builds and loads a layered granular specimen inspired by the paper's Figure 7 baseline case.

## What the script does

1. Creates a 2D model domain with a rectangular wall box.
2. Fills the box with particles.
3. Assigns particles to 10 vertical layers.
4. Colors the layers in bands from bottom to top:
   - black
   - gray
   - blue
   - green
   - yellow
5. Lets the assembly settle under gravity.
6. Bonds particle contacts with a linear parallel-bond model.
7. Weakens contacts that cross layer boundaries to represent bedding interfaces.
8. Moves the left wall to the right in 20 increments to compress the specimen.
9. Saves the final model state.

## Physical meaning

The model represents a weak laminated granular rock analogue with:

- low particle friction
- low bond strength
- weak interlayer contacts
- gravity settling before compression
- quasi-static horizontal shortening from the left wall

This makes it suitable for studying deformation, strain localization, and failure in a weak layered medium.

## Main script structure

### 1. Model setup

The script starts a new model, enables large-strain mode, and turns on automatic mechanical time stepping.

### 2. Geometry and loading parameters

Important parameters are defined near the top:

- `lx`: specimen length in the x direction
- `ly`: specimen height in the y direction
- `wall_height`: side-wall height
- `nlayer`: number of layers
- `layer_thick`: thickness of each layer
- `shortening_total`: total horizontal shortening

### 3. Material parameters

The particle and bond properties define the weak material behavior:

- `ball_fric = 0.15`
- `pb_ten = 5.0e6`
- `pb_coh = 5.0e6`
- `pb_fa = 30.0`
- `kratio = 2.5`

These values produce a relatively weak bonded granular material.

### 4. Particle generation and settling

Particles are distributed inside the box with a target porosity and then allowed to settle under gravity.

### 5. Layer assignment and coloring

The FISH function `assign_layers` groups each ball by its vertical position and assigns a color slot:

- layer 1 to 2: black
- layer 3 to 4: gray
- layer 5 to 6: blue
- layer 7 to 8: green
- layer 9 to 10: yellow

If the model view does not show layers, the Plot window usually needs:

- ball coloring set to `Group`
- slot set to `color`

### 6. Weak bedding contacts

The FISH function `weaken_bedding_contacts` checks ball-ball contacts.  
If a contact crosses a layer boundary, its friction and bond strengths are reduced so that the layer interfaces are weaker than the intact material.

### 7. Horizontal compression

The left wall is given a positive x-velocity and the script advances the model in 20 stages until the wall reaches the target shortening.

## Output

The model is saved as:

`hughes_basic_120x20_wall50_short80.sav`

## Notes

There is one important consistency issue to check before use:

- The header comments mention a scaled specimen of `120 x 20` with total shortening `80`
- But the current script values are:
  - `lx = 300.0`
  - `shortening_total = 40.0`

If you want the script to match the header comments, update those two values first.

## Key FISH functions

- `assign_layers`
- `weaken_bedding_contacts`
- `wall_init`
- `current_shortening`
- `axial_force`
- `halt_at_load_target`

## Intended use

This file is meant as a reproducible starting point for a weak layered compression test in PFC2D, not as a final calibrated material model.
