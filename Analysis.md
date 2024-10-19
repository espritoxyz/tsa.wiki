In analysis mode, the TSA CLI produces output in the [SARIF](https://github.com/microsoft/sarif-tutorials/blob/main/docs/1-Introduction.md). It consists of executions that would fail with a TVM error code.

Each execution contains the following data:
- An identifier of the method analyzed.
- Input parameters that should be passed to this method.
- The last TVM bitcode instruction that would raise the TVM error.
- Resulting TVM error code.