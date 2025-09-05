# Accessory: Drone Claw

Methods
- `grab() -> true | nil, string` (main thread)
  - Picks up the block under the drone (or at the drone's feet if standing inside a block), including block entity NBT when present.
  - Fails if no block is available, the claw already holds something, or protections prevent breaking.
- `drop() -> true | nil, string` (main thread)
  - Drops the carried block as a falling block into the space directly below the drone. Fails if that space is not air or the claw is empty.

Examples
```lua
-- Find the claw accessory
local claw = peripheral.find("claw")

-- Simple pick & place
local ok, err = claw.grab()
if not ok then error(err) end
assert(drone.move(0, 3, 0))
ok, err = claw.drop()
if not ok then error(err) end
```

Notes
- Carried blocks with block entities (e.g., chests) preserve their data and are dropped as falling blocks.
- The claw reports common errors: "no block to grab", "claw is full", "block below drone is not air".
