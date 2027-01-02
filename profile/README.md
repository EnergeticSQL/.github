<!-- markdownlint-disable MD025 MD033 -->
# Why Energetic?

## *Because DB query cache can be empty (frequent updates) or even unavailable (e.g. in Galera clusters)*

<br><br>

![Energetic – Parallel SQL Execution](../media/energetic-in-a-nutshell.png)

# Quickstart for Magento

1. Install main module: [`energetic/m2-energetic`](https://github.com/EnergeticSQL/m2-energetic)

    This module is always required. It comes with pre-built schedules for stock Magento 2 OpenSource / Commerce / MageOS installations.

2. For complex Magento 2 setups (where you have many external modules and customizations - there are many additional SQL queries on PDP) you can use module: [`energetic/m2-energetic-collector`](https://github.com/EnergeticSQL/m2-energetic-collector)

    With it you can collect samples of queries and process them into custom schedule.

3. For benchmarking use module: [`energetic/m2-energetic-benchmark`](https://github.com/EnergeticSQL/m2-energetic-benchmark)
