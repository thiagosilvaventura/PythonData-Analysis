<div align="center">

# Coding Translator

**Tradutor de lógica computacional e transpilador de código. 100% offline, sem APIs.**

<img src="https://img.shields.io/badge/Python-3.9+-1d4ed8?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.9+" />
<img src="https://img.shields.io/badge/PySide6-0d1117?style=for-the-badge&logo=qt&logoColor=60a5fa" alt="PySide6" />
<img src="https://img.shields.io/badge/100%25-Offline-991b1b?style=for-the-badge" alt="100% offline" />

</div>

---

## Instalação

```bash
pip install PySide6
python coding_translator.py
```

Requer Python 3.9 ou superior.

---

## Aba 1 – Lógica Computacional

Traduz fórmulas entre **Matemática Discreta**, **Portas Lógicas**, **Python** e **C/C++**, uma fórmula por linha. A origem pode ser detectada automaticamente.

- Operadores: `AND OR NOT XOR NAND NOR XNOR IMPLIES IFF`, símbolos `∧ ∨ ¬ ⊕ → ↔`, `&& || !` e `-> <->`.
- Resultado, **tabela-verdade** (até 10 variáveis) e **análise**: classificação, formas canônicas, forma mínima, árvore sintática e equivalência entre linhas.

---

## Aba 2 – Tradutor de Código

Converte entre **Python, JavaScript, Java, C#, C/C++ e Rust**, em qualquer direção.

- Suporta funções, variáveis, `if/while/for`, listas, strings, f-strings e `print`.
- Trechos não suportados viram um comentário `TODO` e aparecem no painel **Avisos**.
- O resultado é gerado para C++ no caso de "C/C++".

---

## Atalhos

| Ação | Atalho |
|:---|:---|
| Traduzir | <kbd>F5</kbd> ou <kbd>Ctrl</kbd>+<kbd>Enter</kbd> |
| Importar / Exportar | <kbd>Ctrl</kbd>+<kbd>O</kbd> / <kbd>Ctrl</kbd>+<kbd>S</kbd> |
| Copiar resultado | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> |
| Limpar | <kbd>Ctrl</kbd>+<kbd>L</kbd> |
| Trocar de aba | <kbd>Ctrl</kbd>+<kbd>1</kbd> / <kbd>Ctrl</kbd>+<kbd>2</kbd> |

Também é possível arrastar um arquivo para o editor de origem.

---

<div align="center">
  <sub>created by Thiago Ventura</sub>
</div>
