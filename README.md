<div align="center">

# Flutter Snack Bar Calculator

**Order totals, change and discounts for a snack bar counter.**

<img src="https://img.shields.io/badge/Flutter-011356?style=flat-square&logo=flutter&logoColor=16E6FF" alt="Flutter">
<img src="https://img.shields.io/badge/Dart-011356?style=flat-square&logo=dart&logoColor=16E6FF" alt="Dart">
<img src="https://img.shields.io/badge/Material_Design-011356?style=flat-square&logo=materialdesign&logoColor=16E6FF" alt="Material Design">

<br><br>

<img src="./screenshots/order-total.png" width="100%" alt="Order total: 2 items at R$ 10.00 plus delivery">
<img src="./screenshots/change.png" width="49%" alt="Change calculator">
<img src="./screenshots/discount.png" width="49%" alt="Discount calculator">

</div>

## About

I built this app in the mobile development classes of my Systems Analysis and Development degree at USCS. *Lanchonete* is Portuguese for snack bar.

It has three calculators, each on its own screen, and keeps the result data in model classes apart from the interface.

## Features

| Calculator | What it returns |
| --- | --- |
| Order total | Quantity × unit price, plus the delivery fee |
| Change | Amount paid − order total, or how much is still missing |
| Discount | The discount and the final price, from 0% to 100% |

- Validation on every field.
- Values formatted in Brazilian reais with the `intl` package.

**Example:** 2 items at R$ 10.00 with a R$ 5.00 delivery fee give a subtotal of R$ 20.00 and a total of R$ 25.00.

## Project structure

```text
lib/
├── main.dart                      App entry point and theme
├── models/
│   ├── resultado_pedido.dart      Order result
│   ├── resultado_troco.dart       Change result
│   └── resultado_desconto.dart    Discount result
└── screens/
    ├── home_screen.dart           Calculator selection
    ├── pedido_screen.dart         Order total
    ├── troco_screen.dart          Change
    └── desconto_screen.dart       Discount
```

## Getting started

You need [Flutter](https://docs.flutter.dev/get-started/install) installed. Run `flutter doctor` to check your setup.

```bash
git clone https://github.com/mateusprogrid/flutter-lanchonete-calculator.git
cd flutter-lanchonete-calculator
flutter pub get
flutter run
```

The interface is in Portuguese.

---

<div align="center">

Built by **Mateus Melo** · [Portfolio](https://hub.mateusmelo.workers.dev/) · [LinkedIn](https://www.linkedin.com/in/mateus-melo-746818364/) · [GitHub](https://github.com/mateusprogrid)

</div>
