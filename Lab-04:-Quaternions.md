# Quaternions

## Rotating with Euler Angles
In traditional transforms, we define rotations by the amount of degrees (can be expressed in either degrees or radians) that we wish to rotate, and one of the canonical axes (x, y, or z). Using `glm` we can achieve this as follows:

```c++
glm::rotate(glm::mat4(1.0f), glm::radians(45.0f), glm::vec3(1, 0, 0)); 
```
This has two problems:

* If we want to accumulate the rotation matrices (think of a camera), we have to store the matrices, which means storing 16 floats.
* This setup can produce gimbal locks.

A gimbal lock occurs when we rotate around the canonical axes in such a way that one of the axes aligns with another. This results in the loss of a degree of freedom and the object just spins in place.

## Using quaternions
While rotations are stored as matrices, we can use quaternions as an alternate way of representing rotations. Here, a quaternion is built by assigning the following values:

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;q&space;=&space;(a_x,&space;a_y,&space;a_z,&space;r)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;q&space;=&space;(a_x,&space;a_y,&space;a_z,&space;r)" title="\LARGE q = (a_x, a_y, a_z, r)" /></a>

Where the `a` are the components of the rotation axis and `r` is the angle of rotation around that axis. This immediately gives us an advantage over Euler angles as we can now rotate about arbitrary axes. That being said, quaternions can also result in gimbal locks.

## The nature of the gimbal lock
The gimbal lock occurs when we *sequentially* rotate the object around each one of the canonical axes. In other words, suppose that we are trying to construct a model matrix for a particular object. We can then define the rotation as follows:

```c++
model = model * rotateX * rotateY * rotateZ;
```

Notice that the matrices that are being multiplied do **not** rotate the entire frame in one go. Instead, the rotate the model by each axis, accumulating the rotations as they go. This will result in gimbal locks.

So, the question then is the following: how can we avoid gimbal locks entirely?

## Quaternions round 2
Recall that a quaternion allows us to rotate about an arbitrary axis. What we can do instead is to rotate the *entire* frame at once about a given axis of rotation (which is set depending on what you're trying to do) and then just accumulates the rotation on the quaternion. The resulting code would look something like this:

```c++
glm::quat temp = glm::quat(glm::vec3(...)); // Define your axis here.
quat = temp * quat;                         // Accumulate the rotation.
quat = glm::normalize(quat);                // Normalize the quaternion.
```

By doing this, we avoid gimbal locks entirely and allows us to provide rotations around arbitrary axes. More importantly, notice that we have now reduced the memory usage from 16 floats to 4. With this in mind, open `QuaternionCamera.cpp` and fill in the appropriate code to complete the camera. 

Once you have the code written in, run the program and compare and contrast the quaternion camera you just wrote with the provided maya camera from Atlas.