the most commonly used transition curves:

Clothoid: Also known as an Euler spiral or Cornu spiral, the clothoid is a transition curve with a varying degree of curvature that increases or decreases smoothly along its length. The curve is widely used in railway engineering due to its ability to provide a smooth transition between straight and curved track.

Cubic parabola: This is a transition curve with a constant rate of change of curvature, resulting in a curve that has a parabolic shape.

Lemniscate: This is a transition curve with a shape that resembles a figure eight. The curve is less commonly used in railway engineering, but is sometimes used in road engineering.

Cosine curve: This is a transition curve with a shape that resembles a cosine wave. The curve is less commonly used in railway engineering, but is sometimes used in road engineering.

Spiral: This is a transition curve with a constant rate of curvature that results in a curve with a continuously increasing or decreasing radius. The curve is less commonly used in railway engineering, but is sometimes used in road engineering.



The formula for converting Transverse Mercator Coordinates (Easting and Northing) to Latitude and Longitude for PRS92 is as follows:

Step 1: Convert the Easting and Northing values to the Transverse Mercator Grid.

M = (N - N0)/k
mu = M/(a*(1 - (e^2/4) - (3e^4/64) - (5e^6/256)))
e1 = (1 - sqrt(1 - e^2))/(1 + sqrt(1 - e^2))
J1 = (3e1/2 - 27e1^3/32)sin(2mu)
J2 = (21e1^2/16 - 55e1^4/32)sin(4mu)
J3 = (151e1^3/96)sin(6mu)
J4 = (1097e1^4/512)sin(8mu)
fp = mu + J1 + J2 + J3 + J4
e2 = (e^2)/(1 - e^2)
C1 = e2cos(fp)^2
T1 = tan(fp)^2
R1 = a(1 - e^2)/(1 - e^2sin(fp)^2)^1.5
N1 = a/sqrt(1 - e^2sin(fp)^2)
D = (E - E0)/(N1k)
Q1 = N1tan(fp)/R1
Q2 = D^2/2
Q3 = (5 + 3T1 + 10C1 - 4C1^2 - 9e2)D^4/24
Q4 = (61 + 90T1 + 298C1 + 45T1^2 - 3C1^2 - 252e2)D^6/720

lat = fp - Q1(Q2 - Q3 + Q4)

lon = lon0 + D - (1 + 2T1 + C1)D^3/6 + (5 - 2C1 + 28T1 - 3C1^2 + 8e2 + 24*T1^2)*D^5/120

where:

E is the Easting value
N is the Northing value
E0 and N0 are the Easting and Northing values of the false origin
a is the semi-major axis of the ellipsoid
e is the eccentricity of the ellipsoid
k is the scale factor at the central meridian
fp is the footpoint latitude
lat is the latitude
lon0 is the longitude of the central meridian
lon is the longitude
Step 2: Convert the latitude and longitude values to degrees, minutes, and seconds if desired.



