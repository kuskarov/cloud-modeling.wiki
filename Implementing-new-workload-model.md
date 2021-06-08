To implement new workload model, you should

1) Derive from `IVMWorkloadModel`

2) Override `GetWorkload()` method. This method gives struct `VMWorkload` (RAM, CPU%, bandwidth) for given time.

3) Override `Setup()` method. It accepts dictionary with strings.

4) Register this `Workload` in `custom/custom-code.h`