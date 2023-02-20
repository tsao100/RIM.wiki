Cubic parabolic curves are a type of transition curve used in railway and highway design that provide a smooth and gradual transition between straight sections and circular curves. Unlike the Cubic Transition (JP) curve, cubic parabolic curves have a slower rate of convergence and are therefore more commonly used in locations where a less rapid transition is desired.

The equation for the radius of curvature of a cubic parabolic curve as a function of distance s along the curve is given by:

scss
Copy code
1/R(s) = a + bs + cs^2 + ds^3
where a, b, c, and d are constants that depend on the start point, start direction, end radius, and curve length.

The x-coordinate, y-coordinate, and tangential direction at a given distance s along the cubic parabolic curve can be calculated using the following equations:

x-coordinate:

scss
Copy code
x(s) = x0 + (s - L0)cos(theta0) - (R(s) - e)sin(theta0 + phi(s))
where x0 is the x-coordinate of the start point, theta0 is the initial direction, R(s) is the radius of curvature at distance s along the curve, e is the superelevation, and phi(s) is the angle of rotation due to superelevation.

y-coordinate:

scss
Copy code
y(s) = y0 + (s - L0)sin(theta0) + (R(s) - e)cos(theta0 + phi(s))
where y0 is the y-coordinate of the start point, theta0 is the initial direction, R(s) is the radius of curvature at distance s along the curve, e is the superelevation, and phi(s) is the angle of rotation due to superelevation.

tangential direction:

scss
Copy code
theta(s) = theta0 + phi(s) - arctan((R(s)a + e)/(1 - bR(s)))
where theta0 is the initial direction, R(s) is the radius of curvature at distance s along the curve, e is the superelevation, a and b are constants that depend on the superelevation rate, and phi(s) is the angle of rotation due to superelevation.

The angle of rotation due to superelevation, phi(s), is given by:

scss
Copy code
phi(s) = arctan(2es/L(s))
where e is the superelevation, s is the distance along the curve, and L(s) is the length of the cubic parabolic curve up to distance s.

Cubic parabolic curves are widely used in railway and highway design, especially in situations where a slower and more gradual transition between straight sections and circular curves is desired. The use of these curves can help to reduce the impact of lateral forces on passengers and vehicles, leading to a safer and more comfortable ride.



