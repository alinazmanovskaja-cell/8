# Лабораторная работа №8. Тестирование в CI/CD

Проект содержит алгоритмы и модульные тесты из лабораторной работы №1 (`lab1.py`, `tests_lab1.py`), а также конвейер **GitHub Actions** (`.github/workflows/ci.yml`).

## Этапы CI/CD Pipeline
1. **Lint & Static Analysis** (`py_compile` + `flake8`)
2. **Test** (матрица Python `3.11`, `3.12`, `3.13` — 48 модульных тестов)
3. **Build Package** (`wheel` & `sdist`)
4. **Verify Build** (установка `.whl` и smoke-test)
5. **Pipeline Summary**
