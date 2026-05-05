# CO₂ Trajectory Analyzer

A data pipeline exploring whether renewable energy investment actually reduces emissions —
or whether economic growth always cancels the gains.

## The question

Over the last 30 years, many countries invested heavily in renewable energy.
The assumption is that more renewables → lower CO₂. But is that true at the country level,
when controlling for economic growth?

This project processes 30+ years of emissions and energy data for 180+ countries
to classify each country's trajectory and find the counterintuitive cases.

## What I found

> *(to be filled after running the pipeline — Day 3)*

## Why Apache Beam

The same pipeline code runs in batch mode today (processing the full historical CSV)
and could be migrated to streaming — for example, ingesting real-time sensor data
from national energy grids — without rewriting the transformation logic.
Apache Beam's portability model is the reason for this choice over a plain Spring Batch job.

## Architecture