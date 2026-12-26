# Card Transactions

A Flutter demo of a credit card dashboard that shows a year of spending as a GitHub-style heatmap. Each square is one day, and brighter green means more was spent.

## Features

- **Dashboard:** card view, monthly spend by category, cashback, and refer-and-earn tiles
- **Yearly heatmap:** 365 days of spending in a scrollable grid with month headers
- **Daily details:** tap a day to see its transactions as a list or a bar chart
- **Category ring:** a spending breakdown drawn with a `CustomPainter`
- **Day, Week, Month and Year tabs:** switch between the ring and the heatmap
- **Localised strings:** dashboard text is loaded from `assets/json/en.json`

> This is a UI demo. The transactions are randomly generated, and the category ring uses fixed sample values. No real card or bank data is used.

## Tech stack

| Area | Used |
|---|---|
| State management | flutter_bloc, equatable |
| Charts | fl_chart, `CustomPainter` |
| Localisation | flutter_translate |
| Date formatting | intl |

## How it works

1. `TransactionRepository` returns 365 days of mock transactions.
2. `TransactionBloc` handles `FetchTransactions` and emits a loading, loaded or error state.
3. The heatmap compares each day with the highest-spending day to set how bright its square is.

## Project structure

```text
lib/
├── models/                # Transaction models and mock data
├── repositories/          # Data source used by the Bloc
├── presentation/
│   ├── Bloc/              # Transaction events, states and Bloc
│   ├── dashboard/         # Home dashboard
│   ├── transaction/       # Details page, category ring and tabs
│   ├── utility/           # Colours, asset paths and reusable widgets
│   └── widgets/           # Month headers and daily bottom sheet
└── main.dart
```

## Getting started

You need a Flutter version that includes Dart 3.4.3 or higher.

```bash
git clone https://github.com/Drishtantranjan/Card_Transactions.git
cd Card_Transactions
flutter pub get
flutter run
```

To open the heatmap, tap the **Transactions** tile on the dashboard and choose **Year**.

## Author

**Drishtant Ranjan Srivastava** · [GitHub](https://github.com/Drishtantranjan) · [LinkedIn](https://www.linkedin.com/in/drishtant-ranjan/)
