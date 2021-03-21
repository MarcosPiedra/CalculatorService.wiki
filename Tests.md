There are two project create as test:

**CalculatorService.WebAPI.Tests.Integration:**
- It is focused to test several components at the same time, for instance a check that the method /div (calling by a http client) will respond correctly with the proper parameters.

**CalculatorService.WebAPI.Tests.Unit**
- Focused on the components and will expect correct behavior in the system. Using mocks/stub for replace the service (mostly using by constructor).