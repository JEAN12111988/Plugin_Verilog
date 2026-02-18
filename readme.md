# Icarus Verilog Helper

Extensão para o Visual Studio Code que facilita a compilação e simulação de projetos **Verilog** usando **Icarus Verilog** e **GTKWave**.

Inspirado no fluxo do PlatformIO, este plugin adiciona:
- Botões na barra inferior
- Painel dedicado na barra lateral
- Execução automática via Makefile
- Integração com GTKWave

---

## 🚀 Funcionalidades

- Compilar módulo Verilog
- Compilar testbench
- Build completo do projeto
- Executar simulação e gerar arquivo `.vcd`
- Abrir GTKWave automaticamente
- Makefile criado automaticamente se não existir
- Terminal único reutilizável
- Fluxo guiado por etapas (estilo FSM)

---

## 🧰 Requisitos

É necessário ter instalado no sistema:

- **iverilog**
- **vvp**
- **gtkwave**
- **make**

No Ubuntu/Debian:

```bash
sudo apt install iverilog gtkwave make
