## Functions
| Function Signature                                               | Description                                                               | Value Range                |
|------------------------------------------------------------------|---------------------------------------------------------------------------|----------------------------|
| BLEND(name: string)                                              | Gets a blendshape with the specified name                                 | 0..1                       |
| BONE_X(name: string)                                             | Gets the X coordinate of the specified bone                               | -infinity..+infinity       |
| BONE_Y(name: string)                                             | Gets the Y coordinate of the specified bone                               | -infinity..+infinity       |
| BONE_Z(name: string)                                             | Gets the Z coordinate of the specified bone                               | -infinity..+infinity       |
| ROLL(name: string)                                               | Gets the roll of the specified bone                                       | -180..+180                 |
| PITCH(name: string)                                              | Gets the pitch of the specified bone                                      | -180..+180                 |
| YAW(name: string)                                                | Gets the yaw of the specified bone                                        | -180..+180                 |
| time()                                                           | Gets the current run time in seconds                                      | 0..+infinity               |
| sin(radian: number)                                              | Gets the sine of the specified radian                                     | -1..+1                     |
| cos(radian: number)                                              | Gets the cosine of the specified radian                                   | -1..+1                     |
| tan(radian: number)                                              | Gets the tangent of the specified radian                                  | -1..+1                     |
| sinh(radian: number)                                             | Gets the hyperbolic sine of the specified radian                          | -infinity..+infinity       |
| cosh(radian: number)                                             | Gets the hyperbolic cosine of the specified radian                        | -infinity..+infinity       |
| tanh(radian: number)                                             | Gets the hyperbolic tangent of the specified radian                       | -infinity..+infinity       |
| psin(radian: number)                                             | Gets the positive sine of the specified radian                            | 0..1 (clamp(sin(v), 0, 1)) |
| pcos(radian: number)                                             | Gets the positive cosine of the specified radian                          | 0..1 (clamp(cos(v), 0, 1)) |
| ptan(radian: number)                                             | Gets the positive tangent of the specified radian                         | 0..1 (clamp(tan(v), 0, 1)) |
| usin(radian: number)                                             | Gets the unsigned sine of the specified radian                            | 0..1 ((1+sin(v))/2)        |
| ucos(radian: number)                                             | Gets the unsigned cosine of the specified radian                          | 0..1 ((1+cos(v))/2)        |
| utan(radian: number)                                             | Gets the unsigned tangent of the specified radian                         | 0..1 ((1+tan(v))/2)        |
| abs(value: number)                                               | Gets the absolute (positive) value of the specified value.                | 0..+infinity               |
| sqrt(value: number)                                              | Gets the square root of the specified value.                              | -infinity..+infinity       |
| floor(value: number)                                             | Rounds the specified value down                                           | -infinity..+infinity       |
| ceil(value: number)                                              | Rounds the specified value up                                             | -infinity..+infinity       |
| round(value: number)                                             | Rounds the specified value to nearest integer.                            | -infinity..+infinity       |
| min(a: number, b: number)                                        | Gets the smallest of the 2 passed values.                                 | -infinity..+infinity       |
| max(a: number, b: number)                                        | Gets the biggest of the 2 passed values.                                  | -infinity..+infinity       |
| clamp(a: number, b: number, value: number)                       | Clamps the value between a..b                                             | a..b                       |
| lerp(x: number, min: number, max: number)                        | Linearly interpolates between min and max.                                | min..max                   |
| cubic(x: number, tx: number, y: number, ty: number, float value) | Interpolates between x and y with tx and ty as anchors of a cubic spline. | x..y                       |
| atan2(y: number, x: number)                                      | Gets the arc tangent of y / x in a range of -pi..+pi.                     | -pi..+pi                   |
| degrees(value: number)                                           | Gets the value converted from radians to degrees                          | -180..180                  |
| radians(value: number)                                           | Gets the value converted from degrees to radians                          | -tau..tau                  |

# Syntax
The syntax of Expression bindings is that of the scripting language [Lua](https://www.lua.org/).  
For the most part it's straight forward, though if you want to embed if statements then you'll have to do the following:

```lua
(BLEND("ftEyeBlinkLeft") > 0.5 and 1 or 0)
```
The following expression will be 0 if the left eye is half closed, 1 if more than half open.