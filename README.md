# Flutter StreamBuilder Counter

A simple, efficient Flutter application demonstrating how to manage state using **Streams** and **StreamBuilder** instead of the traditional `setState`.

## 🚀 How it Works

In this example, the UI is updated reactively. Unlike the default Flutter template, only the specific `Text` widget inside the `StreamBuilder` rebuilds when the counter increments.

### Key Features:
* **StreamController**: Handles the flow of integer data.
* **StreamBuilder**: Listens to the stream and rebuilds the UI automatically when new data is added.
* **Memory Management**: Implements `dispose()` to close the `StreamController` and prevent memory leaks.
* **Initial Data**: Uses `initialData` to ensure a smooth UI state before the first event is fired.

## 🛠️ Code Snippet

```dart
// The core logic used in this project
void _incrementCounter() {
  _counter++;
  streamController.add(_counter);
}