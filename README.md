# SPI Slave – UVM Verification

SPI slave interface connected to a single-port RAM, verified with a full UVM environment.

## Structure
- **RTL:** `SPI_slave.sv`, `RAM.v`, `SPI_wrapper.v`
- **UVM environment:** `sequence_item.sv`, `sequencer.sv`, `main_sequence.sv`, `reset_sequence.sv`, `driver.sv`, `monitor.sv`, `agent.sv`, `scoreboard.sv`, `coverage_collector.sv`, `environment.sv`, `config.sv`, `test.sv`, `top.sv`
- **Interface & assertions:** `slave_if.sv`, `assertions.sv`

## Running (QuestaSim)
```
vsim -do run4.do
```


## Documentation
- [`docs/SPI_Slave_UVM_Project_Overview.pdf`](docs/SPI_Slave_UVM_Project_Overview.pdf) – project overview: specification, block diagram and file guide
