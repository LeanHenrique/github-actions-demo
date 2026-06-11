# GitHub Actions Demo

Calculadora simples em Python com testes unitários e CI/CD via GitHub Actions.

## Estrutura

- `calculator.py` — funções matemáticas (add, subtract, multiply, divide, power, is_even, factorial)
- `test_calculator.py` — testes unitários com pytest
- `.github/workflows/ci.yml` — workflow de CI/CD

## CI/CD

O workflow roda automaticamente a cada push/PR em:

**Sistemas operacionais:** Ubuntu, macOS, Windows  
**Versões do Python:** 3.11, 3.12
