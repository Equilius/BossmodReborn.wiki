## Tower order starting north, going clockwise
### Example
```C#
allTowers.Sort(delegate (a,  b) {
    var north = Angle.AnglesCardinals[2];
    var xAngle = (a.Position - Arena.Center).ToAngle();
    var yAngle = (b.Position - Arena.Center).ToAngle();

    var xDeg = xAngle.AlmostEqual(north, 0.01f) ? 180f : xAngle.Deg;
    var yDeg = yAngle.AlmostEqual(north, 0.01f) ? 180f : yAngle.Deg;

    return xDeg < yDeg ? 1 : -1;
});
```