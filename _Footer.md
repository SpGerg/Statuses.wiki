# For developers

Creating status example:
```cs
public class LowHealthStatus : IStatus
{
    public string Name => "Low health";

    public PrimitiveType Primitive => PrimitiveType.Cube;

    public Color Color => new Color(255, 0, 0);

    public CategoryType Category => CategoryType.Negative;
}
```

If you want your status to be used in EnableRandom method,
register status:
```cs
API.Register<LowHealthStatus>();
```

Enable and disable example:
```cs
private IEnumerator<float> CheckHealthCoroutine()
{
    while (true)
    {
        foreach (var player in Exiled.API.Features.Player.List)
        {
            if (!player.IsAlive) continue;

            if (player.Health < 35)
            {
                API.API.Enable<LowHealthStatus>(player);
            }
            else
            {
                API.API.Disable<LowHealthStatus>(player);
            }
        }

        yield return Timing.WaitForOneFrame;
    }
}
```