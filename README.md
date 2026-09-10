# 🍔 Flutter Lanchonete Calculator

A Flutter application developed to practice forms, validation, state management, calculations, and navigation between screens.

The app simulates common calculations for a snack bar, allowing users to calculate an order total, customer change, and discounts.

## ✨ Features

- Calculate the total value of an order
- Add delivery fees to an order
- Calculate customer change
- Detect insufficient payment
- Calculate percentage discounts
- Display monetary values formatted in Brazilian Real (BRL)
- Form validation
- Navigation between multiple screens
- Responsive interface using Material Design

## 📱 Screenshots

### Home

![Home Screen](screenshots/home.png)

### Order Total

![Order Total Calculator](screenshots/order-total.png)

### Change Calculator

![Change Calculator](screenshots/change.png)

### Discount Calculator

![Discount Calculator](screenshots/discount.png)

## 🧮 Calculations

### Order Total

The application calculates the subtotal based on the quantity of items and their unit price:

```text
Subtotal = Quantity × Unit Price

Total = Subtotal + Delivery Fee
```

### Change

The change is calculated using:

```text
Change = Amount Paid - Purchase Total
```

If the amount paid is lower than the purchase total, the application displays how much is still missing instead of showing a negative value.

### Discount

The discount is calculated using:

```text
Discount = Purchase Value × (Percentage / 100)

Final Value = Purchase Value - Discount
```

## 🛠️ Technologies

- Flutter
- Dart
- Material Design
- intl package

The `intl` package is used to format monetary values in Brazilian Real (`R$`).

## 🧠 Concepts Practiced

This project explores several Flutter concepts:

- `StatelessWidget`
- `StatefulWidget`
- `setState()`
- `TextEditingController`
- `Form`
- `GlobalKey<FormState>`
- `TextFormField`
- Form validation
- `Navigator.push`
- `MaterialPageRoute`
- Multiple screens
- Models separated from UI logic
- Currency formatting
- Widget lifecycle and `dispose()`

The project follows a structure where calculation models are separated from the screens responsible for interface and business logic.

## 📂 Project Structure

```text
lib/
├── main.dart
│
├── models/
│   ├── resultado_pedido.dart
│   ├── resultado_troco.dart
│   └── resultado_desconto.dart
│
└── screens/
    ├── home_screen.dart
    ├── pedido_screen.dart
    ├── troco_screen.dart
    └── desconto_screen.dart
```

### Models

The model classes store the input and output values of each calculation.

### Screens

Each calculator has its own screen containing:

- Input fields
- Validation
- Calculation logic
- Result display

Navigation between screens is handled using `Navigator.push` and `MaterialPageRoute`.

## 🚀 Getting Started

### Requirements

Make sure you have Flutter installed and configured.

Check your installation:

```bash
flutter doctor
```

### Clone the repository

```bash
git clone https://github.com/mateusprogrid/flutter-lanchonete-calculator.git
```

Enter the project directory:

```bash
cd flutter-lanchonete-calculator
```

Install the dependencies:

```bash
flutter pub get
```

Run the application:

```bash
flutter run
```

## ✅ Example

For an order with:

```text
Quantity: 2
Unit price: R$ 10.00
Delivery fee: R$ 5.00
```

The result is:

```text
Subtotal: R$ 20.00
Delivery fee: R$ 5.00
Total: R$ 25.00
```

This is also the validation example suggested in the original exercise.

## 🎯 Purpose

This project was created for educational purposes to reinforce Flutter fundamentals, including UI construction, forms, state management, input validation, calculations, models, and navigation between screens.

## 👨‍💻 Author

**Mateus Melo**

Software Developer & Tech Builder

[GitHub](https://github.com/mateusprogrid)