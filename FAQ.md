### 1. How to write a CleanPlan of using CSV file?
A sample of CleanPlan using CSV file is like this
```json
{
    "source" : {
        "type" : "csv",
        "file" : ["test/src/qa/qcri/nadeef/test/input/dumptest.csv"]
    },
    "rule" : [
        {
            "name" : "myFd",
            "type" : "fd",
            "value" : ["B|A, C"]
        }
    ]
}
```