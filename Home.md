# 🧮 NeuralCalc Pro

Welcome to the official **NeuralCalc Pro Wiki**.

NeuralCalc Pro is a desktop calculator application built with **Python and Tkinter**. It provides a graphical interface for performing common arithmetic operations while using a dedicated calculation engine for safely evaluating supported expressions.

---

## 🚀 Project Overview

NeuralCalc Pro is designed as a clean and extensible desktop calculator project.

The application separates the graphical user interface from the calculation logic:

```text
User
  ↓
Tkinter Interface
  ↓
CalculatorApp
  ↓
CalculatorEngine
  ↓
AST-based Expression Evaluation
  ↓
Result / Error Message