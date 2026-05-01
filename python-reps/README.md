# List of things to do

## Decorators

- [ ] Timer decorator
- [ ] Retry decorator
- [ ] Decorator preserving function metadata with `functools.wraps`
- [ ] Decorator that takes arguments `@retry(times=3, delay=0.2)
- [ ] Decorator that works on sync and async functions
- [ ] Class-based decorator
- [ ] Decorators to instrument a fake service layer

## Context Manager & Resource Boundaries

- [ ] Context manager using a class with `__enter__`/`__exit__`
- [ ] Same thing with `contextlib.contextmanager`
- [ ] DB transaction simulator
- [ ] Temporary config override manager
- [ ] Timing context manager
- [ ] Async context manager
- [ ] Use in a FastAPI-style dependency.

## Iterators, Generators, Streaming

- [ ] Custom iterator class
- [ ] Re-write as a generator
- [ ] `batched(iterable, n)`
- [ ] `sliding_window(iterable, size)`
- [ ] Streaming file parser
- [ ] Generator pipeline: read -> normalize -> filter -> batch
- [ ] Add backpressure behavior with bounded queues

## Typing, Protocols, Dependency Boundaries

- [ ] Define a `Protocol`
- [ ] Implement two classes satisfying protocol without inheriting from it
- [ ] Use `TypeVar` and generics for a repository interface
- [ ] Use `Callable`, `ParamSpec` and typed decorators
- [ ] Use `dataclass`, `pydantic`, and plain class versions of the same model
- [ ] Small dependency-injection container manually
- [ ] Refactor a previous exercise using Protocols

## Threads

- [ ] Start one thread
- [ ] Start 10 threads and join them
- [ ] Use `ThreadPoolExecutor`
- [ ] Use a `queue.Queue`
- [ ] Use a lock incorrectly, then correctly
- [ ] Build a threaded download simulator
- [ ] Add timeout/cancellation behavior

## Multiprocessing

- [ ] Use `ProcessPoolExecutor`
- [ ] Compare thread vs process speed on CPU-bound work
- [ ] Pass simple data between processes
- [ ] Hit a pickling error and fix it
- [ ] Use `multiprocessing.Queue`
- [ ] Use initializer funcitons for model loading simulation
- [ ] Build a parallel map with progress

## asyncio

- [ ] Write an `async def` function
- [ ] Use `await asyncio.sleep`
- [ ] Use `asyncio.gather`
- [ ] Use `asyncio.Semaphore`
- [ ] Use `asyncio.Queue`
- [ ] Write a producer/consumer pipeline
- [ ] Add cancellation and timeout handling

## sync / async boundary

- [ ] Call blocking code inside async and observe the problem
- [ ] Move blocking work to a thread with `asyncio.to_thread`
- [ ] Use a process pool from async code
- [ ] Wrap sync API behind async interface
- [ ] Build graceful shutdown
- [ ] Add structured logging around task lifecycle

## Middleware

- [] Write middleware wrapper
- [] Chain multiple middleware functions
- [] Add logging middleware
- [] Add auth middleware
- [] Add exception middleware
- [] Add timing/tracing middleware
- [] Recreate a minimal ASGI call chain

## Testing Primitives

- [] Test a pure function
- [] Test exception behavior
- [] Test a class with state
- [] Use fixtures
- [] Use monkeypatching
- [] Test async code
- [] Test concurrency behavior

## Profiling and Performance

- [] Use `time.perf_counter`
- [] Use `cProfile`
- [] Use `py-spy` or `scalene`
- [] Compare list comprehension vs generator
- [] Compare Python loop vs NumPy
- [] Compare threads vs processes
- [] Write a tiny C extension or Cython/pybind example

## Packaging small tools

- [] Create package with `pyproject.toml`
- [] Add a CLI entrypoint
- [] Add tests
- [] Add type checking
- [] Add linting
- [] Add README examples
- [] Publish locally / install with `uv tool install`
