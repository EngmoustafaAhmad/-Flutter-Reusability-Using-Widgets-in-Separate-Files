♻️ Flutter Reusability — Using Widgets in Separate Files

This project demonstrates the clean code principle of **reusability** in Flutter by separating reusable UI components into their own files.  
Instead of repeating UI code, we create **custom widgets** that can be used anywhere in the app.

---

## ✅ Why Reusability Matters

| Without Reusable Widgets | With Reusable Widgets |
|--------------------------|-----------------------|
| Code duplication          | One reusable widget used everywhere |
| Hard to maintain          | Update once → changes everywhere |
| Big, messy files          | Clean, modular structure |
| Not scalable              | Scales easily for large apps |

---

## 📂 Project Structure

lib/
│
├─ main.dart
├─ screens/
│ └─ home_screen.dart
│
└─ widgets/
└─ custom_button.dart

yaml
نسخ الكود

- `widgets/` → contains reusable UI components  
- `screens/` → contains app screens  
- `main.dart` → app entry point

---

## 🧱 Example Reusable Widget: `CustomButton`

```dart
class CustomButton extends StatelessWidget {
  final String text;
  final VoidCallback onTap;

  const CustomButton({
    super.key,
    required this.text,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: onTap,
      child: Container(
        padding: const EdgeInsets.symmetric(vertical: 12, horizontal: 20),
        decoration: BoxDecoration(
          color: Colors.blue,
          borderRadius: BorderRadius.circular(10),
        ),
        child: Text(
          text,
          style: const TextStyle(
            color: Colors.white,
            fontSize: 16,
            fontWeight: FontWeight.w500,
          ),
        ),
      ),
    );
  }
}
🔁 How to Use the Widget
dart
نسخ الكود
CustomButton(
  text: "Click Me",
  onTap: () {
    print("Button Pressed!");
  },
)
✅ No repeated code
✅ Works anywhere in the app
✅ Easy to style and extend

🧠 Key Concepts
✔ One widget = one responsibility
✔ Put each reusable widget in its own file
✔ Use const for better performance
✔ Cleaner structure = easier teamwork and scaling

🚀 Benefits in Real Projects
Benefit	Impact
Faster development	Build UI blocks once, reuse everywhere
Clean codebase	Easy to read and debug
Consistent UI	Same widget used across screens
Scalable apps	Add more features without chaos

📌 Next Improvements
🔹 Add reusable TextField widget
🔹 Create theme file for shared styles
🔹 Use state management for shared logic
🔹 Convert to StatefulWidget when needed

