# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`Aerial`](#class_aerial) | 
`class `[`AerialTurn`](#class_aerial_turn) | 
`class `[`Boostdash`](#class_boostdash) | 
`class `[`Dodge`](#class_dodge) | 
`class `[`Drive`](#class_drive) | 
`class `[`FollowPath`](#class_follow_path) | 
`class `[`Jump`](#class_jump) | A simple single-jump mechanic. Holds jump for a certain duration.
`class `[`Model`](#class_model) | 
`class `[`OrientationController`](#class_orientation_controller) | 
`class `[`Slide`](#class_slide) | 
`class `[`Wavedash`](#class_wavedash) | 

# class `Aerial` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Car & `[`car`](#class_aerial_1a02687130a65eedb9f7f521a474e69fe6) | 
`public float `[`arrival_time`](#class_aerial_1ac9dcaa5dd7278edf8806a372216a9531) | 
`public vec3 `[`target`](#class_aerial_1a7bedf6b7270928605ee44df1eb5a7ae9) | 
`public std::optional< mat3 > `[`target_orientation`](#class_aerial_1add0e877714b06ae4601e6c324de45f6a) | 
`public vec3 `[`up`](#class_aerial_1a4b250d4027b2b52a06b2c0ec28e64fd2) | 
`public float `[`angle_threshold`](#class_aerial_1a8e76e477ab0290cd40308cdbc18d59f4) | 
`public float `[`reorient_distance`](#class_aerial_1a04455238441f39670f09d12c0fa374f6) | 
`public float `[`throttle_distance`](#class_aerial_1a9db56eeea1d350ab9f1ec89e12757e86) | 
`public Input `[`controls`](#class_aerial_1a58c47a0d017f26e80f23679cf9f7ba3f) | 
`public bool `[`finished`](#class_aerial_1a3582ecffb48f4ad6bbb190cce1f8ed62) | 
`public float `[`boost_estimate`](#class_aerial_1a37f17fdd12f3bdd685125737ba26eeff) | 
`public vec3 `[`velocity_estimate`](#class_aerial_1ad4e32a501dd55e89f4e1c7ce9723abd3) | 
`public  `[`Aerial`](#class_aerial_1a21c83574183300dc80bdd7b4f0c5e327)`(Car & c)` | 
`public void `[`step`](#class_aerial_1a8520f7620028c676519589d3c3bf59f1)`(float dt)` | 
`public bool `[`is_viable`](#class_aerial_1a3866d49f5aed9accd4468f711d951bf0)`()` | 
`public Car `[`simulate`](#class_aerial_1a0f32524ec0507b6259e6630e5f5e3168)`()` | 

## Members

#### `public Car & `[`car`](#class_aerial_1a02687130a65eedb9f7f521a474e69fe6) 

#### `public float `[`arrival_time`](#class_aerial_1ac9dcaa5dd7278edf8806a372216a9531) 

#### `public vec3 `[`target`](#class_aerial_1a7bedf6b7270928605ee44df1eb5a7ae9) 

#### `public std::optional< mat3 > `[`target_orientation`](#class_aerial_1add0e877714b06ae4601e6c324de45f6a) 

#### `public vec3 `[`up`](#class_aerial_1a4b250d4027b2b52a06b2c0ec28e64fd2) 

#### `public float `[`angle_threshold`](#class_aerial_1a8e76e477ab0290cd40308cdbc18d59f4) 

#### `public float `[`reorient_distance`](#class_aerial_1a04455238441f39670f09d12c0fa374f6) 

#### `public float `[`throttle_distance`](#class_aerial_1a9db56eeea1d350ab9f1ec89e12757e86) 

#### `public Input `[`controls`](#class_aerial_1a58c47a0d017f26e80f23679cf9f7ba3f) 

#### `public bool `[`finished`](#class_aerial_1a3582ecffb48f4ad6bbb190cce1f8ed62) 

#### `public float `[`boost_estimate`](#class_aerial_1a37f17fdd12f3bdd685125737ba26eeff) 

#### `public vec3 `[`velocity_estimate`](#class_aerial_1ad4e32a501dd55e89f4e1c7ce9723abd3) 

#### `public  `[`Aerial`](#class_aerial_1a21c83574183300dc80bdd7b4f0c5e327)`(Car & c)` 

#### `public void `[`step`](#class_aerial_1a8520f7620028c676519589d3c3bf59f1)`(float dt)` 

#### `public bool `[`is_viable`](#class_aerial_1a3866d49f5aed9accd4468f711d951bf0)`()` 

#### `public Car `[`simulate`](#class_aerial_1a0f32524ec0507b6259e6630e5f5e3168)`()` 

# class `AerialTurn` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Car & `[`car`](#class_aerial_turn_1a87b6a74b866bc72f92c905251b8db9fd) | 
`public mat3 `[`target`](#class_aerial_turn_1ab3be520d2430b346b394881e4786c722) | 
`public float `[`eps_phi`](#class_aerial_turn_1a5079536ad43f12fed15c4185df7a9173) | 
`public float `[`eps_omega`](#class_aerial_turn_1a044e7b85345d749778d37b58b2bfd666) | 
`public float `[`horizon_time`](#class_aerial_turn_1a0d33dd9480128cf6925f8ba35349eca7) | 
`public bool `[`finished`](#class_aerial_turn_1ad5f26f16bae79b470366f577e73957a8) | 
`public Input `[`controls`](#class_aerial_turn_1a7df238e2b88c631d5561a394bbb3e21f) | 
`public vec3 `[`alpha`](#class_aerial_turn_1a5366dfc3f77c65488af4054617d4ed12) | 
`public  `[`AerialTurn`](#class_aerial_turn_1a1e7c1649892f7ea6f1113cd43596faf1)`(Car & c)` | 
`public void `[`step`](#class_aerial_turn_1adb51965fae7d91bd2abd073c66f3fa01)`(float dt)` | 
`public Car `[`simulate`](#class_aerial_turn_1a80366d4b97aaccbdcec479412d800658)`()` | 

## Members

#### `public Car & `[`car`](#class_aerial_turn_1a87b6a74b866bc72f92c905251b8db9fd) 

#### `public mat3 `[`target`](#class_aerial_turn_1ab3be520d2430b346b394881e4786c722) 

#### `public float `[`eps_phi`](#class_aerial_turn_1a5079536ad43f12fed15c4185df7a9173) 

#### `public float `[`eps_omega`](#class_aerial_turn_1a044e7b85345d749778d37b58b2bfd666) 

#### `public float `[`horizon_time`](#class_aerial_turn_1a0d33dd9480128cf6925f8ba35349eca7) 

#### `public bool `[`finished`](#class_aerial_turn_1ad5f26f16bae79b470366f577e73957a8) 

#### `public Input `[`controls`](#class_aerial_turn_1a7df238e2b88c631d5561a394bbb3e21f) 

#### `public vec3 `[`alpha`](#class_aerial_turn_1a5366dfc3f77c65488af4054617d4ed12) 

#### `public  `[`AerialTurn`](#class_aerial_turn_1a1e7c1649892f7ea6f1113cd43596faf1)`(Car & c)` 

#### `public void `[`step`](#class_aerial_turn_1adb51965fae7d91bd2abd073c66f3fa01)`(float dt)` 

#### `public Car `[`simulate`](#class_aerial_turn_1a80366d4b97aaccbdcec479412d800658)`()` 

# class `Boostdash` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Car & `[`car`](#class_boostdash_1aeac81b1971fe7a01d9c2c2ef04de0013) | 
`public Input `[`controls`](#class_boostdash_1ab5feac208c3edb958548b3f3efb5e7e7) | 
`public bool `[`finished`](#class_boostdash_1adb003f463ad997adfd29d425cc0554b2) | 
`public  `[`Boostdash`](#class_boostdash_1a4fcbc34f6abf3138a3affa0db88954bd)`(Car & c)` | 
`public void `[`step`](#class_boostdash_1a8268664424d91883539f4d7a079b2e9f)`(float dt)` | 
`public Car `[`simulate`](#class_boostdash_1a9fcd86276123e68f41b937c7f30c5a93)`()` | 

## Members

#### `public Car & `[`car`](#class_boostdash_1aeac81b1971fe7a01d9c2c2ef04de0013) 

#### `public Input `[`controls`](#class_boostdash_1ab5feac208c3edb958548b3f3efb5e7e7) 

#### `public bool `[`finished`](#class_boostdash_1adb003f463ad997adfd29d425cc0554b2) 

#### `public  `[`Boostdash`](#class_boostdash_1a4fcbc34f6abf3138a3affa0db88954bd)`(Car & c)` 

#### `public void `[`step`](#class_boostdash_1a8268664424d91883539f4d7a079b2e9f)`(float dt)` 

#### `public Car `[`simulate`](#class_boostdash_1a9fcd86276123e68f41b937c7f30c5a93)`()` 

# class `Dodge` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Car & `[`car`](#class_dodge_1a5ed6f75f54a001cd2db6857053957082) | 
`public std::optional< vec3 > `[`target`](#class_dodge_1a560e2efe46b0aecdd9f76099fc9e379e) | 
`public std::optional< vec2 > `[`direction`](#class_dodge_1aabdd557a91e18d312b8ae4223dbb1829) | 
`public std::optional< mat3 > `[`preorientation`](#class_dodge_1ae61de231481a6f35bd7d1b76d7bb2267) | 
`public std::optional< float > `[`duration`](#class_dodge_1a0c22a006a9bbd0cb217ffae148260e2c) | 
`public std::optional< float > `[`delay`](#class_dodge_1a6ed02bab3386d4e24f60ecc57482bf8c) | 
`public bool `[`finished`](#class_dodge_1afd8b14e3a657b4ebddf056ee73643c91) | 
`public Input `[`controls`](#class_dodge_1a64a86e74c08023d053c17898fbf84953) | 
`public float `[`timer`](#class_dodge_1a3678f8847a95f666ea68e07efff27c3a) | 
`public  `[`Dodge`](#class_dodge_1ae02280c3907e17668715d8c92d326829)`(Car & c)` | 
`public void `[`step`](#class_dodge_1aa2e1e8b2260176d52106d1c58d975fb8)`(float dt)` | 
`public Car `[`simulate`](#class_dodge_1a89bc4e8552538ae55e43908f0b865814)`()` | 
`public nlohmann::json `[`to_json`](#class_dodge_1a6b7ef4be6edf9af692a8cb18685a5098)`()` | 

## Members

#### `public Car & `[`car`](#class_dodge_1a5ed6f75f54a001cd2db6857053957082) 

#### `public std::optional< vec3 > `[`target`](#class_dodge_1a560e2efe46b0aecdd9f76099fc9e379e) 

#### `public std::optional< vec2 > `[`direction`](#class_dodge_1aabdd557a91e18d312b8ae4223dbb1829) 

#### `public std::optional< mat3 > `[`preorientation`](#class_dodge_1ae61de231481a6f35bd7d1b76d7bb2267) 

#### `public std::optional< float > `[`duration`](#class_dodge_1a0c22a006a9bbd0cb217ffae148260e2c) 

#### `public std::optional< float > `[`delay`](#class_dodge_1a6ed02bab3386d4e24f60ecc57482bf8c) 

#### `public bool `[`finished`](#class_dodge_1afd8b14e3a657b4ebddf056ee73643c91) 

#### `public Input `[`controls`](#class_dodge_1a64a86e74c08023d053c17898fbf84953) 

#### `public float `[`timer`](#class_dodge_1a3678f8847a95f666ea68e07efff27c3a) 

#### `public  `[`Dodge`](#class_dodge_1ae02280c3907e17668715d8c92d326829)`(Car & c)` 

#### `public void `[`step`](#class_dodge_1aa2e1e8b2260176d52106d1c58d975fb8)`(float dt)` 

#### `public Car `[`simulate`](#class_dodge_1a89bc4e8552538ae55e43908f0b865814)`()` 

#### `public nlohmann::json `[`to_json`](#class_dodge_1a6b7ef4be6edf9af692a8cb18685a5098)`()` 

# class `Drive` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Car & `[`car`](#class_drive_1a4681bfdb1bed97b339eed053efbead3a) | 
`public vec3 `[`target`](#class_drive_1a60ab138487b9e9c3a0080bbda65b8e88) | 
`public float `[`speed`](#class_drive_1a7613aaa83e32e06b5a1113eef4a1c212) | 
`public float `[`reaction_time`](#class_drive_1a9beab636fdfc2e60b4a74891392858a2) | 
`public bool `[`finished`](#class_drive_1aee2fb1c7e2bce51891edd25ce5abb3ec) | 
`public Input `[`controls`](#class_drive_1aa72b3bf35fe6305d3a6a2f3341d801f8) | 
`public  `[`Drive`](#class_drive_1aa1e69405386945b300f603d424d0b0ba)`(Car & c)` | 
`public void `[`step`](#class_drive_1ad9faed745dbf25318ea5aea44b549b23)`(float dt)` | 

## Members

#### `public Car & `[`car`](#class_drive_1a4681bfdb1bed97b339eed053efbead3a) 

#### `public vec3 `[`target`](#class_drive_1a60ab138487b9e9c3a0080bbda65b8e88) 

#### `public float `[`speed`](#class_drive_1a7613aaa83e32e06b5a1113eef4a1c212) 

#### `public float `[`reaction_time`](#class_drive_1a9beab636fdfc2e60b4a74891392858a2) 

#### `public bool `[`finished`](#class_drive_1aee2fb1c7e2bce51891edd25ce5abb3ec) 

#### `public Input `[`controls`](#class_drive_1aa72b3bf35fe6305d3a6a2f3341d801f8) 

#### `public  `[`Drive`](#class_drive_1aa1e69405386945b300f603d424d0b0ba)`(Car & c)` 

#### `public void `[`step`](#class_drive_1ad9faed745dbf25318ea5aea44b549b23)`(float dt)` 

# class `FollowPath` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Car & `[`car`](#class_follow_path_1a8414f52bd1b719818ed42fa4d4c8b78e) | 
`public float `[`arrival_time`](#class_follow_path_1af6b99684e585880807d31218057e2839) | 
`public float `[`arrival_speed`](#class_follow_path_1afc9d6c1d2f539c6417142dabf71de9a7) | 
`public Curve `[`path`](#class_follow_path_1a2456b02335f541beb7962bc4275530b8) | 
`public bool `[`finished`](#class_follow_path_1adf5f5c2eb45c48f3d002ae74662759a2) | 
`public Input `[`controls`](#class_follow_path_1acbefba4688eb1096e8280dbe51fd0122) | 
`public float `[`expected_error`](#class_follow_path_1a0d15faf3e8ec59ff702e0eb9af725f96) | 
`public float `[`expected_speed`](#class_follow_path_1aecb8e789dde508dc9f5ecb041485f190) | 
`public float `[`arrival_accel`](#class_follow_path_1a1fc89c316fdc264bf9d1d2bc8237c921) | 
`public  `[`FollowPath`](#class_follow_path_1a7787567e2c2d22636e0fc99924d3444c)`(Car & c)` | 
`public void `[`step`](#class_follow_path_1aafb55555cd3f339b4c03070fcbea8333)`(float dt)` | 

## Members

#### `public Car & `[`car`](#class_follow_path_1a8414f52bd1b719818ed42fa4d4c8b78e) 

#### `public float `[`arrival_time`](#class_follow_path_1af6b99684e585880807d31218057e2839) 

#### `public float `[`arrival_speed`](#class_follow_path_1afc9d6c1d2f539c6417142dabf71de9a7) 

#### `public Curve `[`path`](#class_follow_path_1a2456b02335f541beb7962bc4275530b8) 

#### `public bool `[`finished`](#class_follow_path_1adf5f5c2eb45c48f3d002ae74662759a2) 

#### `public Input `[`controls`](#class_follow_path_1acbefba4688eb1096e8280dbe51fd0122) 

#### `public float `[`expected_error`](#class_follow_path_1a0d15faf3e8ec59ff702e0eb9af725f96) 

#### `public float `[`expected_speed`](#class_follow_path_1aecb8e789dde508dc9f5ecb041485f190) 

#### `public float `[`arrival_accel`](#class_follow_path_1a1fc89c316fdc264bf9d1d2bc8237c921) 

#### `public  `[`FollowPath`](#class_follow_path_1a7787567e2c2d22636e0fc99924d3444c)`(Car & c)` 

#### `public void `[`step`](#class_follow_path_1aafb55555cd3f339b4c03070fcbea8333)`(float dt)` 

# class `Jump` 

A simple single-jump mechanic. Holds jump for a certain duration.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Car & `[`car`](#class_jump_1adf379289e740f6289853dd37d6e6ea78) | The car which this mechanic is executed on.
`public float `[`duration`](#class_jump_1ac5df6b54aabd121612d4928fa56426ce) | For how long is the jump control held, in seconds.
`public bool `[`finished`](#class_jump_1a2296bc6d4acde020779d8fecee5d6fdb) | Whether the mechanic is finished. [Jump](#class_jump) is finished when it has passed the desired duration.
`public Input `[`controls`](#class_jump_1a07c0c024adccae41afb7fdc1dfb3cae6) | Controls of the mechanic. [Jump](#class_jump) mechanic only changes the 'jump' control.
`public  `[`Jump`](#class_jump_1a04fbc198b93c41ac1e65489e756f3365)`(Car & c)` | Construct a new [Jump](#class_jump) object.
`public void `[`step`](#class_jump_1a48354614dfee7c50526021f143c6b202)`(float dt)` | Execute mechanic.
`public Car `[`simulate`](#class_jump_1ac790b4f25510dea7e1664deaf077f278)`()` | Simulate a jump for the maximum jump duration.
`public std::string `[`to_json`](#class_jump_1a840354fd952fb894ea94c107e28ba7de)`()` | JSON representation of the mechanic.

## Members

#### `public Car & `[`car`](#class_jump_1adf379289e740f6289853dd37d6e6ea78) 

The car which this mechanic is executed on.

#### `public float `[`duration`](#class_jump_1ac5df6b54aabd121612d4928fa56426ce) 

For how long is the jump control held, in seconds.

#### `public bool `[`finished`](#class_jump_1a2296bc6d4acde020779d8fecee5d6fdb) 

Whether the mechanic is finished. [Jump](#class_jump) is finished when it has passed the desired duration.

#### `public Input `[`controls`](#class_jump_1a07c0c024adccae41afb7fdc1dfb3cae6) 

Controls of the mechanic. [Jump](#class_jump) mechanic only changes the 'jump' control.

#### `public  `[`Jump`](#class_jump_1a04fbc198b93c41ac1e65489e756f3365)`(Car & c)` 

Construct a new [Jump](#class_jump) object.

#### Parameters
* `c` The car which this mechanic is executed on

#### `public void `[`step`](#class_jump_1a48354614dfee7c50526021f143c6b202)`(float dt)` 

Execute mechanic.

#### Parameters
* `dt` Delta time

Example: `std::string test("asgas");`

#### `public Car `[`simulate`](#class_jump_1ac790b4f25510dea7e1664deaf077f278)`()` 

Simulate a jump for the maximum jump duration.

#### Returns
Car A copy of the car at the end of the simulated jump

#### `public std::string `[`to_json`](#class_jump_1a840354fd952fb894ea94c107e28ba7de)`()` 

JSON representation of the mechanic.

#### Returns
std::string A JSON object string containing members: duration, finished, timer, counter

# class `Model` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Model`](#class_model_1ae3b375de5f6df4faf74a95d64748e048)`()` | 
`public  explicit `[`Model`](#class_model_1a0f004a2b86a9a96171ca67d373232daf)`(std::vector< float > binary)` | 
`public vec3 `[`get_controls`](#class_model_1a8d6c40d0f9ba8fec12aa305a733d5c6a)`(mat3 orientation,vec3 angular_velocity)` | 

## Members

#### `public  `[`Model`](#class_model_1ae3b375de5f6df4faf74a95d64748e048)`()` 

#### `public  explicit `[`Model`](#class_model_1a0f004a2b86a9a96171ca67d373232daf)`(std::vector< float > binary)` 

#### `public vec3 `[`get_controls`](#class_model_1a8d6c40d0f9ba8fec12aa305a733d5c6a)`(mat3 orientation,vec3 angular_velocity)` 

# class `OrientationController` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Car & `[`car`](#class_orientation_controller_1a9ac074306bd03563b49759109a38dd9b) | 
`public mat3 `[`target`](#class_orientation_controller_1aa44bb4ec73142e4939127526e806cb95) | 
`public float `[`eps_phi`](#class_orientation_controller_1a022b7f8275ebe912441e6ea96672d4e4) | 
`public bool `[`finished`](#class_orientation_controller_1a88eb56c4b2303d59261cd96c09198c71) | 
`public Input `[`controls`](#class_orientation_controller_1a165b8875444ab711de1cb79a4f1950ac) | 
`public  explicit `[`OrientationController`](#class_orientation_controller_1add0ce8438c3a127cc2ff04c007aeb7c4)`(Car & c)` | 
`public void `[`step`](#class_orientation_controller_1a4d1abc0965b597e7fa576363f835af81)`(float dt)` | 
`public Car `[`simulate`](#class_orientation_controller_1a50acfafcb3eba88cc7648b62e65293d5)`()` | 

## Members

#### `public Car & `[`car`](#class_orientation_controller_1a9ac074306bd03563b49759109a38dd9b) 

#### `public mat3 `[`target`](#class_orientation_controller_1aa44bb4ec73142e4939127526e806cb95) 

#### `public float `[`eps_phi`](#class_orientation_controller_1a022b7f8275ebe912441e6ea96672d4e4) 

#### `public bool `[`finished`](#class_orientation_controller_1a88eb56c4b2303d59261cd96c09198c71) 

#### `public Input `[`controls`](#class_orientation_controller_1a165b8875444ab711de1cb79a4f1950ac) 

#### `public  explicit `[`OrientationController`](#class_orientation_controller_1add0ce8438c3a127cc2ff04c007aeb7c4)`(Car & c)` 

#### `public void `[`step`](#class_orientation_controller_1a4d1abc0965b597e7fa576363f835af81)`(float dt)` 

#### `public Car `[`simulate`](#class_orientation_controller_1a50acfafcb3eba88cc7648b62e65293d5)`()` 

# class `Slide` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Car & `[`car`](#class_slide_1ab0a4cd03cf4a6a5d614e0699dbe98642) | 
`public vec3 `[`target`](#class_slide_1ac82579cf1bf7a7d57aeffb207ebc5b1a) | 
`public bool `[`finished`](#class_slide_1a96cbc75cd7250e996e4f8e00c3ab2ccf) | 
`public Input `[`controls`](#class_slide_1a4f6118979b946765854949ba6cee00b5) | 
`public  `[`Slide`](#class_slide_1afbc2be64b8b194b05926daf8d8d6feea)`(Car & c)` | 
`public void `[`step`](#class_slide_1ab936af6253be687bab6249cc0e70a84c)`(float dt)` | 
`public Car `[`simulate`](#class_slide_1a49e22829b1ce7e087106414f54e6e26e)`()` | 

## Members

#### `public Car & `[`car`](#class_slide_1ab0a4cd03cf4a6a5d614e0699dbe98642) 

#### `public vec3 `[`target`](#class_slide_1ac82579cf1bf7a7d57aeffb207ebc5b1a) 

#### `public bool `[`finished`](#class_slide_1a96cbc75cd7250e996e4f8e00c3ab2ccf) 

#### `public Input `[`controls`](#class_slide_1a4f6118979b946765854949ba6cee00b5) 

#### `public  `[`Slide`](#class_slide_1afbc2be64b8b194b05926daf8d8d6feea)`(Car & c)` 

#### `public void `[`step`](#class_slide_1ab936af6253be687bab6249cc0e70a84c)`(float dt)` 

#### `public Car `[`simulate`](#class_slide_1a49e22829b1ce7e087106414f54e6e26e)`()` 

# class `Wavedash` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Car & `[`car`](#class_wavedash_1ade81968eb0c2ec8c06f4368b6e89a462) | 
`public std::optional< vec2 > `[`direction`](#class_wavedash_1a9c8272af3e958ae91403227a47444253) | 
`public Input `[`controls`](#class_wavedash_1abf1d65b84eabac88c296888837f855b1) | 
`public bool `[`finished`](#class_wavedash_1a8399d597e5358b2cd44973ab0b4b6bb0) | 
`public  `[`Wavedash`](#class_wavedash_1aa6dc99e24c94d8e69a9973fe0117b970)`(Car & c)` | 
`public void `[`step`](#class_wavedash_1ab3cdea4f30862181b5aae963abed0d20)`(float dt)` | 
`public Car `[`simulate`](#class_wavedash_1a923cace525a70c89e0d7b1d060dfc25a)`()` | 

## Members

#### `public Car & `[`car`](#class_wavedash_1ade81968eb0c2ec8c06f4368b6e89a462) 

#### `public std::optional< vec2 > `[`direction`](#class_wavedash_1a9c8272af3e958ae91403227a47444253) 

#### `public Input `[`controls`](#class_wavedash_1abf1d65b84eabac88c296888837f855b1) 

#### `public bool `[`finished`](#class_wavedash_1a8399d597e5358b2cd44973ab0b4b6bb0) 

#### `public  `[`Wavedash`](#class_wavedash_1aa6dc99e24c94d8e69a9973fe0117b970)`(Car & c)` 

#### `public void `[`step`](#class_wavedash_1ab3cdea4f30862181b5aae963abed0d20)`(float dt)` 

#### `public Car `[`simulate`](#class_wavedash_1a923cace525a70c89e0d7b1d060dfc25a)`()` 

Generated by [Moxygen](https://sourcey.com/moxygen)