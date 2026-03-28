# ⚡ Calculadora de Consumo Elétrico Inteligente

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![GitHub](https://img.shields.io/badge/GitHub-Repositório-black?style=for-the-badge&logo=github)
![Energia](https://img.shields.io/badge/Energia-Consumo%20Elétrico-yellow?style=for-the-badge&logo=lightning)

## 📌 Objetivo do projeto

Este projeto foi desenvolvido em Python com o objetivo de calcular o consumo mensal de energia elétrica de um aparelho, com base na sua potência em watts e no tempo médio de uso diário.

Além disso, o programa também estima o custo mensal da energia consumida, utilizando um valor fixo de R$ 0,75 por kWh.

---

## 🐍 Linguagem utilizada

- Python

---

## 🧮 Fórmula utilizada

A fórmula usada para calcular o consumo mensal é:

```python
consumo_mensal = (potencia * horas_dia * 30) / 1000