# Detached encoder patch validation

This branch exists to run the repository's GPU-patches workflow against the Metal 4 detached
encoder patch. The patch is intentionally only the command-stream foundation: it does not
advertise Metal 4 support and does not implement MTL4 queue, command-buffer, allocator,
compiler, argument-table, or pipeline APIs.

Validation is performed by scripts/test-gpu-patches.sh (series + per-commit cargo checks).
