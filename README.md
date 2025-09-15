# Data Modeling Challenge

## Overview

You are tasked with designing a data model for an electrical monitoring system that processes high-frequency sensor data from electrical circuits, breakers, and equipment. The system must handle real-time data ingestion while maintaining historical tracking capabilities for configuration changes.

## Problem Statement

Design a scalable data model that can efficiently store and query:
- Electrical circuit hierarchy and configuration data
- High-frequency sensor measurements (voltage readings)
- Historical tracking of configuration changes
- Equipment and breaker relationships

You're starting from two base models and creating a new analytical data model.

## AI Tools Usage

**You may use any AI tools available to you** (ChatGPT, Claude, Copilot, etc.) to assist with this challenge. However, you **must document what tools you used** in your solution.

Please list the AI tools you used in the `WHOAMI.md` file that you create in Step 0. Simply list the tool names (e.g., "ChatGPT, Claude, GitHub Copilot").

## Relational Model

[relational.mermaid](./relational.mermaid) contains the relational model for the electrical monitoring system. Each circuit has a true phase assignment (A, B, or C) which is configured after installation. Changes to this table are infrequent and user generated.

## Measurement Model

[measurement.mermaid](./measurement.mermaid) contains the measurement model for the electrical monitoring system. Each sensor measures voltage for all three phases (A, B, C) simultaneously, producing three voltage readings per timestamp. Use inserts of 10k/second.

# Challenge Overview

This is a **time-boxed, progressive data modeling challenge** designed to test your skills in building a data warehouse. The challenge is structured in progressive steps.

**Total Time Limit: 1 hour (designed to be challenging to complete)**

## Challenge Files

### Step Files
- `step_0_setup.md` - Repository initialization
- `step_1_basic_model.md` - Basic schema design
- `step_2_type2_dimensions.md` - Historical tracking
- `step_3_historical_updates.md` - Phase change handling
- `step_4_partitioning.md` - High-volume data strategy
- `step_5_hierarchical.md` - Panel hierarchy design
- `step_6_complete.md` - Complete solution

### Reference Files
- `data_model.mermaid` - Your Solution
- `relational.mermaid` - Relational model diagram
- `measurement.mermaid` - Measurement model diagram
- `README.md` - Original challenge description

## Tips for Success

### Time Management
1. **Don't get stuck** - Move on if you're spending too much time on one step
2. **Document decisions** - Even if you can't implement everything
3. **Focus on rationale** - Explain your thinking process

### Technical Approach
1. **Start simple** - Build complexity gradually
2. **Consider alternatives** - Document why you chose each approach
3. **Think about performance** - Consider the 10k inserts/second requirement


## Evaluation Criteria

The challenge is evaluated on:
- **Technical correctness** (30%)
- **Design rationale** (25%)
- **Alternative consideration** (20%)
- **Time management** (15%)
- **Documentation quality** (10%)

## Final Notes

This challenge is designed to be **challenging within the time limit**. The goal is not to complete everything perfectly, but to demonstrate:
- Your problem-solving approach
- Your technical decision-making process
- Your ability to work under pressure
- Your communication skills

**Remember: Quality of thinking over quantity of output.**
