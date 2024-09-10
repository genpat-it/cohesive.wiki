# My Executions Status is Stuck in "Running"

If you notice that the execution status of your tasks is always stuck in "Running," follow these troubleshooting steps to resolve the issue:

1. **Check the Process-Queue Job in Jenkins**:
   - Access your Jenkins instance.
   - Verify if the **process-queue** job is currently running.
   - If the job is not running, start it manually.

2. **Ensure the Node Controller is Active**:
   - Confirm that the **node controller** responsible for managing the execution is active.
   - If it is inactive, restart or activate the node controller.

3. **Verify the Worker Node Status**:
   - Ensure that the **worker node** responsible for processing jobs is active and operational.
   - If the worker node is down, restart it to restore functionality.

Following these steps should resolve most issues related to executions being stuck in the "Running" state.
