# Apex-Dynamics

Browser-based vehicle dynamics simulator that visualizes how alignment, drivetrain, suspension geometry, CG, and tire changes affect handling in real time (60fps, coupled Pacejka-inspired tire model).

**Live app:** https://shriramthi.github.io/Apex-Dynamics/

## What it shows

Designed as a single-screen landscape layout (1280×720 or wider, no scrolling):

- **Left half (3 live viewports)**
  - **Top view:** wheel slip angles, friction circles, `Fx`/`Fy` force vectors, and trajectory arc.
  - **Front view:** roll plane with front/rear axle toggle, instant center and roll center geometry, roll moment arm, camber, and `Fy`/`Fz` vectors.
  - **Side view:** pitch plane (dive/squat), wheelbase split (`a / b`), `Fx`/`Fz` vectors, and 4-wheel force bars.
- **Right half (4 control panels, A–D)**
  - **A:** acceleration/deceleration, left/right cornering, drivetrain, and differential type.
  - **B:** front and rear toe-in/toe-out and positive/negative camber, with live alignment schematic.
  - **C:** instant center, roll center, and center of gravity locations.
  - **D:** tire compound selection, with live Pacejka `Fy` vs. slip angle curve.

Includes an understeer / neutral / oversteer balance meter, setup presets, pause/resume, and reset controls.

## How to run it

Everything is bundled inside `index.html` with no external libraries or build step.

- **Online:** open the live link above.
- **Offline:** click **Code → Download ZIP**, extract the folder, and double-click `index.html` in any modern browser.
- **Via Git:**
  ```bash
  git clone [https://github.com/ShriramTHI/Apex-Dynamics.git](https://github.com/ShriramTHI/Apex-Dynamics.git)
  ```
  Then open `Apex-Dynamics/index.html`.
