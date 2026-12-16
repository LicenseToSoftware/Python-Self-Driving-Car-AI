# Python Self-Driving Car AI — Development Checklist

> **Current milestone:** Phase 1 — Car Prototype  
> **Status legend:** `[x]` completed in previous development sessions; `[ ]` outstanding or awaiting verification.  
> **Note:** Statuses are based on our development discussions and should be reconciled with the latest repository code.

## Phase 1 — Car Prototype

### 1. Project setup
- [x] Create Python project and virtual environment
- [x] Install Pygame and configure dependencies
- [x] Organize code into `game`, `input`, `debug`, and `rendering` modules
- [x] Create the main game loop
- [x] Implement delta time (`dt`) and frame-rate limiting
- [x] Set up sprite-group rendering

### 2. Car class and rendering
- [x] Create a `Car` class inheriting from `pygame.sprite.Sprite`
- [x] Load the car image and preserve `original_image`
- [x] Initialize `rect`, position, and velocity
- [x] Rotate the car sprite around its center
- [x] Keep the sprite aligned with its position
- [x] Implement screen-boundary handling
- [ ] Add a `Car.forward` property
- [ ] Add a `Car.half_length` property

### 3. Movement and controls
- [x] Implement W/S acceleration and reverse movement
- [x] Implement A/D steering
- [x] Move steering calculations into `Car.steer()`
- [x] Implement velocity-based movement
- [x] Implement drag, acceleration, and maximum speed
- [x] Implement a `STOP_SPEED` threshold
- [x] Prevent steering below a minimum speed
- [ ] Test reverse movement and steering
- [ ] Test steering at different speeds

### 4. Debugging system
- [x] Implement F1 toggle for the debug overlay
- [x] Display car position and heading angle
- [x] Display mouse coordinates
- [x] Display X and Y velocity components
- [x] Draw front and rear indicators
- [x] Correct the front indicator's rotation direction
- [ ] Use `Car.forward` and `Car.half_length` in the overlay
- [ ] Draw a velocity-direction arrow
- [ ] Draw an acceleration-direction arrow
- [ ] Display total speed in pixels per second
- [ ] Draw the rotated sprite's bounding rectangle
- [ ] Display currently active WASD inputs
- [ ] Display FPS and frame time

### 5. Prototype testing
- [ ] Verify the front indicator aligns at different angles
- [ ] Test forward and reverse controls
- [ ] Test steering while accelerating
- [ ] Test screen-boundary collisions
- [ ] Test movement at different frame rates
- [ ] Confirm the car remains consistently controllable

## Later TODO — Deferred Improvements

These improvements are **not required** to complete Phase 1. Keep them separate from immediate prototype tasks.

### Advanced vehicle physics
- [ ] Implement more realistic forward steering and turning radius
- [ ] Implement realistic reverse-steering behavior
- [ ] Add a wheelbase-based bicycle steering model
- [ ] Simulate lateral tire grip and controlled sliding
- [ ] Improve low-speed steering and parking behavior
- [ ] Introduce speed-dependent steering limits
- [ ] Add gradual steering-wheel input
- [ ] Implement separate braking and rolling resistance

### Optional debugging improvements
- [ ] Pause and resume the simulation
- [ ] Add a hotkey to reset car position and velocity
- [ ] Enable individual debug-visualization toggles
- [ ] Show forward and lateral velocity components
- [ ] Visualize more precise collision masks or polygons

## Future Development Roadmap

### Phase 2 — Track development
- [ ] Render a drivable track
- [ ] Create track boundaries
- [ ] Implement collision detection
- [ ] Add checkpoints and lap tracking

### Phase 3 — Car sensors
- [ ] Implement ray-casting sensors
- [ ] Measure distances to track boundaries
- [ ] Visualize sensor rays
- [ ] Provide sensor data to the AI

### Phase 4 — Neural network
- [ ] Design neural-network inputs and outputs
- [ ] Implement forward propagation
- [ ] Create AI-controlled steering and throttle
- [ ] Connect the AI controller to the existing `Car` class

### Phase 5 — Genetic algorithm
- [ ] Generate a population of AI drivers
- [ ] Implement fitness scoring
- [ ] Add selection and mutation
- [ ] Train over multiple generations
- [ ] Save and load trained models

### Phase 6 — AI competition
- [ ] Build an unseen test track
- [ ] Compare AI implementations
- [ ] Measure completion rates and lap times
- [ ] Evaluate performance across multiple tests

## Next Steps

1. Add `Car.forward` and `Car.half_length` properties.
2. Update the debug overlay to use those properties.
3. Add velocity and acceleration arrows.
4. Complete the remaining Phase 1 tests.
5. Begin Phase 2: track development.

---

**Checklist maintenance:** Update checkboxes as tasks are completed. Place new nonessential enhancements under **Later TODO** instead of mixing them into current milestones.
