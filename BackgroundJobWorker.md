```csharp
internal class BackgroundJobWorker
{
    public int Index;

    public BackgroundWorker Worker;
    public ConcurrentQueue<BackgroundJob> Jobs;
    public bool standAlone;
}
```