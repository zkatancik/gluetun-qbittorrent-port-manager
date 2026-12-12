## Coordination

Keep closely related work together.
Delegate when independent work can proceed in parallel, a separate context would help, or a reviewer can assess a specific risk.
When the user requests forks, use the original chat as the feature parent and fork one child chat per story.
The parent defines each story’s outcome, scope, and dependencies and checks the combined result.
For an explicitly requested full workflow, use slice builder → slice reviewer → slice simplifier → integrator → story reviewer → story simplifier.

### When handing off work

For port updates, hand off the sequence of forwarded-port values and the expected calls to the test qBittorrent endpoint.

## Project verification

Exercise a forwarded-port change with a temporary port file and a test qBittorrent endpoint.
Check repeated reads of the same value and recovery when the file or endpoint becomes available late.
