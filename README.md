# SPI Slave – UVM Verification

SPI slave interface connected to a single-port RAM, verified with a full UVM environment (CSE321 Major Task).

## Structure
- **RTL:** `SPI_slave.sv`, `RAM.v`, `SPI_wrapper.v`
- **UVM environment:** `sequence_item.sv`, `sequencer.sv`, `main_sequence.sv`, `reset_sequence.sv`, `driver.sv`, `monitor.sv`, `agent.sv`, `scoreboard.sv`, `coverage_collector.sv`, `environment.sv`, `config.sv`, `test.sv`, `top.sv`
- **Interface & assertions:** `slave_if.sv`, `assertions.sv`
- **Spec:** `Major-Task_CSE321.pdf`

## Running (QuestaSim)
```
vsim -do run4.do
```
