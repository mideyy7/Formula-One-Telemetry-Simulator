# RaceCondition-Z: F1 Telemetry Simulator

**A multithreaded Formula 1 race simulator in C++23, built to exercise hand-written lock-free
concurrency.** 20 drivers stream physics-based telemetry at 50 Hz across five threads. The threads are
coordinated by lock-free queues and compare-and-swap (CAS) state machines on the hot paths, with a
single-writer, multiple-reader `shared_mutex` only where shared reads are needed.

**Stack:** C++23 · CMake · GoogleTest · ThreadSanitizer · Python (benchmark harness)

<img src="docs/race_run.png" alt="Console output of a race: a pit stop, a track-limits penalty, and the final classification" width="800">

## Highlights

- **Lock-free SPSC ring buffer**: about **12× the throughput** of a `std::mutex` + `std::deque` queue
  (28M vs 2.4M ops/sec), with explicit acquire/release ordering and cache-line padding. Padding alone
  measured 1.3× faster.
- **Vyukov-style lock-free MPSC queue** for race-control events from up to three concurrent producers.
- **CAS state machines** for penalties and for claiming the fastest lap, where exactly one thread can
  win a real cross-thread race.
- **Thread pool** built on `packaged_task` and `future`.
- **55 GoogleTest cases**, including a dedicated multithreaded stress test for every concurrent
  primitive. The test suites **and the live binary** run clean under ThreadSanitizer.

## Architecture

<img src="docs/architecture.svg" alt="Thread and data-flow diagram: Generator, LapTimeConsumer and Main threads plus a two-worker thread pool, connected through an SPSC ring buffer, an MPSC event queue, and shared_mutex-guarded state" width="100%">

| Thread | Job |
| --- | --- |
| **Generator** (`std::jthread`) | Runs the 50 Hz physics tick for all 20 drivers, publishes standings, pushes telemetry frames into the SPSC buffer, and drains the MPSC event queue |
| **Pool worker ×2** | Track-limits checks and weather updates, run off the hot path. Both push events into the MPSC queue |
| **LapTimeConsumer** (`std::jthread`) | Consumes telemetry and races to claim the fastest lap with a CAS retry loop |
| **Main** | Reads the leaderboard, weather and penalties every 500 ms and prints the live race view |

The SPSC buffer carries the high-rate telemetry stream. The MPSC queue carries low-rate race-control
events (track limits, weather changes, penalties) into a single consumer.

## Benchmarks

Each lock-free structure is measured against a `std::mutex` + `std::deque` baseline on the same workload,
built with `-O3` on an Apple M1 (8 cores).

| Component | Result |
| --- | --- |
| SPSC ring buffer, 10M frames | **~28M ops/sec**, **~12×** the mutex baseline |
| SPSC `push()` latency | p50 42 ns · p99 84 ns |
| MPSC queue, 4 producers | **~10M ops/sec**, 1.7× the mutex baseline |
| Thread pool, submit to start | p50 ~4 µs · p99 23 µs |
| Leaderboard reads, 7 readers + 1 writer | ~2M reads/sec |

<img src="docs/benchmarks.png" alt="Benchmark harness output with throughput and latency percentiles" width="800">

**Why MPSC gains less:** every push heap-allocates a node, and that allocator cost is paid with or
without a lock. A node freelist or a bounded array-based design would remove it. That's the next
improvement, along with batched SPSC push and pop, and replacing the consumer's polling loop with
`atomic::wait`.

## Build and run

Requirements: a C++23 compiler (Clang 15+ or GCC 12+), CMake 3.20 or newer, and Python 3. GoogleTest
is fetched automatically.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build -j
./build/src/RaceCondition-z                  # run a full race
ctest --test-dir build --output-on-failure   # all 6 test suites
python3 benchmarks/benchmark.py              # build and run the benchmarks
```

ThreadSanitizer build:

```bash
cmake -S . -B build-tsan -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS="-fsanitize=thread -g -O1"
cmake --build build-tsan -j && ctest --test-dir build-tsan && ./build-tsan/src/RaceCondition-z
```

<img src="docs/test_run.png" alt="Release build, the full CTest run, and ThreadSanitizer on the live binary with zero warnings" width="800">

## Design notes

- **Single-flight job submission instead of locks inside each system.** The track-limits and weather
  systems hold unsynchronised random-number state. Rather than add a mutex to each one, the generator
  keeps a `std::future` for each job, so at most one call to each system is ever running.
- **Snapshots copied by value.** Driver states are copied before they're handed to a pool worker,
  because a reference would race with the next tick's update.

## Layout

```
src/common/        shared data, the leaderboard (shared_mutex), race state (atomics and CAS)
src/concurrency/   SPSC ring buffer, MPSC queue, thread pool
src/simulation/    telemetry generator, lap-time consumer
src/race_control/  track limits, penalty enforcer, weather
tests/             GoogleTest suites (same layout as src/)
benchmarks/        benchmark binary and Python harness
```
