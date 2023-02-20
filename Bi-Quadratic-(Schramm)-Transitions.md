Bi-Quadratic (Schramm) Transitions are a type of transition curve that contain two second-degree parabolas whose radii vary as a function of curve length. These curves are used in highway and railway design, and are designed to provide a smooth transition between straight and curved segments of track or road.

The formula for the Bi-Quadratic (Schramm) Transition curve is given by:

scss
Copy code
r(s) = a*s^2 + b*s + c  if 0 ≤ s ≤ L/2
r(s) = -a*(s-L)^2 + 2*a*L*(s-L) + (a*L^2 + b*L + c) if L/2 < s ≤ L
where s is the distance along the curve, L is the length of the curve, and a, b, and c are constants that are determined by the desired start and end radii and the length of the curve.

The tangential direction at any point s along the curve is given by:

scss
Copy code
theta(s) = atan(dy/dx)
where:

scss
Copy code
dx/ds = (r(s) + e) * cos(theta(s))
dy/ds = (r(s) + e) * sin(theta(s))
e is the superelevation of the curve, which is the amount that the outer edge of the curve is raised above the inner edge to counteract the centrifugal force acting on vehicles.

To calculate the x and y coordinates at any point s along the curve, we first need to integrate the tangential direction theta(s) to obtain the heading angle at that point. We can then use the parametric equations:

scss
Copy code
x(s) = x0 + ∫[0,s](r(t) + e) * cos(theta(t)) dt
y(s) = y0 + ∫[0,s](r(t) + e) * sin(theta(t)) dt
where (x0, y0) is the starting point of the curve.

The Bi-Quadratic (Schramm) Transition curve is designed to have low values of vertical acceleration, which makes it more comfortable for passengers and reduces wear and tear on vehicles. However, it is more complex to calculate than some other types of transition curves, and may not be suitable for all applications.




