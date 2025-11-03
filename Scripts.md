Threading

```
var finished;

function RunProcess(processId)
{
    for (var index = 0; index < 100; index++)
        Print("Process " + processId + ": " + index);
    ++finished;
}

function main()
{
    finished = 0;
    thread RunProcess(1);
    thread RunProcess(2);
    while (finished < 2)
        yield;
}
```

Concurrency
```
var QUEUE_LOCK;

var queue;

function enqueue()
{
    var value= 0;
    while(true)
    {
        lock QUEUE_LOCK
        {
            queue += value;
            Print("Queued: " + value);
            ++value;
        }
    }
}

// dequeueing process
function dequeue()
{
    while(true)
    {
        lock QUEUE_LOCK
        {
            var index, value;
            foreach (index, value in queue)
            {
                // remove first element from queue
                queue -= value;
                Print("Dequeued: " + value);
                break;
            }
        }
    }
}

function main()
{
    QUEUE_LOCK = "queue_lock";
    queue = {};
    thread enqueue();
    thread dequeue();
    while(true) yield;
}
```