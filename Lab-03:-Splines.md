# Splines

## Constructing a Bezier Spline
In order to construct a Bezier spline, we need 4 control points and the basis matrix for the spline. Recall that the basis matrix for Bezier is the following:

<a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\begin{pmatrix}&space;1&space;&&space;0&space;&&space;0&space;&&space;0\\&space;-3&space;&&space;3&space;&&space;0&space;&&space;0\\&space;3&space;&&space;-6&space;&&space;3&space;&&space;0\\&space;-1&space;&&space;3&space;&&space;-3&space;&&space;1&space;\end{pmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\large&space;\begin{pmatrix}&space;1&space;&&space;0&space;&&space;0&space;&&space;0\\&space;-3&space;&&space;3&space;&&space;0&space;&&space;0\\&space;3&space;&&space;-6&space;&&space;3&space;&&space;0\\&space;-1&space;&&space;3&space;&&space;-3&space;&&space;1&space;\end{pmatrix}" title="\large \begin{pmatrix} 1 & 0 & 0 & 0\\ -3 & 3 & 0 & 0\\ 3 & -6 & 3 & 0\\ -1 & 3 & -3 & 1 \end{pmatrix}" /></a>

Given 4 control points, and a parameter, we can then construct the coordinates of a point in the spline as follows:

<a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;x(t)&space;=&space;\begin{pmatrix}&space;xc_0\\&space;xc_1\\&space;xc_2\\&space;xc_3&space;\end{pmatrix}&space;B&space;\begin{pmatrix}&space;1&space;&&space;t&space;&&space;t^2&space;&&space;t^3&space;\end{pmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\large&space;x(t)&space;=&space;\begin{pmatrix}&space;xc_0\\&space;xc_1\\&space;xc_2\\&space;xc_3&space;\end{pmatrix}&space;B&space;\begin{pmatrix}&space;1&space;&&space;t&space;&&space;t^2&space;&&space;t^3&space;\end{pmatrix}" title="\large x(t) = \begin{pmatrix} xc_0\\ xc_1\\ xc_2\\ xc_3 \end{pmatrix} B \begin{pmatrix} 1 & t & t^2 & t^3 \end{pmatrix}" /></a>

Where xc's are the x-coordinates of the control points, and B is the Bezier basis matrix. The coordinates for y and z can be obtained similarly.
Implement this algorithm in `evaluateSpline` contained in `Spline.cpp`.

## Walking through a Spline
Now that we can construct a spline and evaluate it at arbitrary points, let us discuss how to make an object move along the spline. To accomplish this, we need a few things:

* We need to know how long the object will take to traverse the spline. Recall that the parametric parameter in a spline runs from [0, 1]. Since we know the time that it will take the object to traverse the spline (and we also know the framerate), we can then compute the number of frames during which the object will be moving along the curve. 
* We need the incremental arc-length of the spline. For each subdivision of the spline, we need to know the accumulated length (so the total distance that we have walked to this point). This will be used to compute the parameter t based on the current frame.

With this in mind, let's take a look at `interpolateOnSpline`. The first thing that this function does is to grab the total arc-length of the spline (which is stored at the final index of the arc-length table). From there, it computes the delta between each frame, and finally computes the current distance that we are at.

The next part is to use the arc-length table to retrieve the an index. This tells us *where* we currently are in the spline. This index is then used to compute the parameter t which is then evaluated according to the formula that we had discussed previously.

The generation of the arc-length table is handled in `generateArcLengthTable` and is basically the accumulation of lengths of each segment as an approximation of the true arc-length. To do this, we first need to compute 2 points on the spline by providing two parameters. These can be computed as `(i - 1) * scale` and `i * scale`. Once we obtain the two points, we can compute the distance between them (`glm::length`) and what we enter at the table is the accumulated sum.

Once everything is working correctly, the sphere should move along the path of the spline.
