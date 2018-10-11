## About

This feature gives you the predicted ball path. For more details, see the main wiki at https://github.com/RLBot/RLBot/wiki/Ball-Path-Prediction

## Example

```Python
ball_prediction = self.get_ball_prediction_struct()

if ball_prediction is not None:
    for i in range(0, ball_prediction.num_slices):
        prediction_slice = ball_prediction.slices[i]
        location = prediction_slice.physics.location
        self.logger.info("At time {}, the ball will be at ({}, {}, {})"
                         .format(prediction_slice.game_seconds, location.x, location.y, location.z))
```