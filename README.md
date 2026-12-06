# ExpensesManager

**An offline, privacy-first expense tracker for iPhone that categorizes your Apple Wallet payments automatically, using a small language model that runs entirely on the device.**

Every time you pay with Apple Pay, a Shortcuts automation sends the transaction to the app. The app files it into one of five categories (groceries, meals out, fun, mandatory expenses, shopping) and updates a month-to-date dashboard. Nothing leaves the phone: the app makes no network calls, has no analytics or cloud sync and never downloads a model.

> **About the source code:** the implementation is not public. I plan to publish the app on the App Store, and I'm keeping the code private for privacy and intellectual-property reasons. This repository has a project overview and a demo video. I'm happy to walk through the code and design in an interview.

---

## Demo

▶️ **[Watch the demo video](media/demo.mp4)**

<!-- To get an inline player, edit this README on github.com, drag the .mp4 file into the editor,
     and replace the link above with the URL GitHub generates. -->

The video shows a Wallet payment arriving through the Shortcut, being categorized on the device and updating the dashboard. It also shows how you move an expense to another category and review the history of past months.

---

## Highlights

- **On-device ML classifier**: a 4-layer BERT model (about 19 MB, exported to ONNX) classifies merchant names in **Italian, English and Swedish**. On reviewed held-out test sets its macro-F1 is **≥ 0.94 in each language**. It runs in a C++ inference core with a custom WordPiece tokenizer. If the model can't load, a deterministic fallback takes over.
- **Hybrid architecture**: the UI is React Native 0.86 on the **New Architecture (TurboModules)**. Storage, ingestion and system integration are written in native **Swift**, and the classification core is portable **C++** that I plan to reuse on Android.
- **App Intents extension**: a separate Swift App Intents extension ingests transactions while the app is closed. A Darwin notification with no payload then tells the app to reload.
- **Correct money handling**: amounts are stored as signed `Int64` minor units, and totals are kept separately for each currency. IDs and amounts cross the JS bridge as decimal strings, so no precision is lost to JS numbers.
- **Deduplication and refunds**: a canonical hash and a unique database key stop the same payment from being stored twice. Declined transactions remove the purchase they match.
- **Learns from corrections**: when you move an expense to another category, you can choose to apply the change to future payments at the same merchant too.
- **Smart notifications**: low-confidence categorizations trigger a local notification, and you can fix the category from the notification itself.
- **Privacy by design**: the database lives in a protected, backup-excluded App Group container. The JavaScript layer never receives database paths or handles.

---

## Architecture

```mermaid
flowchart TD
    A[Apple Wallet payment] --> B[Shortcuts automation<br/>versioned JSON envelope]
    B --> C[App Intents extension<br/>Swift]
    C --> D[Ingestion actor<br/>validation · dedup · refunds]
    D --> E{Merchant rule<br/>exists?}
    E -- yes --> G
    E -- no --> F[C++ core<br/>WordPiece tokenizer + ONNX BERT]
    F --> G[(ObjectBox store<br/>shared App Group)]
    G -- Darwin notification --> H[Host app native observer]
    H -- TurboModule event --> I[React Native dashboard]
    D -. low confidence .-> J[Local notification<br/>fix category in one tap]
```

| Layer | Technology | Responsibility |
| --- | --- | --- |
| UI | React Native 0.86, TypeScript | Dashboard, category sheets, month history, onboarding |
| Bridge | TurboModules (Objective-C++ / Swift) | Typed domain operations and change events |
| Ingestion | Swift App Intents, Swift actors | Validate and store transactions when the app isn't running |
| Persistence | Swift, ObjectBox | Transactions, merchant rules, per-currency aggregates |
| Core | C++ | Text normalization, deduplication, tokenization, ONNX inference |
| ML | PyTorch → ONNX | Training and evaluation pipeline for the merchant classifier |

---

## The ML side

- **Task**: map a raw merchant string, such as a card-statement descriptor, to one of 5 spending categories.
- **Model**: a compact BERT (`L-4, H-128`) fine-tuned on a multilingual dataset I built from public points-of-interest data, plus a set of reviewed examples. It is small enough to ship inside an app extension.
- **Evaluation**: I wrote the evaluation gates before training. Results were confirmed on three fresh random splits, and every language had to clear its threshold on every run.

---

## Testing

- Jest tests for the React Native state and formatting logic, plus TypeScript and ESLint checks
- Swift package tests for persistence, ingestion and the dashboard service
- A versioned JSON Schema contract for the transaction envelope, with synthetic test fixtures
- End-to-end validation in the iOS Simulator through the real Shortcut

---

## How I build it

I build ExpensesManager with agentic coding tools, which let me move much faster as a solo developer. I stay in charge of the architecture, the product decisions and the review of every change. Clear project rules, automated tests and end-to-end checks in the Simulator keep the agents' work reliable.

---

## Status

- ✅ Runs in the iOS Simulator and on my own iPhone (iOS 17+)
- 🚧 Improving classifier accuracy
- 🔜 App Store release
- 🔜 Android version, reusing the C++ core

---

## Author

**Alberto Occhipinti** · [GitHub](https://github.com/AlbertoOcchipinti)

© 2026 Alberto Occhipinti. All rights reserved.
