- Make the smallest complete change. Check existing code, platform features,
  and installed dependencies before adding abstractions or packages.
- Remove obsolete paths rather than adding compatibility layers. First check
  that no supported platform or workflow still uses them.
- Do not change Git configuration to bypass a YubiKey touch. If Git is waiting
  for a touch, tell the user.
