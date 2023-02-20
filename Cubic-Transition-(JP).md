The Cubic Transition (JP) curve is a type of transition curve used in Japan that approximates a cubic polynomial. The formula for calculating the coordinates, radius, and tangential direction at a given distance along the curve is as follows:

Let s be the distance from the start point along the curve, s0 be the distance from the start point to the beginning of the curve, L be the length of the curve, R be the radius of the circular arc at the end of the curve, theta0 be the initial direction of the curve, and phi be the angle of the chord between the start and end points of the curve. The parameters a, b, c, and d are defined as follows:

a = (6 * R + L * tan(theta0)) / (6 * L)
b = -(3 * R + L * tan(theta0)) / (2 * L)
c = (R - L * tan(phi / 2)) / (2 * L * (s0 + L))
d = -(2 * R + L * tan(phi / 2)) / (2 * L * (s0 + L))

The radius of the curve at a distance s from the start point is given by:

R(s) = (a * (s - s0)^3 + b * (s - s0)^2 + c * (s - s0) + d)^-1

The coordinates (x, y) of a point on the curve at a distance s from the start point are given by:

x(s) = x0 + (s - s0) * cos(theta0) - R(s) * sin(theta0 + (s - s0) * a * (s - s0) / 2)
y(s) = y0 + (s - s0) * sin(theta0) + R(s) * cos(theta0 + (s - s0) * a * (s - s0) / 2)

The tangential direction of the curve at a distance s from the start point is given by:

theta(s) = theta0 + (s - s0) * a * (s - s0) / 2 - atan((R(s) * a * (s - s0) + R(s)^2 * c) / (1 - R(s) * b))

Note that in this formula, x0, y0, and theta0 are the x and y coordinates and the direction of the start point, respectively.

Using these formulas, we can calculate the radius, coordinates, and tangential direction of the Cubic Transition (JP) curve at any point along the curve, given the start point, start direction, end radius, and curve length.



