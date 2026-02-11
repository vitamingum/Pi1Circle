# π₁(Circle) ≅ ℤ

A formal proof in Lean 4 that the fundamental group of the circle is isomorphic to the integers.

## Overview

This project proves the classic theorem from algebraic topology that π₁(S¹) ≅ ℤ, using Mathlib's covering space theory.

**Main Theorem**: `FundamentalGroup Circle 1 ≃* Multiplicative ℤ`

The proof constructs a winding number homomorphism that counts how many times a loop winds around the circle, and shows it's both injective and surjective, establishing the isomorphism.

## Key Components

- Uses `Circle.exp : ℝ → Circle` as a covering map
- Defines winding number via path lifting
- Proves injectivity: different winding numbers → different homotopy classes
- Proves surjectivity: can construct a loop for any integer winding number
