This event is fired when a player moves by a full block on their X, Y, or Z coordinate.
This event is a great performance measure compared to `PlayerMoveEvent` and even `PlayerMoveXYZEvent` as it only fires when a player moves a full block, not a slight push or when they turn their head.

Exact same methods and usage as `PlayerMoveEvent` and `PlayerMoveXYZEvent`.