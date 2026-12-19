# Python Mastery

I’m rebuilding my Python skills through small exercises, debugging challenges and tested projects. Each phase ends with an assessment and a project. The final project brings the pieces together in a real-time telemetry monitor.

**10 phases** · **124 topics** · **300+ planned exercises** · **10 phase projects** · **1 capstone**

[Curriculum](#curriculum) · [Run locally](#run-locally) · [Progress tracker](#progress-tracker) · [Capstone](#capstone)

## Curriculum

Start with [Variables and data types](./phase_01_fundamentals/topic_01_variables/). The phase links open the code folders. Expand a phase in the [progress tracker](#progress-tracker) to see each topic.

| Phase | Code | Topics | Planned project |
| --- | --- | ---: | --- |
| 01 | [Python fundamentals](./phase_01_fundamentals/) | 01–08 | Command-line calculator |
| 02 | [Built-in data structures](./phase_02_data_structures/) | 09–16 | Inventory manager |
| 03 | [Functions and memory](./phase_03_functions_and_memory/) | 17–27 | Student grade processor |
| 04 | [Practical Python](./phase_04_practical_python/) | 28–38 | System log analyzer |
| 05 | [Object-oriented programming](./phase_05_oop/) | 39–50 | Simulated sensor monitor |
| 06 | [Data structures and algorithms](./phase_06_algorithms/) | 51–68 | Priority-based task scheduler |
| 07 | [Advanced Python](./phase_07_advanced_python/) | 69–81 | Streaming data pipeline |
| 08 | [Software engineering](./phase_08_software_engineering/) | 82–96 | Tested, reusable Python package |
| 09 | [Systems and concurrency](./phase_09_systems_and_concurrency/) | 97–110 | Concurrent telemetry collector |
| 10 | [Python internals and optimization](./phase_10_python_internals/) | 111–124 | Data processor performance study |

## Run locally

Use Git and [uv](https://docs.astral.sh/uv/). The project pins Python 3.14.

~~~bash
git clone https://github.com/TonyBTran2003/python-mastery.git
cd python-mastery
uv sync --locked
~~~

Run these checks from the repository root.

~~~bash
uv run pytest
uv run ruff check .
uv run ruff format --check .
~~~

The first command runs the [test suite](./tests/). The next two check for code issues and formatting changes. The repository-wide Ruff checks skip intentionally broken exercises named `debugging.py`.

To run just the [first topic’s tests](./tests/phase_01_fundamentals/test_variables.py), use the following command.

~~~bash
uv run pytest tests/phase_01_fundamentals/test_variables.py
~~~

## Practice routine

1. Write a short explanation in `notes.md`. Predict the output of `examples.py` before running it.
2. Solve a problem in `practice.py` and test a typical input, an edge case and an invalid input where applicable.
3. Find the bug in `debugging.py`. Explain what caused it and how to reproduce it.
4. Run the checks, review the changes and record any trade-offs in time, memory or readability.

## Progress tracker

Mark a topic complete by changing `[ ]` to `[x]` once you can solve a fresh problem independently and explain the result. Track assessments and [projects](./projects/) separately. Environment checks do not count toward topic completion.

<details open>
<summary><strong>01 · Python fundamentals</strong> (8 topics)</summary>

- [ ] 01 · Variables and data types
- [ ] 02 · Type conversion
- [ ] 03 · Arithmetic, comparison, logical and bitwise operators
- [ ] 04 · Input, output and f-strings
- [ ] 05 · Conditionals
- [ ] 06 · For and while loops
- [ ] 07 · Loop control and loop else clauses
- [ ] 08 · Strings, indexing and slicing

- [ ] Complete the phase assessment
- [ ] Build and test the project — Command-line calculator

</details>

<details>
<summary><strong>02 · Built-in data structures</strong> (8 topics)</summary>

- [ ] 09 · Lists
- [ ] 10 · Tuples, packing and unpacking
- [ ] 11 · Dictionaries
- [ ] 12 · Sets and set operations
- [ ] 13 · Nested collections and matrices
- [ ] 14 · List, dictionary and set comprehensions
- [ ] 15 · Built-ins including zip, enumerate, any and all
- [ ] 16 · Sorting with custom keys

- [ ] Complete the phase assessment
- [ ] Build and test the project — Inventory manager

</details>

<details>
<summary><strong>03 · Functions and memory</strong> (11 topics)</summary>

- [ ] 17 · Functions, parameters and return values
- [ ] 18 · Default, positional and keyword-only arguments
- [ ] 19 · Variable arguments with `*args` and `**kwargs`
- [ ] 20 · Scope, global and nonlocal
- [ ] 21 · Object references and assignment
- [ ] 22 · Mutability
- [ ] 23 · Shallow and deep copies
- [ ] 24 · Equality and identity
- [ ] 25 · Recursion and the call stack
- [ ] 26 · Lambda expressions
- [ ] 27 · Higher-order functions

- [ ] Complete the phase assessment
- [ ] Build and test the project — Student grade processor

</details>

<details>
<summary><strong>04 · Practical Python</strong> (11 topics)</summary>

- [ ] 28 · Exception handling
- [ ] 29 · Raising and defining exceptions
- [ ] 30 · Reading and writing files
- [ ] 31 · CSV and JSON
- [ ] 32 · Modules and imports
- [ ] 33 · Packages and project structure
- [ ] 34 · Virtual environments and dependencies
- [ ] 35 · File system operations
- [ ] 36 · Dates, times and time zones
- [ ] 37 · Regular expressions
- [ ] 38 · Command-line arguments with argparse

- [ ] Complete the phase assessment
- [ ] Build and test the project — System log analyzer

</details>

<details>
<summary><strong>05 · Object-oriented programming</strong> (12 topics)</summary>

- [ ] 39 · Classes, objects and methods
- [ ] 40 · Initialization with `__init__`
- [ ] 41 · Class and instance attributes
- [ ] 42 · Instance, static and class methods
- [ ] 43 · Encapsulation and properties
- [ ] 44 · Inheritance and `super()`
- [ ] 45 · Polymorphism and duck typing
- [ ] 46 · Abstract base classes
- [ ] 47 · Composition
- [ ] 48 · Special methods and operator overloading
- [ ] 49 · Dataclasses
- [ ] 50 · Enumerations

- [ ] Complete the phase assessment
- [ ] Build and test the project — Simulated sensor monitor

</details>

<details>
<summary><strong>06 · Data structures and algorithms</strong> (18 topics)</summary>

- [ ] 51 · Time and space complexity
- [ ] 52 · Counter, defaultdict and deque
- [ ] 53 · Array and string traversal
- [ ] 54 · Hash tables and collisions
- [ ] 55 · Two pointers
- [ ] 56 · Sliding windows
- [ ] 57 · Prefix sums
- [ ] 58 · Stacks
- [ ] 59 · Queues
- [ ] 60 · Linked lists
- [ ] 61 · Binary search
- [ ] 62 · Sorting algorithms
- [ ] 63 · Trees and traversals
- [ ] 64 · Heaps and priority queues
- [ ] 65 · Graph traversal with BFS and DFS
- [ ] 66 · Backtracking
- [ ] 67 · Greedy algorithms
- [ ] 68 · Dynamic programming

- [ ] Complete the phase assessment
- [ ] Build and test the project — Priority-based task scheduler

</details>

<details>
<summary><strong>07 · Advanced Python</strong> (13 topics)</summary>

- [ ] 69 · Iterables and iterators
- [ ] 70 · Generators and yield
- [ ] 71 · Generator expressions
- [ ] 72 · Closures
- [ ] 73 · Decorators and functools.wraps
- [ ] 74 · Parameterized decorators
- [ ] 75 · Context managers
- [ ] 76 · Functional tools in functools and itertools
- [ ] 77 · Type hints and unions
- [ ] 78 · Generics, protocols and type variables
- [ ] 79 · Structural pattern matching
- [ ] 80 · Descriptors
- [ ] 81 · Metaclasses

- [ ] Complete the phase assessment
- [ ] Build and test the project — Streaming data pipeline

</details>

<details>
<summary><strong>08 · Software engineering</strong> (15 topics)</summary>

- [ ] 82 · Readable code and naming
- [ ] 83 · PEP 8 and Python idioms
- [ ] 84 · Design principles and trade-offs
- [ ] 85 · Unit tests with pytest
- [ ] 86 · Fixtures and parametrization
- [ ] 87 · Mocking and dependency isolation
- [ ] 88 · Integration tests
- [ ] 89 · Debugging and tracebacks
- [ ] 90 · Logging
- [ ] 91 · Linting and formatting
- [ ] 92 · Static type checking
- [ ] 93 · Factory, strategy and observer patterns
- [ ] 94 · Dependency injection
- [ ] 95 · Safe refactoring
- [ ] 96 · Packaging with `pyproject.toml`

- [ ] Complete the phase assessment
- [ ] Build and test the project — Tested, reusable Python package

</details>

<details>
<summary><strong>09 · Systems and concurrency</strong> (14 topics)</summary>

- [ ] 97 · Processes and threads
- [ ] 98 · The global interpreter lock
- [ ] 99 · Multithreading
- [ ] 100 · Locks, semaphores and events
- [ ] 101 · Race conditions and deadlocks
- [ ] 102 · Multiprocessing
- [ ] 103 · Thread and process pools
- [ ] 104 · Async functions and event loops
- [ ] 105 · Tasks, cancellation and timeouts
- [ ] 106 · Interprocess communication
- [ ] 107 · TCP, UDP and sockets
- [ ] 108 · HTTP and APIs
- [ ] 109 · Binary data and struct
- [ ] 110 · Subprocesses

- [ ] Complete the phase assessment
- [ ] Build and test the project — Concurrent telemetry collector

</details>

<details>
<summary><strong>10 · Python internals and optimization</strong> (14 topics)</summary>

- [ ] 111 · Source code, compilation and bytecode
- [ ] 112 · CPython execution frames
- [ ] 113 · Bytecode inspection with dis
- [ ] 114 · Memory allocation and reference counting
- [ ] 115 · Garbage collection and reference cycles
- [ ] 116 · Interning, identity and object storage
- [ ] 117 · List and dictionary internals
- [ ] 118 · Memory optimization with slots, generators and views
- [ ] 119 · Benchmarking with timeit
- [ ] 120 · Profiling with cProfile and tracemalloc
- [ ] 121 · Caching and memoization
- [ ] 122 · Object creation and method resolution order
- [ ] 123 · Python and C interoperability
- [ ] 124 · Free-threaded Python

- [ ] Complete the phase assessment
- [ ] Build and test the project — Data processor performance study

</details>

## Capstone

### [Real-time telemetry monitoring system](./capstone/)

Build a service that receives readings from simulated sensors and makes them available through a REST API.

- [ ] Simulate multiple sensors and decode binary packets.
- [ ] Validate readings and flag abnormal values.
- [ ] Collect readings concurrently and recover from communication failures.
- [ ] Store measurements in SQLite and expose historical readings through FastAPI.
- [ ] Add command-line configuration and logging.
- [ ] Test individual components and the full path from sensor to API.
- [ ] Measure throughput and memory use, then document the effect of one optimization.
