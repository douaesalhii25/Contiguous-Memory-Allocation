# Contiguous Memory Allocation

Operating Systems laboratory project exploring contiguous memory allocation in C using the First Fit and Best Fit algorithms.

## Features

- Dynamic memory allocation and deallocation
- First Fit and Best Fit strategies
- Linked-list-based memory management
- Memory bitmap visualization

## Experimental Results

| Metric | First Fit | Best Fit |
|---|---:|---:|
| Allocation attempts | 100 | 100 |
| Successful allocations | 85 | 86 |
| Failed allocations | 15 | 14 |
| Released blocks | 50 | 50 |
| Success rate | 85% | 86% |

Best Fit achieved a slightly higher success rate for the tested workload.

## Technologies

C, GCC, Linked Lists, Operating Systems, Visual Studio Code.

## Author

Douae SALHI - Computer Science Student at Southwest Petroleum University.

Based on course-provided sample code, extended with Best Fit implementation and experimental comparison.
