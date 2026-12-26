# Paridade e display em Verilog

Trabalho acadêmico de Introdução aos Sistemas Lógicos, Universidade Federal de Viçosa (UFV), Campus Florestal.

Circuito combinacional que confere o bit de paridade de uma entrada de 5 bits e aciona sete saídas (Y1 a Y7) a partir de expressões booleanas.

- `bitparidade.v`: verificação de paridade.
- `tp.v`: módulo principal com as expressões das saídas.
- `TBenchParidade.v` e `teste.v`: testbenches.

## Como executar

```bash
iverilog -o paridade TBenchParidade.v
vvp paridade
iverilog -o circuito teste.v
vvp circuito
```

## Autoria

Vitor Mathias Andrade e equipe
