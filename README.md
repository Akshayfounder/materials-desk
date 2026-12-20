# Materials Desk

A study tool for structural materials selection. Size a tie rod in eleven materials, see the
mass and the embodied carbon each one costs, then drill the properties you just used.

Built for the Future Materials Innovation Challenge 2026, track: Computational Materials
Science / Structural Engineering.

## Why

Materials selection is taught as a table to memorise. It is really one question asked twice:
what carries the load, and what does it cost in mass and carbon? A student who has sized the
same tie in steel, aluminium, titanium and CFRP remembers the ranking, because they built it.

## What it does

- Enter a load, a length, a safety factor and an allowed stretch.
- Choose the design driver: strength (area = F·SF/σy) or stiffness (area = F·L/(δ·E)).
- Every material is sized and ranked by mass, with embodied carbon and the actual stretch.
- Rows that pass on strength but stretch past the limit are marked **too flexible**. Concrete
  is marked **no tension**: the tool teaches the difference instead of hiding it.
- A drill panel generates questions from the same table: which is lighter, what is the carbon
  factor, what area does this material need, does it belong in tension.

## The mechanics, plainly

- Area from strength: `A = F * SF / sigma_y`
- Area from stiffness: `A = F * L / (delta * E)`
- Mass: `m = rho * A * L`
- Stretch check: `delta = F * L / (A * E)`
- Embodied carbon: `m * factor`

Switching the driver reorders the table, which is the lesson: the best material depends on
which question you asked.

## Honest limits

Values are indicative mid-range textbook figures (Ashby, Materials Selection in Mechanical
Design; Engineering Toolbox tables; ICE database v3 for embodied carbon), rounded for teaching.
They are not certified design values, and real work needs a code, a certified supply and a
proper factor. The model is a single tension member; bending, buckling, fatigue and joints are
out of scope.

## Run it

Open `index.html`. One file, no dependencies, no build, nothing leaves the page.

MIT licensed.
