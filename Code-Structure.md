# 🧠 Code Structure

### `salt_analysis.py`

| Function Name | Purpose |
|---------------|---------|
| `colour()`     | Prompts for salt color and returns type |
| `nature()`     | Asks about crystal nature (C/A) |
| `anion()`      | Detects carbonates/sulphides or moves to solution analysis |
| `anion_test()` | Identifies halide, sulphate, nitrate, or nitrite |
| `group_analysis()` | Determines cation group from I–VI |
| `main()`       | Controls flow of the entire test session |

---

## 🛠 Design Notes

- Built entirely in modular `def` functions for reusability
- Input validation minimal but can be extended
- Uses emojis for better readability in CLI
