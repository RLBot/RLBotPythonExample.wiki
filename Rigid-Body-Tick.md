The RigidBodyTick is a lower-level representation of physics data which updates at 120Hz and is not subject to interpolation. You can still make a great bot without it, but this feature is quite nice for the scientists among us.

You can retrieve it with `self.get_rigid_body_tick()`.

## Sample RigidBodyTick

```python
rigid_body_tick = {
    'players': [
        {
            'state': {
                'frame': 34891,
                'location': {'x': 0.0, 'y': 0.0, 'z': 0.0},
                'rotation': {'x': 1.0, 'y': 0.0, 'z': 0.0, 'w': 0.0},  # This is a quaternion!
                'velocity': {'x': 0.0, 'y': 0.0, 'z': 0.0},
                'angular_velocity': {'x': 0.0, 'y': 0.0, 'z': 0.0}
            },
            'input': {  # This is just information about what input the car has received during this frame
                'throttle': 0.85,
                'steer': -1.0,
                'pitch': -0.9,
                'yaw': 1.0,
                'roll': 0.0,
                'jump': True,
                'boost': False,
                'handbrake': False
            },
        },
        { ... }
    ],
    'num_players': 2,
    'ball': {
        'state': {
            'frame': 34891,
            'location': {'x': 0.0, 'y': 0.0, 'z': 0.0},
            'rotation': {'x': 1.0, 'y': 0.0, 'z': 0.0, 'w': 0.0},  # This is a quaternion!
            'velocity': {'x': 0.0, 'y': 0.0, 'z': 0.0},
            'angular_velocity': {'x': 0.0, 'y': 0.0, 'z': 0.0}
        },
    }
}
```