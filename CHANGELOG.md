## [Unreleased]

## [0.16.3] - 2026-12-30

- Prevent lost wakeups in `AtomicConditionVariable#wait`

## [0.16.2] - 2026-12-28

- Keep temporary `AtomicThreadPool` workers when short items finish during blocking work
- Prevent Ractor-local GC from collecting shared `Atom` instances

## [0.16.1] - 2026-10-18

- Grow `AtomicThreadPool` until Ruby execution uses three quarters of one CPU

## [0.16.0] - 2026-10-18

- Add `AtomicThreadPool#wait_for_capacity`

## [0.15.5] - 2026-09-03

- Adapt `AtomicThreadPool` scaling to workload pressure

## [0.15.4] - 2026-09-01

- Keep temporary `AtomicThreadPool` workers alive for five seconds
- Speed up `AtomicThreadPool` scaling for blocking work

## [0.15.3] - 2026-08-31

- Prevent enqueues from racing `AtomicThreadPool#shutdown`
- Remove interrupted waiters from `AtomicConditionVariable`
- Replace `Thread.pass` busy-wait with `sleep` in `AtomicCountDownLatch#wait`

## [0.15.2] - 2026-08-30

- Avoid thread event hook overhead for fixed thread pools

## [0.15.1] - 2026-08-30

- Prevent OS scheduling delays from stopping adaptive thread pool growth

## [0.15.0] - 2026-08-29

- Add adaptive scaling to `AtomicThreadPool` with `max_size:`

## [0.14.1] - 2026-08-20

- Fix O(n) in `AtomicThreadPool#length` by tracking the alive count

## [0.14.0] - 2026-08-15

- Replace the `AtomicConditionVariable` waiter list with a native doubly-linked list
- Replace the two-stack queue in `AtomicThreadPool` with `AtomicQueue`
- Add `AtomicQueue`

## [0.13.0] - 2026-06-12

- Replace `sleep` with `AtomicConditionVariable` in idle `AtomicThreadPool` workers
- Add `AtomicConditionVariable`

## [0.12.0] - 2026-05-18

- Wake idle `AtomicThreadPool` workers on enqueue

## [0.11.1] - 2026-05-17

- Replace `Thread.pass` busy-wait with `sleep` in idle `AtomicThreadPool` workers

## [0.11.0] - 2026-05-10

- Use `warn` in `AtomicThreadPool` error output
- Add `on_error:` to `AtomicThreadPool`
- Remove redundant `Thread.pass` spin in `AtomicThreadPool#shutdown`
- Fix O(n) performance issue in `AtomicThreadPool` queue by using two-stack linked list

## [0.10.0] - 2025-11-09

- Add `AtomicThreadPool#active_count`
- Make native extension methods private
- Add YARD documentation and inline RBS type signatures
- Replace ruby 3.5 references with 4.0

## [0.9.0] - 2025-11-05

- Switch `AtomicThreadPool` back to atomics now that Ractor safety is lazy
- Don't enforce Ractor safety unless crossing Ractor boundaries
- Add `AtomicThreadPool#size` and `AtomicThreadPool#queue_size` aliases

## [0.8.1] - 2025-11-01

- Don't require `AtomicThreadPool#<<` to be given a shareable proc

## [0.8.0] - 2025-11-01

- Fix Ractor safety
- Make `ArgumentError` messages consistent
- Implement write barriers for `Atom`

## [0.7.2] - 2025-10-26

- Revert "Fix O(n) performance issue in `AtomicThreadPool#<<` by using linked list"

## [0.7.1] - 2025-10-26

- Fix O(n) performance issue in `AtomicThreadPool#<<` by using linked list

## [0.7.0] - 2025-10-20

- Improve thread safety, performance, and error handling across atomic classes

## [0.6.6] - 2025-10-16

- Fix individual file requires

## [0.6.5] - 2025-10-16

- Move shortcut aliases for `AtomicRuby` namespaced classes to respective files

## [0.6.4] - 2025-10-15

- Fix Ractor safety by properly marking native extension methods as safe

## [0.6.3] - 2025-10-15

- Standardize directory structure to fix native extension loading

## [0.6.2] - 2025-10-15

- Use `require` instead of `require_relative` for loading native extension

## [0.6.1] - 2025-10-15

- Exclude pre-compiled native extensions from gem files

## [0.6.0] - 2025-10-15

- Make `Atom`, `AtomicBoolean`, and `AtomicCountDownLatch` Ractor shareable

## [0.5.1] - 2025-07-26

- Revert `wrap_struct_name` back to `AtomicRuby::Atom`

## [0.5.0] - 2025-07-17

- Add shortcut aliases for `AtomicRuby` namespaced classes

## [0.4.0] - 2025-07-06

- Revert "Fix `AtomicThreadPool#<<` shutdown check race condition"
- Add `:name` to `AtomicThreadPool` initializer
- Add `AtomicCountDownLatch`

## [0.3.2] - 2025-06-14

- Fix `AtomicThreadPool#<<` shutdown check race condition

## [0.3.1] - 2025-06-08

- Fix current queue being mutated in `AtomicThreadPool#<<`

## [0.3.0] - 2025-06-08

- Add `AtomicBoolean`

## [0.2.0] - 2025-06-07

- Add `AtomicThreadPool`
- Require ruby >= 3.3
- Make `Atom#value` atomic

## [0.1.0] - 2025-06-06

- Initial release
