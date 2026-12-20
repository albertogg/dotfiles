- Remove obsolete paths instead of adding compatibility layers, fallbacks, or
  migrations.
- Choose the simplest implementation that fully meets the current requirements.
  Avoid speculative abstractions, configuration, and indirection.
- Grow the system in layers. Start from the smallest version that works end to
  end, and add each new capability on top of a product that already works.
  Never trade a working product for unfinished complexity.
- Keep components modular and concerns clearly separated.
- Prefer established, well-maintained libraries when they reduce overall
  complexity or improve reliability. Do not reimplement common functionality
  without a clear reason.
- Lean on the dependencies already in the project before writing your own
  implementation or adding packages. Do not assume a library lacks a capability
  without checking its documentation and types.
- Study how established products solve the problem before designing a solution.
  Adopt their proven patterns and conventions rather than inventing an approach
  from scratch.
- Don't modify the Git configuration to bypass the Yubikey touch permissions.
  Let the user know you are waiting for them to touch the Yubikey.
