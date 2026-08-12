# Interactive teaching demos

Five small, self-contained interactive lessons. They share one conviction:
**a simulation is not a lesson.** Watching a correct animation teaches almost
nothing, because nothing was ever at stake.

So each demo is built as a short sequence of puzzles. You are asked to commit
to a prediction first, the simulation then adjudicates it, and a wrong answer
buys you the explanation you actually needed. The rule of the system is the
thing you end up deriving, not the thing you were shown.

**[Open the demos →](https://hamishhuggard.github.io/brilliant-application/)**

## The demos

| | What you do | The teaching move |
|---|---|---|
| **Simple harmonic motion** | Pull a mass on a spring and release it, then plot the motion point by point until a sine wave appears under your own clicks. A rotating phasor is aligned so its height *is* the spring's height; velocity and acceleration land on the same axes until `a ∝ −x` is unavoidable. | Progressive disclosure — no control or curve appears before the narrative has earned it. |
| **Circuits — voltage as height** | A circuit read as a landscape: voltage is literally height, current is flow downhill, resistance is how far the charge has to travel to get down. Identify components, predict brightness before switches are thrown, and build circuits to order. | One physical metaphor, held consistently, doing the work a formula usually does. |
| **Natural selection** | A colony of bugs on mottled ground, with birds that only eat what they can see. Predict which shade survives, then turn up selection pressure and watch the histogram pile up toward camouflage. | Prediction before reveal — the guess is what makes the outcome mean something. |
| **pH & indicators** | Count the ions before meeting the number. Dilute an acid tenfold and predict the new pH; discover that an indicator can't tell pH 1 from pH 8, then find its switch point experimentally and titrate to an endpoint. | Withhold the definition until the picture has already made it feel inevitable. |
| **Electric field lines** | Release a positive test charge and watch which way it is pushed. Map that direction point by point, flip the source negative, and only *then* work out what a field line means — leading to the dipole, line density as strength, the neutral point, and 1/r². | Build the abstraction from the experience, never the reverse. |

## Design notes

Six things I keep arriving back at, mostly by getting them wrong first.

1. **Discovery over demonstration.** Don't show the answer — have the learner
   construct it, and gate the reveal behind an explicit action rather than a
   timer.
2. **Progressive disclosure, not a toolbox.** Introduce UI gradually, as the
   narrative earns it. The first draft of nearly every one of these dumped
   every control on screen at once.
3. **Cut anything that isn't the concept.** Mass and length sliders were built
   for the SHM demo and then removed: period-vs-length is pendulum trivia, not
   part of what SHM *is*.
4. **Shared coordinate conventions.** Where one quantity appears in two visual
   forms — spring position, graph value, phasor height — they use the same
   pixel scale, the same sign convention, and literally share a zero.
5. **Wrong answers deserve real answers.** Every option carries feedback naming
   the specific misconception it comes from. "Incorrect" teaches nothing.
6. **2D until 3D earns it,** and the camera is driven deliberately rather than
   left to the learner to orbit and hunt for a usable angle.

## Running them

No build step, no dependencies, no accounts. Clone and open `index.html`, or
serve the directory:

```sh
python3 -m http.server 8000
```

Everything is vanilla HTML, CSS and Canvas — the 3D renderer in
`demos/lib/engine3d.js` is written from scratch.
