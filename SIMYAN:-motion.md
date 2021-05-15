*Author: [ancient-sentinel](https://github.com/ancient-sentinel)* - *Last Updated: 5/6/2021*

## `SIMMotion` in *motion.py*
The SIMYAN motion service provides a means for registering, managing, and executing various motion
sequences. A motion sequence is intended to hide the complexity of building up and managing
invocations to the `ALMotion` service, as well as automatically trigger standard actions. The service
provides globalized orchestration of motion sequence actions and functionality provided in the 
`simutils.motion` package.

---

### Methods

* `registerContext(context: simutils.motion._context.MotionSequenceContext) -> qi.Bool`
  
Registers a motion sequence context with the service. Returns `True` if the registration was successful or
`False` if it was not. The `context` parameter should be an instance of a class derived from the
`simutils.motion._context.MotionSequenceContext` class, specific to a particular type of sequence.
Look at the `simutils.motion.absolute.AbsoluteMotionContext` as an example. During registration,
the service will check if it has any handlers which can handle motion sequences of that type.


* `hasContext(name: str) -> qi.Bool`
  
Checks whether the service has any contexts registered with
the specified name. Returns `True` if there is a context with that name registered; otherwise,
`False`.


* `removeContext(name: str) -> qi.Bool`

Removes the context with the specified `name`. Returns `True` if the context was found and removed;
otherwis, `False`.


* `supportsContextType(type: str) -> qi.Bool`

Returns a value indicating whether the specified context type is supported. It returns `True` if the
service has a handler for motion sequences of the specified type and `False`, otherwise.


* `executeSequence(context_name: str, sequence: simutils.motion.MotionSequence -> simutils.motion.ExecutionResult`

Executes the provided motion sequence according to the specified context. Returns a `simutils.motion.ExecutionResult`
which indicates whether the motion sequence was executed successfully or contains error information if
it was not. The specified `context_name` must match a registered context with the same type of motion
sequence data as the provided `sequence`. The `sequence` should be an instance of a class derived from
the `simutils.motion._sequence.MotionSequence` class, specific to the particular type of motion sequence
data. Look at the `simutils.motion.absolute.AbsoluteSequence` as an example. The service will invoke the
matching sequence handler, providing the context and sequence as inputs. 

This method is thread-safe and guarantees that only one motion sequence will be executed at a time.
Further, each sequence will be executed atomically, so no sequence will be interrupted by another part
way through execution. However, this does not prevent other direct calls to `ALMotion`, `ALRobotPosture`,
or other motion API methods from executing during an active sequence. This method is a blocking call.


* `stop()`

Stops and unregisters the SIMYAN motion service.

---

#### Registering Additional Motion Sequence Handlers
```python
class SIMMotion(object):
    def __init__(self, qiapp):
        """
        Initializes a new instance of the SIMMotion service.
        
        :param qiapp: (qi.Application) The hosting qi application.
        """
        # ... start of method ...
        
        self.handlers = [
            AbsoluteSequenceHandler(),
            CustomSequenceHandler()     # Add your handler to the list
        ]
        
        # ... rest of method ...

    # ... rest of class ...
```

### Recommended Extensions
* Add support for additional motion sequence types. See the `simutils.motion` package documentation for
  more information.
  
