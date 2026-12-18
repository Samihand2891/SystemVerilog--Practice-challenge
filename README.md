# SystemVerilog Practice Challenge

> I plan to learn and attempt SystemVerilog questions regularly for interview preparation and to understand verification by applying it in my projects.

This repository tracks practice challenges, solutions, testbenches, verification evidence, and lessons learned while preparing for design verification interviews.

## Objectives

- Build consistency by solving at least one SystemVerilog or verification problem regularly.
- Develop skills in data types, OOP, randomization, constraints, functional coverage, assertions (SVA), and interfaces.
- Record the reasoning, edge cases, and tradeoffs behind each solution.
- Apply the concepts to ASIC design and verification projects.

## Repository structure

```text
SystemVerilog--Practice-challenge/
├── README.md
├── ChangeLog.md
├── Decisions.md
├── Flow.md
├── Templates/
│   └── Day_Challenge_Template/
│       ├── README.md
│       ├── solution.sv
│       └── testbench.sv
├── Day_01_Constraints/
│   ├── README.md
│   ├── solution.sv
│   └── testbench.sv
├── Day_02_OOP/
│   ├── README.md
│   ├── solution.sv
│   └── testbench.sv
└── Resources/
    └── README.md
```

The two Day folders are starter entries based on the example topics in the original README. They contain no completed challenge or solution yet. Copy `Templates/Day_Challenge_Template/` for each new challenge and replace the folder name with its sequence and topic.

## Progress log

Add a row when a challenge is actually attempted. Do not mark a solution complete until its code and verification evidence have been reviewed.

| Day | Date | Topic | Question / Problem | Key concept learned | Solution |
| :---: | :---: | :--- | :--- | :--- | :---: |
| 01 | TBD | Constraints | TBD | TBD | [Starter](./Day_01_Constraints/) |
| 02 | TBD | OOP | TBD | TBD | [Starter](./Day_02_OOP/) |

## Tools and simulators

- **Language:** SystemVerilog (IEEE 1800)
- **Simulator options:** EDA Playground with a supported commercial simulator. Check the selected simulator's feature support before relying on a construct. Icarus Verilog has limited SystemVerilog support and may not run class, constraint, coverage, or assertion examples.

Record the actual simulator and version in each challenge's verification section. A compile or run result is evidence only for the checks performed; it does not prove complete functional coverage.

## Contributing

Open an issue or pull request with a question, an alternative solution, or feedback on the verification approach.
